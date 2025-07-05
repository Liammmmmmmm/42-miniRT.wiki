# Ray Tracing & Material Management

## Ray Tracing (in Path Tracing Context)

Path tracing is a physically-based rendering algorithm that simulates the way light travels through a scene by following the paths of individual light rays. Unlike classic ray tracing which only traces a few primary and reflected rays, path tracing traces full light paths from the camera into the scene, bouncing multiple times until the light is absorbed or escapes.

### Core Idea

At its core, ray tracing is about launching rays from the camera (eye) into the scene to determine what light arrives at each pixel. Each ray travels until it hits an object, and at each intersection, a **new ray** is spawned depending on the surface's material. This process continues recursively, accumulating light contributions along the path.

![Ray tracing illustration](https://upload.wikimedia.org/wikipedia/commons/thumb/8/83/Ray_trace_diagram.svg/330px-Ray_trace_diagram.svg.png)

### Ray Lifecycle

1. **Primary ray**: Originates from the camera and travels into the scene.
2. **Intersection**: If the ray hits an object, shading is computed based on the material at the intersection point.
3. **Secondary ray**: A new ray is spawned from the hit point, often in a random direction determined by the material’s properties (diffuse, reflective, refractive...).
4. **Recursion / Path continuation**: The new ray continues the process. The path may end if:

   * The ray doesn't hit anything.
   * The material absorbs it.
   * Russian Roulette terminates the path probabilistically to avoid infinite recursion.

The final pixel color is an **average of many such paths**, which converge toward the physically correct lighting solution over time.

## Material Management

### Overview

The rendering engine uses a physically-inspired material system. Each material controls how rays interact with surfaces by stochastically selecting between diffuse reflection, specular reflection, and transmission. This is not a strict BRDF-based model: instead of evaluating continuous reflectance functions, the system uses discrete probability choices and physically-motivated heuristics to simulate realistic material behavior.

Materials are described by physical properties such as roughness, metallicity, and index of refraction. These parameters guide the behavior of the scattering model via probabilistic branching (e.g. Russian roulette) rather than through explicit BRDF evaluation.

#### Note on the material system design

This material system was developed incrementally without deep initial expertise in rendering theory. It started from simple models and gradually incorporated more features—like microfacet sampling and metallic reflections—based on practical observations and improvements rather than formal physically-based definitions.

As a result, the system does not implement a mathematically rigorous BRDF. Instead, it relies on a collection of heuristics and discrete decisions shaped by trial, error, and progressive refinement. This pragmatic approach prioritizes visual plausibility and functionality over strict adherence to rendering theory or physical correctness.

Readers should therefore understand that this is a practical and evolving system, not an expert-level physically-based renderer.

### Material Properties

| Property             | Type             | Description                                                                          |
| -------------------- | ---------------- | ------------------------------------------------------------------------------------ |
| `color`              | `t_fcolor`       | Base color (used as albedo or specular tint depending on context)                    |
| `emission_color`     | `t_fcolor`       | Emissive color for light-emitting materials                                          |
| `emission_strength`  | `float`          | Strength of emitted light                                                            |
| `metallic_value`     | `float` ∈ \[0,1] | Controls bounce type: 0 = dielectric, 1 = metallic, intermediate = probabilistic mix |
| `roughness_value`    | `float` ∈ \[0,1] | Micro-surface roughness (affects specular reflection)                                |
| `ior`                | `float` ≥ 0      | Index of refraction; if > 0, enables dielectric behavior (glass, water, etc.)        |
| `transmission_value` | `float` ∈ \[0,1] | Proportion of transmitted light (0 = opaque, 1 = fully transmissive)                 |
| `ao_value`           | `float` ∈ \[0,1] | Ambient occlusion factor (modulates indirect lighting)                               |

### BRDF Naming and Models

* **Diffuse**: Lambertian reflection for non-metallic opaque surfaces.
* **Specular Metal**: Fresnel-Schlick + GGX microfacet reflection.
* **Dielectric**: Fresnel-based probabilistic reflection/refraction using Snell’s law.
* **Importance Sampling**: For environment maps.

---

## Internal Logic of Material Handling

The main entry point is `material_manager_v3`, which applies a roulette-based decision process to determine the ray interaction. It updates the ray direction (`ray->dir`), the carried power (`*power`), and adds contributions to `*accumulation`.

### Step-by-Step Logic

1. **Emission**

   * If `emission_strength > 0`, the emitted light is directly added:

     ```c
     *accumulation += emission_color * emission_strength * *power
     ```

2. **Metallic vs Dielectric Decision**

   * If `metallic_value == 1.0`: purely metallic
   * If `metallic_value == 0.0`: purely dielectric
   * Otherwise: use `metallic_value` as a probability

     ```c
     if (random() < metallic_value) metallic
     else dielectric
     ```

3. **Metallic Bounce**

   * Reflect the ray using **GGX microfacet** normal (if `roughness > 0`)
   * Apply **Fresnel-Schlick** to modulate color based on view angle (cos θ)
   * Scale `*power` by the Fresnel result

4. **Dielectric Bounce**

   * If `ior > 0`:

     * Compute **Fresnel reflectance** (Schlick approximation)
     * Use roulette to choose:

       * **Reflect** if `random() < reflectance`
       * Else, consider transmission:

         * If `transmission_value == 1.0`: transmit
         * If `transmission_value == 0.0`: diffuse bounce
         * Otherwise: another roulette between transmission and diffusion
   * If `ior == 0`: diffuse bounce

5. **Diffuse Bounce (Lambertian)**

   * Default fallback
   * Sample hemisphere using cosine-weighted distribution
   * Add indirect light:

     ```c
     *accumulation += hit_color * *power * compute_light()
     ```
   * If environment map is present, use **importance sampling**:

     * Sample direction from environment PDF
     * Evaluate color and apply correction with `costheta / pdf`

6. **Ray Update**

   * A new direction is chosen according to the selected bounce
   * The ray’s origin is updated to the intersection point
   * The direction is set to the computed bounce direction

---

### Example: Mixed Material Behavior

Consider a material with:

* `metallic_value = 0.7`
* `roughness_value = 0.5`
* `ior = 1.5`
* `transmission_value = 0.4`

Each bounce behaves as follows:

* **70% of the time** → metallic reflection using GGX
* **30% of the time** → dielectric logic:

  * \~4% chance to reflect (based on Fresnel at shallow angles)
  * \~96% chance to either:

    * Transmit light (if chosen in the second roulette)
    * Or diffuse (if transmission roulette fails)
