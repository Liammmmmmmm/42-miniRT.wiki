[French version of the page here](Textures-FR)

# Texturing in our miniRT

In miniRT, we wanted to go a bit further than the basic diffuse + specular model. Each material can use multiple textures to control its physical properties. We took some inspiration from Blender’s material system (without going as far, obviously), and while we’re far from something like Cycles, we can still get reasonably realistic-looking surfaces.

## Supported texture types

A material can use textures for the following properties:

* **Albedo**: base surface color.
* **Metallic**: whether the surface behaves like a metal (values between 0 and 1).
* **Roughness**: controls how blurry the reflections are.
* **Ambient Occlusion**: simulates local shadowing in crevices and occluded areas.
* **Transmission**: transparency (useful for glass, water...).
* **Emission (color + strength)**: makes objects emit light.
* **Normal map**: adds surface detail by modifying normals locally.

All textures are optional. If a texture is missing, a constant value is used across the entire object.

## Image formats

We currently support three image formats:

* **PNG**: compressed, helps avoid filling up 36 GB with textures.
* **BMP**: uncompressed, easier to parse.
* **HDR** (Radiance `.hdr`): used for the skybox (and potentially other float-based data).

## Texture sampling

At each ray-object hit, we compute the UV coordinates of the hit point. These UVs are normalized between 0 and 1 and map to the X and Y axes of the texture image.

How UVs are computed depends on the object:

* Primitives (sphere, plane, cylinder…) have custom formulas for generating UVs.
* `.obj` models rely on UVs defined per vertex in the file; we interpolate those using barycentric coordinates at the hit point.

Once we have the UVs, we sample the pixel at that location, and the resulting value modulates the corresponding material property.

## Normal and bump mapping

We technically support bump maps, but we immediately convert them to normal maps when loading. So we only deal with normal maps during rendering.

Normal mapping uses an RGB texture that encodes a direction in tangent space. Here's how it's handled:

* We start with the object’s original normal.
* We build a tangent/bitangent/normal (TBN) basis.
* The normal from the texture (remapped from \[0, 255] to \[-1, 1]) is transformed into world space.
* This transformed normal is used in all lighting calculations.

This gives the illusion of surface detail without extra geometry.

## Details and interactions

* **Roughness** and **metallic** work together to produce realistic PBR-style reflections.
* **Emission** supports both color and intensity, which allows for colored neon lights or visible light sources.
* **Transmission** uses a texture to modulate transparency, but the **IOR** (index of refraction) is a constant per material (no IOR texture for now).
