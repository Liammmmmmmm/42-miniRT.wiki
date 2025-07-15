[French version of the page here](Home-FR)

# Overview

> 💡 **To be inserted at the top of the page**:
> 🖼️ **Full-screen image of a striking render** — Sponza or San Miguel scene, high resolution, with natural lighting, visible GI, and varied materials.
> *Caption: Our miniRT*

## A simple raytracer… at first glance

This project is based on **miniRT**, a project from the 42 curriculum that consists in coding a minimalist raytracer in C.
The basic goal is straightforward:

* A few geometric primitives (sphere, plane, cylinder)
* Direct lighting
* Scene editing without restarting the program
* And display via MiniLibX

> 💡 *Image here: basic render (simple shapes, hard shadows) matching the original subject*
> *Caption: Render meeting the minimal requirements of miniRT.*

But from the very beginning, with [madelvin](https://github.com/delmath), we wanted to go further — test the limits of the project, and see how far we could push both it and ourselves by exploring new things.

## A full-blown path tracer

We quickly moved towards a more realistic approach by implementing a full **path tracer**.
The goal: physically accurate lighting, handling complex scenes — while keeping a C-based core, even if we made one exception for performance: a **compute shader** to speed up the heavier steps.

> Note: the compute shader wasn’t an excuse to skip optimization in C — rather a way to handle more “extreme” scenes. (The program could render one sample in 1080p of a 2-million-triangle scene in 7s with a single CPU thread of a school's Mac)

Main features we implemented:

* **Path tracing** with multiple bounces
* Physically-based materials: reflection, transparency, emission
* **BVH acceleration**
* Support for **HDRI skyboxes** with **importance sampling**
* And many more features you'll find throughout this wiki

> 💡 *Image: realistic scene with metal, glass, soft lighting*
> *Caption: Example path tracing render with complex materials.*

## Built for complexity

The engine is designed to remain usable, even on heavy scenes.
Some of the features built with that in mind:

* `.obj` model loading
* Smooth camera movement
* Progressive rendering to watch the image converge
* Graphical interface to edit the scene on the fly

> 💡 *Image: dense scene like Sponza or San Miguel (depending on the top one)*
> *Caption: Complex scene rendered with path tracing, BVH accelerated.*

## What this wiki is for

This wiki gathers the technical documentation for all major parts of the project:

* Details on [path tracing](Ray-tracing-&-Material) and our material system
* [BVH](BVH) acceleration structure
* Object handling via [primitives](primitive-objects) or [`.obj` imports](custom-objects)
* Lighting with [point/directional sources](Lights), [caustics](Caustics), and sampling from [HDRI skyboxes](Skybox)
* **Parsing** of image formats ([png](PNG-Parsing), [hdr](HDR-Parsing), [bmp](BMP-Parsing))
* [Post-processing](Post-Processing), [debug modes](Debug)
* And much more — explore it all via the sidebar on the right

## More renders

> 💡 *Images: several different renders, varied moods*
> *Caption: A few scenes rendered with the engine — interiors, exteriors, translucent objects, and more.*
