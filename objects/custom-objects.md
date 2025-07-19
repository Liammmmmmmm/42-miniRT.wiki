# Anatomy of an `.obj` File

An `.obj` file is a standard, text-based format for defining 3D geometry, which makes it easy to read and edit. Each line begins with a keyword (or "flag") that defines the type of data on that line.

Here are the most essential declarations you will find:
<br><br>

### `o` - Object Name
The `o` declaration assigns a name to the geometry section that follows it. This is very useful for organizing a file that contains multiple models or parts of a single model.

**Syntax:** `o [object_name]`

**Example:**
```obj
...
f 1/2/1 5/1/1 1/4/5

o PlayerCharacter
v -14 1 15
...
```

### `v` - Vertex
The v declaration defines a point (a vertex) in 3D space with its X, Y, and Z coordinates.

**Syntax:** `v [x] [y] [z]`

**Example:**
```
# A vertex located at x=1.0, y=0.5, z=2.0
v 1.0 0.5 2.0
```

### `vt` - Vertex Texture
The vt declaration specifies a vertex's UV mapping coordinate. It indicates how a 2D image (the texture) should be "wrapped" onto the 3D model.

u is the horizontal coordinate.
v is the vertical coordinate.

Coordinates typically range from 0.0 to 1.0. An optional third coordinate, w, can be used for volumetric textures.

**Syntax:** `v [x] [y] [z]`
Syntax: vt [u] [v] (w)

**Example:**
```
# A UV coordinate at the center of the texture image
vt 0.5 0.5
```
### `vn` - Vertex Normal
The vn declaration defines a normal vector for a vertex. The normal is a vector that is perpendicular to the surface at the vertex. It is crucial for lighting calculations, as it determines how light reflects off the surface, creating shading effects.

**Syntax:** `vn [x] [y] [z]`

**Example:**
```
# A normal pointing straight up along the Y-axis
vn 0.0 1.0 0.0
```
### `f` - Face
The f declaration is one of the most important: it defines a polygonal face (most often a triangle or a quad) by connecting previously defined vertices (v), texture coordinates (vt), and normals (vn).

**Syntax:** `f Vertices / Texture Coordinates / Normals: f v1/vt1/vn1 v2/vt2/vn2 v3/vt3/vn3 ...`
```
Complete Example:
# Vertex, UV, and Normal definitions
v -1.0 1.0 0.0
v 1.0 1.0 0.0
v -1.0 -1.0 0.0
v 1.0 -1.0 0.0

vt 0.0 1.0
vt 1.0 1.0
vt 0.0 0.0
vt 1.0 0.0

vn 0.0 0.0 1.0

# Create a face (a quad) using the definitions above.
# Format: v/vt/vn
f 1/1/1 2/2/1 4/4/1 3/3/1
```

### other type (ignored by our parsing)

**p** - Defines a series of points in space.<br>
**l** - Defines a line by connecting a series of vertices.<br>
**vp** - Vertex in parameter space, used to define these curves and surfaces.<br>
...<br>

# How Our .obj Parser Works
Our parser processes .obj files in a three-stage pipeline. This approach is designed for efficiency, transforming raw file data into a scene-ready, optimized 3D object.

### Stage 1: Reading and Staging Raw Data
This initial stage focuses on reading the `.obj` file and organizing its contents into temporary, raw data lists.

**File Reading:** The process starts in `parse_obj()`, which calls `read_file_to_temp_data()` to read the file line by line.

**Data Identification:** Each line is checked for a recognized prefix:
<br>        `o`: The object's name is extracted and stored.
<br>        `v`: A vertex position is parsed and added to `temp_positions`.
<br>        `vn`: A vertex normal is parsed and added to `temp_normals`.
<br>        `vt`: A texture coordinate is parsed and added to `temp_uvs`.

**Face Triangulation:** The `f` (face) line is handled by `parse_face()`. Our parser supports complex polygons (N-gons) by converting them into triangles using a **fan triangulation** method.

* Example: A quad `f v1 v2 v3 v4` is split into two triangles: `(v1, v2, v3)` and `(v1, v3, v4)`.
* The resulting index triplets `(v/vt/vn)` are stored in a flat list, `temp_faces`.

**Outcome:** Four simple lists containing all positions, normals, UVs, and triangulated face indices from the file.

### Stage 2: Building an Optimized Indexed Mesh
This is the most critical optimization step. To avoid duplicating vertex data, we create an **indexed mesh**.
* Vertex Caching: `build_indexed_mesh()` uses a **vertex cache** (a hash map) to ensure each unique vertex (a combination of position, normal, and UV) is stored only once.
* Indexing Process: The parser iterates through the `temp_faces` list. For each vertex reference:
<br>          1.   A unique **hash** is generated from its `v/vt/vn` indices.
<br>          2.   The cache is checked for this hash.
<br>          3.   **If found**, the existing vertex's index is reused.
<br>          4.   **If new**, a new vertex is created, added to the final vertex buffer, and its index is added to the cache.

**Outcome:** A `t_mesh` struct with two highly efficient arrays:
* `vertices`: A compact buffer of all unique vertices.
* `indices`: An array where every three integers define a triangle.

# Stage 3: Finalizing the Object
The final stage, handled by `flatten_mesh_to_object()`, transforms the generic `t_mesh` into a ready-to-render `t_custom_object`.
* **Triangle Construction:** The function iterates through the indices array, taking three indices at a time to form a triangle.
* **Applying Transformations:** For each vertex, the parser applies the object's transformations in order:
<br>     1. **Scale:** Multiplies the vertex by the object's `scale` vector.
<br>     2. **Rotation:** Rotates the vertex based on the `orientation` vector.
<br>     3. **Position:** Translates the vertex to its final world `position`.
* **Bounding Box:** Finally, `compute_custom_obj()` calculates the object's axis-aligned bounding box (AABB) for rendering and physics optimizations.

**Outcome:** A fully prepared `t_custom_object`, with all its triangles correctly defined and positioned in world space, ready to be integrated into the scene.
