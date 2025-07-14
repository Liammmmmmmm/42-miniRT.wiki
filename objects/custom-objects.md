# Anatomy of an `.obj` File 🗿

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

other type

- p : Définit une série de points dans l'espace.
- l : Définit une ligne en connectant une série de sommets.
- vp : Sommet dans l'espace des paramètres, utilisé pour définir ces courbes et surfaces.
- ...

exemple

un cube

- 1 les vertex

- 2 les normal

- 3 les uv [Texture System](Textures)

- 4 les face

---

#### Obj parser

