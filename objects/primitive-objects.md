## Primitive Shapes (Quadratic Surfaces)

At the core of this ray tracer is a minimal set of **primitive shapes**, all described or derived from **quadratic surfaces**. This choice allows analytical intersection tests, precise surface normals, and unified treatment of geometric objects without relying on tesselation or polygon meshes (except for custom OBJ models).

### Mathematical Foundation

All these shapes are either:

* Directly defined by an **implicit second-degree equation** of the form:

$$
Ax^2 + By^2 + Cz^2 + Dxy + Exz + Fyz + Gx + Hy + Iz + J = 0
$$

* Or can be **reduced** to simpler forms of this type through symmetry and coordinate alignment (e.g. cones, cylinders, hyperboloids along the Y-axis).

This allows computing ray intersections by substituting the ray equation into the surface equation, resulting in a **quadratic equation in t** (the ray parameter), which is solvable analytically.

---

### Supported Primitives

![Primitives](https://imgur.com/zx3LZ4E.png)
> Here are our magnificient primitives (no plane are present however).

#### Sphere (`sp`)

A sphere is defined by a center point `C` and a radius `r`. Its implicit equation is:

$$
(x - x_0)^2 + (y - y_0)^2 + (z - z_0)^2 = r^2
$$

---

#### Infinite Plane (`pl`)

A degenerate quadric defined by a normal vector and a point:

$$
\vec{n} \cdot (\vec{p} - \vec{p}_0) = 0
$$

* Treated as a special case: no curvature, infinite in extent.

---

### Cylinder (finite)

Generalized quadric surface of the form:

$$
x^2 + y^2 = r^2
$$

This represents an infinite cylinder along the Z-axis. In your ray tracer, cylinders are **oriented along an arbitrary axis** and **clipped to a fixed height**.

They are composed of:

* a **lateral surface** (nappe) following the quadric above,
* **two end caps** (disks) to close the shape.

The actual intersection checks involve:

* solving the quadratic equation for the nappe,
* then checking whether the hit lies within the height bounds,
* and testing intersection with the caps if necessary.

---

### Cone (finite)

Special case of the general quadric:

$$
x^2 + y^2 = (k z)^2
$$

Where `k` is the slope, related to the cone's opening angle.

As with the cylinder:

* the cone is **oriented along a custom axis**,
* **clipped to a finite height**, starting at the base and going to the apex.

The cone is composed of:

* the **lateral surface** defined by the equation above,
* **one circular cap** at the base (a disk perpendicular to the axis).

Only intersections inside the height bounds are valid.

---

#### Hyperboloid (`hb`)

Generalized quadric of the form:

$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} - \frac{z^2}{c^2} = k
$$

Where `k` controls the curvature shape:

* `k > 0`: Two-sheet hyperboloid
* `k = 0`: Cone
* `k < 0`: One-sheet hyperboloid

This primitive is very flexible and can represent more complex, smooth curved surfaces. Like cones and cylinders, it is oriented along a custom axis and clipped to a fixed height.

---

#### Triangle (via OBJ)

Triangles are **not** analytical surfaces but are supported via:

* Custom OBJ loading (`cu`): meshes are decomposed into triangle primitives.
* Possibly built-in triangle definition if needed.

Intersection is computed via Möller–Trumbore or barycentric methods. They are **slower** than quadrics and used only when necessary (complex models, non-analytical shapes).

---

### Why Quadratics?

Choosing quadrics over polygons or voxel grids has multiple advantages:

* **Analytical intersection**: Fast and exact (no approximations).
* **Smooth curvature**: Ideal for realistic shading and lighting (esp. specular and reflections).
* **Less memory**: No need to store millions of triangles.
* **Consistent normals**: Derived directly from the surface derivative, no normal maps needed (though supported).



