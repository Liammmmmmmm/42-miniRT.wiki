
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

#### `--load-render=saved_render.rts`

You can save a render state with the key `O` while rendering. It will save a file with the current render (brut accumulation).
With this option you can load this file to start the render from this accumulation.

#### `--compute-cpu`

Just compute the image on the cpu instead of the gpu.

#### `--max-bounces=X`

Set the max bounce amount for a ray. It can be changed in the UI to.

#### `--triangle-one-sided`

Display the triangles objects only on the side of their normal

#### `--server=PORT@passowrd`

Launch miniRT as a server that will not calculate any frame, but command a network of clients.
Once launched, you can connect passive client by typing `link ipClient` in the standard input.

#### `--client=SERVER_IP:PORT@password`

Connect to a server. This option allow the program to be launched without a scene because the server will send it. You can deconnect the client by typing exit in the standard input.

#### `--animate=""`

Defines an animation for the scene and generates all frames accordingly. (more informations in the [next page](Animation-System))

#### `--caustic=<photons_per_light>;<search_radius>;<normalization_factor>`

Enables the rendering of caustics, which are the light patterns created when light is refracted or reflected by curved objects. (more informations in the [Caustics page](Caustics-and-Photon-Mapping))

#### `--standard-galactic-alphabet`

If you can fluently read the standard galactic alphabet, this option is for you