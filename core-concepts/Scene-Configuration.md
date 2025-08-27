## Scene File Format

Scenes in this path tracer are defined using a plain text configuration file with a custom syntax. The file must have the extension `.rt`. Each line defines a resource or object, prefixed by a type identifier such as `tex`, `mat`, `sp`, `pl`, etc. The format is human-readable and easy to modify manually or generate programmatically.

![caustic exemple](https://imgur.com/k5wwCGw.png)

### Overview

A complete scene typically contains:

* **Textures**: Image-based data for materials.
* **Materials**: Defines surface properties, using textures or constants.
* **Geometry**: Objects like spheres, planes, meshes, etc.
* **Lights**: Light emitters.
* **Camera**: Viewpoint and direction.
* **Ambient lighting**: Environment map or constant.
* **Screen size**: Optional control for render resolution.

---

### Textures (`tex`)

Defines a texture by name and type (image, checker_local, checker_global). Mostly used in materials.

For the type `image` you just have to give the path to the image
```
#    name         type    path
tex  texture_name image   assets/textures/example.[bmp|png|hdr]
```

For the type `checker_local` and `checker_global` you have to give the scale, and the 2 colors of the checker
```
#    name         type                     scale    color1   color2
tex  texture_name checker_[local|global]   <scale>  <r,g,b>  <r,g,b>
```

---

### Materials (`mat`)

Materials are assigned to objects and describe how rays interact with surfaces.

```
#    name       albedo_texture   metallic         roughness       ior      transmission     ambiant_occlusion  emission_strength  emission_color   scale    normal_map  normal_intensity
mat  mat_name   <r,g,b|texture>  <value|texture>  <value|texture> <value>  <value|texture>  <value|texture>    <value|texture>    <r,g,b|texture>  [value]  [texture]   [value]
```

---

### Objects

#### Spheres (`sp`)

```
#   position  diameter  material
sp  <x,y,z>   <value>   <r,g,b|texture>
```

#### Cylinders (`cy`)

```
#   position  orientation  diameter  height   material
cy  <x,y,z>   <x,y,z>      <value>   <value>  <r,g,b|texture>
```

#### Cones (`co`)

```
#   position  orientation  diameter  height   material
co  <x,y,z>   <x,y,z>      <value>   <value>  <r,g,b|texture>
```

#### Hyperboloids (`hb`)

```
#   position  orientation  height   a        b        c        shape    material
hb  <x,y,z>   <x,y,z>      <value>  <value>  <value>  <value>  <value>  <r,g,b|texture>
```

* `a b c`: Coefficients for the quadric surface.
* `shape`: Controls how “pinched” or “stretched” the form is.

#### Planes (`pl`)

```
#   position   normal   material
pl  <x,y,z>    <x,y,z>  <r,g,b|texture>
```

#### Meshes / OBJ files (`cu`)

```
#   position  orientation  scale    path                material
cu  <x,y,z>   <x,y,z>      <x,y,z>  assets/obj/___.obj  <r,g,b|texture>
```

* Requires an OBJ file.
* Supports transformations (translation, rotation, scaling).

---

### Point of light (`l`)

```
#  position  power    color
l  <x,y,z>   <value>  <r,g,b>
```

---

### Directional light (`dl`)

```
#   orientation  power    color
dl  <x,y,z>      <value>  <r,g,b>
```

---

### Camera (`C`)

```
#  position  orientation  fov
C  <x,y,z>   <x,y,z>      <value>
```

Defines the camera position and the direction it looks toward. FOV is in degrees.

---

### Ambient Light (`A`)

```
#  strength   skybox
A  <value>    <r,g,b|texture>
```

* When a skybox is set, it's used as the environment lighting. The render will be better with an HDRi skybox

---

### Render Size (`W`)

```
#  window_width  window_height  render_width  render_height
W  <value>       <value>        [value]       [value]
```

* Without any render width, it is set as default to the window size.
