### Overview

Caustics are the intricate patterns of light created when light rays are focused by reflection or refraction. Common examples include the bright lines at the bottom of a swimming pool or the focused light passing through a glass of water. Our path tracer simulates this phenomenon using a technique called Photon Mapping. This approach allows for a physically plausible and visually compelling representation of these complex lighting effects.

<img width="1920" height="1080" alt="minirt_export_ocean SAMPLES 24213 106762536" src="https://github.com/user-attachments/assets/407ac5dd-8d62-4976-81ac-d52ae6fefb3b" />



## Part 1: Photon Tracing (Building the Photon Map)

#### Emission:
For each light source, a large number of energy packets, called photons, are emitted in random directions. Each photon carries a fraction of the light's total power and color.

#### Tracing:
Each photon is traced through the scene from the light source. As it intersects with objects, its path is altered based on the material properties of the surface it hits:

* **Reflection**: If the surface is metallic or reflective, the photon bounces off according to the laws of reflection.

* **Refraction**: If the surface is transparent (dielectric, like glass or water), the photon is refracted, changing its direction as it passes through the material.

* **Absorption**: With each interaction, the photon may lose some of its energy, which is absorbed by the material.

#### Storage
A photon is only stored in the photon map under a specific condition:
* it must first interact with a specular (reflective or refractive) surface and then subsequently hit a diffuse (matte) surface. This ensures that the map only contains photons that contribute to the caustic effect. Each stored photon contains its final position and the power it carries.

At the end of this pass, we have a point cloud, the photon map, which represents the caustic illumination deposited throughout the scene.

note for the photon storage we use a [kd-tree](KD-Tree).

## Part 2: Radiance Estimation (Final Rendering)
The second pass occurs during the rendering of the final image. The previously generated photon map is used to calculate the final caustic contribution for each pixel.

Intersection Point: When a camera ray hits a diffuse surface at a specific point, the renderer needs to determine how much caustic light is illuminating that point.

Nearest Neighbor Search: To do this, it queries the photon map to find a fixed number of the nearest photons to the intersection point (e.g., the 50 closest). This search is performed with extreme efficiency using a k-d tree data structure, which spatially organizes the photons.

Radiance Calculation: Once the nearest photons are found, the algorithm calculates the distance to the farthest photon in that group. This distance defines the radius of a circle around the intersection point.

The power of all photons within this circle is summed up.

This total power is then divided by the area of the circle (πr²).

The result is a density estimation of the light energy, which represents the intensity and color of the caustics at that point. This calculated color is then added to the final color of the pixel being rendered.

Result