# Debug Modes

To better understand what the renderer is doing internally, we implemented several **debug visualization modes**. These modes replace the final image with internal data, converted into visible colors. They're not meant to look good — just to expose what the engine is doing.

## Normals Visualization

The current implemented mode converts **surface normals** into RGB colors. Each component of the normal is mapped from the range `[-1, 1]` to `[0, 1]` for display.

This mode is useful to:

* Check if normals are oriented correctly
* Detect issues with smooth shading or geometry interpolation
* Spot artifacts in the intersection logic (bad normal = bad color)

*IMAGE D'ILLUSTRATION*

## Coming Soon: BVH Depth Debug

Another planned debug mode is **BVH depth visualization**. The idea is to display how deep in the BVH hierarchy each hit is:

* **Shallow hits** (close to root) will appear with one color
* **Deep hits** (many traversal steps) will fade towards another

This will help:

* Identify problematic geometry that causes deep or inefficient traversals
* Visualize how well the BVH structure adapts to the scene

We might map the depth to grayscale (black = root-level, white = max-depth), or use a heatmap-style gradient.

*IMAGE D'ILLUSTRATION*

## Why Use Debug Modes?

Debug modes are not a luxury. They’re essential when building a path tracer from scratch — especially to catch subtle bugs early:

* Wrong normals cause lighting to break silently
* Incorrect BVH leads to massive performance drops or missed hits
* With debug modes, problems become **visible**, not just *wrong numbers*

More debug views might be added later — for instance:

* UV mapping check
* Material IDs
* Ray bounce counts
