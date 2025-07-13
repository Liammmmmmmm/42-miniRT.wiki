[English version of the page here](Textures)

# Texturing dans notre miniRT

Dans miniRT, on a voulu aller un peu plus loin que le simple modèle diffuse + spéculaire classique. Chaque matériau peut utiliser plusieurs textures pour moduler ses propriétés physiques. On s’est notamment inspirés de Blender pour la structure des matériaux (sans aller aussi loin évidemment), et même si on est pas au niveau d’un moteur comme Cycles, on peut quand même obtenir des rendus assez réalistes.

## Types de textures supportées

Un matériau peut avoir des textures pour les propriétés suivantes :

* **Albedo** : la couleur de base de la surface.
* **Metallic** : contrôle le caractère métallique de la surface (entre 0 et 1).
* **Roughness** : détermine à quel point la surface diffuse la lumière (plus c’est rugueux, plus la réflexion est floue).
* **Ambient Occlusion** : zones localement ombrées, sans lumière indirecte.
* **Transmission** : transparence du matériau (verre, eau...).
* **Emission (couleur + intensité)** : pour les objets lumineux.
* **Normal map** : modifie les normales localement pour simuler du relief sans géométrie.

Toutes ces textures sont optionnelles. Si une texture n’est pas fournie, on utilise une valeur constante pour l’ensemble de l’objet.

## Formats d’image

On supporte trois formats d’image :

* **PNG** : compressé, donc pratique pour éviter d’avoir 36 Go de textures.
* **BMP** : non compressé, donc plus simple à parser.
* **HDR** (Radiance `.hdr`) : utilisé pour la skybox (et éventuellement pour d'autres données en float).

## Sampling des textures

À chaque intersection avec un objet, on récupère ses coordonnées UV. Ces coordonnées sont dans l’intervalle \[0, 1] et sont projetées sur les axes X et Y de l’image.

La méthode pour générer les UV dépend du type d’objet :

* Les primitives (sphère, plan, cylindre…) ont leurs propres formules de mappage UV.
* Les objets `.obj` utilisent les UV définis dans le fichier pour chaque sommet. On fait donc une interpolation barycentrique pour obtenir les UV au point d'impact.

Une fois les UV calculés, on lit le pixel correspondant dans l’image. La valeur extraite sert ensuite à moduler la propriété du matériau à ce point.

## Normal et bump mapping

On supporte les bump maps, mais on les convertit directement en normal maps dès le chargement. On se concentre donc uniquement sur le normal mapping à l'exécution.

Le normal mapping est basé sur une texture RGB qui encode une normale dans le tangent space. Voici comment c’est appliqué :

* On récupère la normale de base de l’objet.
* On construit un repère tangent/bitangent/normal.
* La normale issue de la texture (remappée de \[0, 255] vers \[-1, 1]) est transformée dans le repère monde.
* Cette nouvelle normale est utilisée pour tous les calculs d’éclairage.

Ça permet d’ajouter du détail visuel sans géométrie supplémentaire.

## Détails et interactions

* **Roughness** et **metallic** sont souvent utilisés ensemble pour simuler des matériaux PBR crédibles.
* L’**émission** peut être contrôlée à la fois par une couleur et une intensité, ce qui permet de faire des néons ou des objets lumineux variés.
* La **transmission** est modulée par texture, mais l’**IOR** (indice de réfraction) est une valeur fixe (pas de texture IOR).
