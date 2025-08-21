[French version of the page here](Distributed-computing-FR)

# Path Tracing on GPU with Compute Shaders (GLSL)

## Basic Goal: Conquering the GPU

At first, our ambition was simple — almost naïve: port our single-threaded CPU path tracer, written in C, into a broader, faster realm — the GPU. Armed with our (nonexistent) GLSL knowledge and a well-oiled codebase, we expected a straightforward translation journey, a calm stroll from C to shader land.

But **HELL NO**, what we faced was anything but peaceful.

We declared war.

---

From the very first steps, the GPU made it clear: nothing would be handed over easily. The slightest oversight, a minor logical error, would manifest as an **onslaught of corrupted pixels**, a **visual noise demon** devouring the screen in chaotic hunger. Forget about `printf`, forget about a debugger — here, debugging means **encoding floats into colors**. Literally, stuff like `vec3(color.x / max_value)` eyeballed directly, or crude hacks like `vec3(some.precise.value == 42.42)`.

Every error was a riddle. Every bug, a boss fight.

And then came the **swamp of compilation time**. Our final shader — manually concatenated from dozens of GLSL files (no `#include`, no real modularity — again, we knew nothing about shaders) — turned into a bloated monster. Over **11 minutes** to compile. Eleven minutes *per iteration*. An eternity. Every test, every tiny tweak, became a sacrifice.
Time became the enemy.

But the worst, our true nemesis, was the **arbitrary and petty 16 SSBO limit**. With every added data block — textures, materials, geometry, lighting — the noose tightened. The GPU, merciless, would crash the moment we dared declare one buffer too many. We had to merge, compress, shove, and betray every ounce of clean architecture just to **squeeze into a pathetically limited space**.

And let’s not forget **the curse of long loops**: if a single thread runs over 16 seconds, the GPU **gives up**. No “sorry”, no “try again later” — just a **silent crash**. Too complex a scene? Too deep a caustic? BAM. Gone. The infinite loop was judged and executed.

---

So yeah, it was supposed to be a simple translation.
It turned into an **odyssey**.
But we came back. With working shaders, and a path tracer that spits pixels at the speed of light (literally — well, almost).

And there, on map 42, a lone red sphere still stands proud — the last survivor of a long and bloody war.
For the curious, the scars of that past can be seen in [commit 0c271dc](https://github.com/Liammmmmmmm/42-miniRT/commit/0c271dc).
Let them never be forgotten.

## 2. Compilation Pipeline

Alright, now for some serious stuff. Let’s start with the **GLSL shader compilation pipeline**.

We chose (or rather, *discovered after the fact*) a *very manual* approach:
Our GLSL files are written **without a preprocessor**. Not out of philosophy, but because we simply didn’t know the GLSL preprocessor (with `#include`, `#define`, etc.) even existed. The result? **No native modularity**, no clean way to include snippets — each file is manually concatenated **in the correct order**.

Compilation happens **at runtime**, via OpenGL.
GLSL files are loaded, concatenated into a `char *` array, then sent straight to `glShaderSource`.

### Issues Encountered

The **main problem** is that once all sources are merged, the final shader quickly becomes **huge**. As our engine grew (BVH, texturing, importance sampling, etc.), compile times exploded, reaching **up to 11 minutes** on some beefy machines.

To bring that down (at the cost of our sanity during debugging), we were forced to **manually inline** a large chunk of our functions.
This cut compile time to around **3 minutes**, but at the cost of total readability collapse: over **2500 lines** in the final shader, 500 lines in a single function, repeated logic everywhere, no structure, and a headache with every change.

We did, of course, keep the non-inlined versions for readability outside of final builds.

**Zero modularity, OpenGL’s implicit caching, but no real reuse.**
Any change, no matter how small, means recompiling **everything**.

It’s a raw, archaic pipeline — but it worked. And that’s what let us push through the structural limitations of the language and API.

## 3. CPU → GPU Data Transfer

We didn’t expect **moving memory from RAM to VRAM** to be so painful. Naively, we imagined loading textures and scene data would involve a few buffers and API calls.

Of course not.

In our case, **all** the data — scene, geometry, materials, cameras, textures, BVH, etc. — is sent to the GPU via **SSBOs** (Shader Storage Buffer Objects). It's the only mechanism flexible enough that we could use to hold large, complex structures.

But of course, things weren’t that simple.

One of the first traps was **memory alignment**. In GLSL, a struct containing a `vec3` doesn’t take up 12 bytes — it’s **aligned to 16 bytes**. If you don’t respect that constraint on the CPU side, your data arrives misaligned, corrupted, or worse: *seemingly* correct.

So we had to:

* Manually add **padding** to our C structures to keep everything aligned with what the GPU expects,
* Or sometimes **exploit the gaps** left by alignment rules to sneak in small variables (booleans, standalone floats...) — but only if we fully understood the packing rules.

It’s an invisible detail at runtime, but a nightmare of **silent debugging** when things don’t line up.

After dealing with alignment issues, we hit a wall with textures.

### No Bindless Textures

Using `sampler2D[]` or any kind of dynamic access to multiple textures? Forget it.
Why? Because **bindless textures aren’t compatible with compute shaders** in the OpenGL context we’re using.
Result: can’t even pass a basic texture array.

### No Texture Atlas

The classic workaround — packing all textures into a **single large image (texture atlas)** — doesn’t work here.
Why? Because users can load **any scene**, with **multiple 4K textures**, arbitrarily. We can’t guarantee they’ll all fit in one image, nor can we preallocate an atlas big enough without wasting VRAM or hitting hardware limits.

### No 3D Image Stack

We considered using a **3D image**, like a texture stack. But again — dead end.
User-provided textures can be **50 images of varying sizes**. No fixed size = no usable 3D image.

### The Janky Solution: Textures in SSBOs

The only viable approach was to **manually encode textures into SSBOs**.
Each texture becomes a `vec4` array, with metadata (width, height, global offset, etc.). We lose all hardware optimizations for texture sampling, and we have to **sample manually** inside the shader.

It’s bloated, verbose, and inefficient — but it’s **the only general-purpose solution** we found to support a variable number and size of textures, with no assumptions upfront.

## 4. Technical Limitations Encountered

### a. SSBO Limit

GLSL sets a fairly low limit on how many SSBOs you can access simultaneously: **16** on many drivers.
And since we chose to send *everything* via SSBOs (objects, materials, textures, lights, etc.), this quickly became a critical constraint.

To work around it, we had to:

* **Compact** data as much as possible,
* **Merge** logically separate buffers,
* **Reuse structures**, even at the cost of clarity.

For example, we use **a single list for spheres, cones, and cylinders**, with a unified struct containing all common fields, and flags to differentiate specific types.
It’s ugly, but it works.

### b. Compilation Time (again)

Already discussed in the compilation section, but to recap:
The shader gets too big, and **GLSL takes several minutes to compile**, especially without modularity.

We worked around this by **cramming all logic into a massive single function (\~500 lines)** and nuking most intermediate helpers.
It speeds up compilation slightly but kills readability.

### c. Long Loops = Crash

On certain GPUs or drivers, any **loop lasting over 16 seconds** on a single thread causes the shader to **abort silently**.
No error, no warning — just a hard stop with zero feedback.

This directly impacted some advanced features, such as:

* **Caustic rendering**, which can easily take over 16s per thread.

Our workaround?

* We had to **switch algorithms**, dropping structures like the **KD-tree** (too deep, traversal too costly),
* And replacing them with simpler, more stable alternatives like a **spatial grid**, avoiding long traversals.

---

In short: between the **arbitrary language limits**, the **silent timeouts**, and the **resource constraints**, writing a ray tracer on GPU with OpenGL compute shaders is like walking through a minefield in flip-flops.


## 5. Performance

The **performance gain is real**, but **heavily scene-dependent** (number of objects, materials, texture sizes, etc.).

On medium-to-complex scenes, we’ve seen a **10× speed-up** compared to our single-threaded CPU version.
This boost enabled us to go from image-by-image rendering to a **smooth interactive system**, with **real-time movement** and progressive updates.

Of course, the more the scene stresses the GPU (huge textures, high bounce counts, dense sampling), the more the gain flattens out. But even in worst-case scenarios, the GPU version remains **vastly more usable** than the CPU one.


## 6. Conclusion

**Migrating a CPU ray tracer to GPU compute shaders is possible**, but **barely scalable** without access to modern features like:

* **Bindless textures**,
* **Dynamic buffer management**,
* Or more flexible pipelines like **Vulkan** or **CUDA**.

The **“shader-only”** GLSL approach with compute shaders and OpenGL **quickly hits its limits**:

* in code size,
* in modularity,
* in resource count,
* and in developer ergonomics (nonexistent debugging, slow compilation, silent failures...).

Our general shader ignorance certainly didn’t help either — we’ll do better next time :)
