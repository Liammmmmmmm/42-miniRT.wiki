# 🌳 Bounding Volume Hierarchy (BVH)

The **Bounding Volume Hierarchy** is an acceleration structure used to speed up ray tracing. Instead of testing each ray against every object in the scene, we organize primitives into a tree of bounding volumes. This drastically reduces the number of ray-primitive intersection tests.

---

## What is a BVH?

A **BVH** is a binary tree where:

* Each **leaf node** contains one or more primitives (e.g. triangles, spheres).
* Each **internal node** contains an AABB (Axis-Aligned Bounding Box) that encloses the bounding boxes of its children.

[BVH illustration](https://imgur.com/zUdjYgb.png)

When a ray is traced, it first tests intersections with the root's bounding box. If it intersects, we recurse into the children. If not, we discard that entire subtree. This early rejection is the core benefit of the BVH.

---

## BVH Construction

The BVH is built recursively. The general algorithm is:

1. Compute the AABB of the current set of primitives.
2. If the number of primitives is below a threshold (often 1 or 2), create a **leaf node**.
3. Otherwise:

   * Choose a **splitting axis** (commonly the longest axis of the current bounding box).
   * **Sort** the primitives along that axis.
   * **Split** the list into two halves (we use the median for a balanced tree).
   * Recursively build left and right subtrees.

This produces a balanced tree if the primitives are uniformly distributed, and helps reduce traversal time.

### Alternative Splitting Strategie

* **Surface Area Heuristic (SAH)**: More expensive but yields better trees. Evaluates the cost of all possible splits.

---

## Iterative BVH Construction

While recursive construction is natural, an **iterative version** is useful when recursion depth is limited or when multithreading (or if you want to put it on the gpu 👀).

To implement BVH construction iteratively:

* Use an explicit **stack** or **queue** of node build tasks.
* Replace recursion with a loop that pops one task at a time.
* Each task contains: the range of primitives, depth, and possibly a precomputed bounding box.

This allows better control over memory usage and easier parallelization.

---

## Traversal (Ray → BVH)

Ray traversal is usually done **recursively** or **iteratively with a stack**.

### Recursive Traversal

1. Test the ray against the current node's AABB.
2. If it hits:

   * If it's a leaf, test the ray against the contained primitives.
   * If it's an internal node, recurse into both children (near child first for early termination).
3. Return the closest hit (if any).

IDÉALEMENT UNE ILLUSTRATION D'INTERSECTION AVEC LE BVH

### Iterative Traversal

Use an explicit **stack** to manage the node traversal order. Push the two children of an intersected node (ordered by distance). At each step:

* Pop the next node.
* If it’s a leaf, test all its primitives.
* Otherwise, push its children.

This version avoids call stack overflow and is better suited for GPU ray tracing or constrained environments.

---

## Performance Considerations

* **Bounding box quality** is crucial. Loose boxes cause more unnecessary traversal.
* **Split criteria** impact both build time and runtime speed.
* **Leaf size** (number of primitives per leaf) is a trade-off between tree depth and intersection cost.
* **Rebuilding** the BVH dynamically (for animations or scene edits) can be expensive. We could implement something to only change the boxes of the edited parts.

---

## ✅ Summary

| Concept         | Purpose                                       |
| --------------- | --------------------------------------------- |
| Bounding Box    | Early rejection of ray-primitive tests        |
| Recursive Build | Clean and readable, but harder to parallelize |
| Iterative Build | Easier to manage, scalable                    |
| Traversal       | Recursively or with a stack for control       |
| Optimization    | Choice of splitting strategy & leaf size      |

> *📸 Suggested image:* Overview diagram summarizing the full traversal and bounding volume logic from ray to primitive.
