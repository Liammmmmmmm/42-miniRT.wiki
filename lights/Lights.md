# Light System: Point Lights & Directional Lights

Lighting is a critical component in any ray tracer. Without it, no scene can be realistically rendered—just like trying to take a photo in complete darkness.
There are several types of lights commonly used in rendering. The most common are **emissive objects** (geometry with light-emitting materials), and **non-physical lights** like **point lights** or **directional lights**, which don't exist as geometry in the scene but are instead defined by positions or directions.

This page focuses on those **non-physical lights**: light sources that don’t have any actual geometry.

## Point Lights

A **Point Light** is defined by a 3D position, a color, and an intensity. To determine whether a surface point is illuminated by a point light, we follow these steps:

1. **Cast a shadow ray** from the surface hit point towards the light (`light_position - hit_position`).
2. **Test that ray against the scene’s BVH** (see the [BVH page](BVH)) to check whether any object blocks it.
3. If the ray **hits an object before reaching the light**, the point is considered in shadow.
4. Otherwise, we **compute direct lighting** using the Phong model.

### Hard Shadows

With this naive approach, we get **hard shadows**—sharply defined shadow edges—because only a single shadow ray is cast. This produces a binary result: either fully lit or fully shadowed, with no gradual transition.

![Hard shadows](https://imgur.com/jFHysdZ.png)
> Hard-edged shadows caused by casting a single ray.

### Soft Shadows via Light Radius

To achieve more realistic lighting, we introduce two parameters:

* `light_radius` — defines the apparent size of the light source.
* `shadow_samples` — number of rays cast toward the light.

Instead of casting one ray directly to the light center, we cast multiple rays (typically 8 to 64) towards **random points inside a sphere** of radius `light_radius` centered on the light.

The final shadow intensity is then scaled by the ratio of unoccluded rays. This technique produces **soft shadows**, where shadow edges appear more natural and blurred.

![Soft shadows](https://imgur.com/debPSmO.png)
> Soft-edged shadows resulting from sampling multiple directions.

## Directional Lights

A **Directional Light** simulates an infinitely distant light source (like the sun). It has no position—only a direction.

The process is similar to that of a point light, with a few differences:

* The shadow ray is cast **in the opposite direction** of the light vector.
* Light intensity **does not attenuate with distance**.

As with point lights, **soft shadows** can be implemented by sampling rays within a cone or disk around the main direction. However, we chose not to implement this, as directional lights are rarely useful in our system.

## Summary

The lighting system is based on a simple principle: cast one or more rays toward a light source and use the **BVH** to determine whether the light is occluded.
By adding **controlled jittering** and **multi-ray sampling**, we can produce realistic shadows with adjustable softness, controlled via two simple parameters: `light_radius` and `shadow_samples`.
