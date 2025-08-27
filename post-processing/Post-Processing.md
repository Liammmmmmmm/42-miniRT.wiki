# Post-Processing: Simple Upscaling Techniques

When rendering images, especially during testing or when working with high sampling counts, it's often practical to render at a **lower resolution** and upscale the final image. This significantly reduces rendering time while still giving a visually smooth result — provided the upscaling is done properly.

It's important to clarify upfront that what we refer to as *"upscaling"* here is **not** the modern AI-based super-resolution you might see in media tools or games today (DLSS, ESRGAN, etc.).
We use **basic, traditional interpolation algorithms** that are lightweight and easy to implement: **bilinear** and **bicubic interpolation**.

These simple algorithms don't improve the actual quality of the render, but they make low-res outputs look less broken, mainly by blurring out sharp pixelation and hiding aliasing. The result isn't better — just less obviously bad.

We provide below visual comparisons with three versions of the same scene:

![without upscaling](https://imgur.com/iblkuif.png)
> Here it is without any upscaling algorithm

## Bilinear Interpolation

**Bilinear** upscaling works by linearly interpolating between the four nearest pixels surrounding the target pixel. It’s fast, easy to implement, and usually provides satisfactory results for smooth gradients and non-sharp transitions.

However, it tends to **blur fine details**, especially edges and textures, and doesn't preserve sharpness well.

* Complexity: low
* Speed: very fast
* Visual result: smooth, slightly blurry
* Artifacts: none, but low sharpness

![bilinear upscaling](https://imgur.com/BQkwgqm.png)
> Here it is with bilinear upscaling

## Bicubic Interpolation

**Bicubic** interpolation goes a step further by using the 16 surrounding pixels to compute a weighted average. The weights are computed with a cubic function, which preserves both continuity and smooth derivatives.

This algorithm offers **sharper results** and **less visible blurring**, especially on high-contrast edges. However, it's more computationally intensive, and can introduce slight overshoots or halos in extreme cases.

* Complexity: moderate
* Speed: slower than bilinear, but still real-time
* Visual result: sharper, more natural transitions
* Artifacts: slight overshoots in rare cases

![bicubic upscaling](https://imgur.com/q9rlV90.png)
> Here it is with bicubic upscaling

## Why is the result that bad

Bilinear and bicubic upscaling can only interpolate between existing pixels. They have no understanding of the scene, no notion of edges, patterns, or lighting. At best, they blur the image to hide pixelation and jagged edges. That’s it.

So yes, the result might look less broken, but it never actually gets better — just less obviously low-res.

If you want a real improvement, you need something smarter — like neural upscaling. AI-based models trained on massive image datasets can reconstruct plausible detail by learning what “should” be there. But that’s a completely different story, with a different level of complexity, performance cost, and goals.

Here, we stick to simple filters. They’re fast, predictable, and non-magical — which is also their main limitation.
