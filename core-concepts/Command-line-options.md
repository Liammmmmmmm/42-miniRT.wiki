
Differents options are available in our miniRT, basics ones and more complex ones.

In order to use an option, you need to run miniRT with the scene before the parameters

#### `--max-samples=x`

Sets the maximum number of samples for a render.

#### `--output-dir=/dir_example/`

Specifies the output directory where rendered images are saved, to avoid cluttering the home directory.

#### `--auto-export`

Automatically exports the current frame once the maximum number of samples is reached.

#### `--no-display`

Disables the image preview and replaces it with a minimal UI displaying useful information such as average time per sample and estimated time remaining.

#### `--animate=""`

Defines an animation for the scene and generates all frames accordingly. (more informations in the [next page](Animation-System))

#### `--standard-galactic-alphabet`

If you can fluently read the standard galactic alphabet, this option is for you

#### `--caustic=<photons_per_light>;<search_radius>;<normalization_factor>`

Enables the rendering of caustics, which are the light patterns created when light is refracted or reflected by curved objects. (more informations in the [Caustics and Photon Mapping](Caustics page))