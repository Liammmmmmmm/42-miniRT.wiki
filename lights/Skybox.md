# HDRI Skybox with Importance Sampling

Using an HDRI skybox to light a 3D scene is a common technique in modern renderers, but integrating it efficiently in a path tracer is far from trivial. Naively sampling directions uniformly in the sky results in very noisy images, especially when the HDRI contains small, high-energy regions (like the sun). This is where **importance sampling** becomes essential.

We managed to implement such a system thanks to this youtube video [Sampling of Environment Maps for Image-based Lighting](https://www.youtube.com/watch?v=w_KOSneJCVA) and [bewerner](https://github.com/bewerner) who kindly answered our questions and gave us key insights for the implementation.


## Why Importance Sampling?

When lighting a scene with an HDRI, each ray must sample a direction in the sky and retrieve the corresponding radiance from the environment map. The problem is: if you sample directions uniformly, you'll waste most rays in dark areas of the sky, especially when the HDRI has localized bright spots (e.g., the sun or strong reflections). These regions contribute most of the light energy, yet they're rarely hit by uniform sampling.

**Importance sampling** fixes this by biasing the sampling toward directions that are more "important"—that is, directions where the HDRI is brighter. Instead of sampling the sky uniformly, we sample it according to its luminance. The result is fewer noisy estimates and much faster convergence.

The core idea is to build a **probability density function (PDF)** and a **cumulative distribution function (CDF)** from the environment map, so that we can sample directions according to the distribution of light intensity across the sky. We'll detail how this is computed in the next section.



# Building the PDF and CDF from an HDRI

To perform importance sampling over an HDRI skybox, the first step is to **analyze the image's luminance distribution** and build the required **probability distributions** for sampling directions more likely to contribute meaningful light.

We’ll walk through this process using a single HDR image, and show every intermediate step visually.

The image is stored as `image[y * width + x]`, but for easier understanding we will assume we have `image[y][x]`.

## 1. Original HDRI

The input is an equirectangular HDR image, stored as RGBE.

![Original image](https://imgur.com/wC7Gm2E.png)

## 2. Grayscale Conversion (Luminance Map)

We convert the RGB values to a grayscale *luminance map* using a perceptual model. A common formula is:

```
luminance = 0.2126 * R + 0.7152 * G + 0.0722 * B
```

This gives us an array representing how "bright" each pixel is, regardless of color.

![Grayscale](https://imgur.com/hW4gBvA.png)

## 3. Row Average

For each row `y`, we compute the **average luminance** of that horizontal strip. This will be used to build the marginal distribution.

```
average_row[y] = mean(gray[y][x] for x in 0..W)
```

![Row average](https://imgur.com/sKO0WvL.png)

## 4. Joint PDF (Normalized Luminance)

We compute the **joint PDF**, i.e., the normalized luminance of each pixel across the entire image:

```
pdf_join[y][x] = gray[y][x] / average_luminance
```

Where `average_luminance = sum over all gray[y][x] / num of pixels`.

This map is the true PDF used for MIS (Multiple Importance Sampling), but we split it into marginal and conditional components for sampling.

![PDF Join](https://imgur.com/EAfw8X8.png)

## 5. Marginal PDF and CDF (Vertical)

We define the **marginal PDF** as the normalized average luminance per row:

```
pdf_marginal[y] = average_row[y] / sum(average_row)
```

Then, we compute its **CDF** (cumulative distribution function):

```
cdf_marginal[y] = sum(pdf_marginal[0..y])
```

To allow efficient sampling, we also precompute the **inverse CDF** using binary search or interpolation.

![PDF marginal](https://imgur.com/W8VM8X6.png)
![CDF marginal inv](https://imgur.com/k5kYYQi.png)

To better understand how the CDF is used, take a look at the following two images.
In the PDF, we can see that most of the energy is concentrated in the middle of the range (between 0.4 and 0.6). If we want to sample values that fall more frequently within this interval, we use the CDF.
It allows us to transform a uniform random number between 0 and 1 into a value distributed according to the PDF. Since the CDF grows faster in regions where the PDF is higher, uniform sampling over the CDF will naturally yield more values in high-probability zones—here, between 0.4 and 0.6.

## 6. Conditional PDF and CDF (Horizontal per Row)

For each row `y`, we compute the **conditional PDF** over its columns:

```
pdf_conditional[y][x] = gray[y][x] / sum(gray[y][:])
```

We then compute its **CDF**:

```
cdf_conditional[y][x] = sum(pdf_conditional[y][0..x])
```

And store the **inverse CDF** per row for fast sampling.

![PDF Conditional](https://imgur.com/IkIPKb4.png)
![CDF Conditional inv](https://imgur.com/Wi4RA27.png)

## Sampling from the HDR Skybox

Now that we have precomputed all our PDFs and CDFs — both marginal and conditional — we can perform **importance sampling** over the HDR image.

The process is as follows:

1. **Sample a row** using the **marginal CDF inverse**:
   Generate a uniform random number `u` ∈ \[0,1] and use it to pick a row (`y`) based on the **cdf\_marginal\_inverse**. This gives higher probability to rows with high average luminance.

2. **Sample a column** in that row using the **conditional CDF inverse**:
   Generate another uniform number `v` ∈ \[0,1] and use it to select a column (`x`) based on the \*\*cdf\_conditional\_inverse\[y]\`. This gives higher probability to pixels within that row that are brighter.

3. Combine `(x, y)` to obtain the sampled pixel from the HDR map.

This method ensures that rays are more likely to be generated toward bright areas of the sky, making rendering both more efficient and more accurate — fewer rays are wasted in dark regions, and light contribution is captured where it matters most.

### Sampling Visualization

To visualize the effectiveness of this sampling method, we ran a simple experiment:
We launched 1 million rays, each sampled using the method above, and plotted a white dot on a black image at the corresponding pixel location.

Here is the result:


![Density of light](https://imgur.com/t9OzbnR.png)
> You can clearly see that the light sources from the HDR image emerge from the noise — brighter regions are sampled more often, just as expected.

This confirms that the importance sampling is correctly biased toward the high-luminance areas of the HDR environment map.

## Final Step: Lighting Contribution via MIS (Multiple Importance Sampling)

After sampling a direction from the HDR environment map using importance sampling (see previous section), we compute its actual **contribution to the current shading point** via **Multiple Importance Sampling (MIS)**.

### HDR Sampling Integration

In our implementation, once a ray hits a surface, and after handling its local material response (diffuse bounce, etc.), we try to sample a direction toward the HDR map using our precomputed **CDFs**.

Here’s what happens in detail:

1. **Sample a direction** from the skybox, based on the inverse CDFs (see previous section). This gives us a direction more likely to hit a bright region.

2. **Check for occlusion**:
   We shoot a ray in the sampled direction. If any object is hit, we discard this contribution — the sky is blocked.

3. **Compute dot product** between the surface normal and the sampled direction (`cos(theta)`). This accounts for the angle of incidence in Lambertian shading.

4. **Evaluate PDF** at the sampled direction:
   This PDF was precomputed during the HDR preprocessing step, and corresponds to the joint PDF of the sampled pixel.

5. **Fetch radiance** from the HDR environment map in the sampled direction.

6. **Apply material properties**, like ambient occlusion or diffuse color, to modulate the contribution.

7. **Accumulate the contribution** using:

   $$
   L = \frac{\text{radiance} \times \text{material response} \times \cos(\theta)}{\text{PDF}}
   $$

   This ensures the contribution is properly weighted, and cancels out the bias introduced by sampling more densely in bright areas.

8. **Update path power**:
   The energy carried by the path is attenuated based on the angle (`1 - cos(theta)`), preparing for the next bounce.

## Conclusion

This process makes environment lighting **feasible** in a path tracer. Without importance sampling, only a small fraction of random rays would hit bright parts of the skybox, causing massive noise and slow convergence. With importance sampling + MIS, we get cleaner images faster, with sharper shadows and more realistic global illumination.

One last thing, Importance Sampling have been a really hard to understand concept, and we just did enough to have somethings working, but there is probably multiple issues with our implementation. By the way, we have not planned any importance sampling for the emissives lights because influencing a ray cause of a light in the 3d space seem impossible for us.
