[English version of the page here](Home)

# Overview

![Sponza](https://imgur.com/QvYqsTx.png)
> Notre miniRT sur Sponza

## Un simple raytracer... à première vue

Ce projet est basé sur **miniRT**, un projet du cursus 42 qui consiste à coder un raytracer minimaliste en C.
L’objectif de base est simple :

* Quelques primitives géométriques (sphère, plan, cylindre)
* Un éclairage direct
* Une edition de scène sans redémarrage du programme
* Et un affichage via MiniLibX

![requirements](https://imgur.com/WAFxGO7.png)
> Voici un rendu type dépassant déjà les attentes du sujet.

Mais dès le départ, avec [madelvin](https://github.com/delmath), on a voulu aller plus loin, tester les limites du projet, et voir jusqu'où on pouvait pousser ce projet, et nous pousser nous même découvrir de nouvelles choses.

## Un path tracer complet

On s’est rapidement orientés vers une approche plus réaliste, en implémentant un **path tracer** complet.
Le but : un rendu fidèle à la physique de la lumière, capable de gérer des scènes riches, tout en gardant une base en C — quitte à faire une exception côté calcul, avec un **compute shader** pour accélérer certaines étapes lourdes.

> Je précise que le compute shader n'etait pas une excuse pour ne pas pousser nos performance en C, mais plutôt pour pouvoir aller dans des scènes plus "Extremes". (Le programme pouvait générer 1 sample en 1080p d'une scène à 2 millions de triangles en 7s en single core CPU d'un Mac de l'école)

Parmi les principales fonctionnalités qu'on a implémenté :

* **Path tracing** avec multiples rebonds
* Matériaux physiques : réflexion, transparence, émission
* Accélération via **BVH**
* Support des **skyboxes HDRI** avec **importance sampling**
* Et plein d'autres choses à découvrir dans ce wiki

![dinner table](https://imgur.com/b63ZIF1.png)
> Example path tracing render with multiple differents materials.

## Conçu pour la complexité

Le moteur est conçu pour rester utilisable, même sur des scènes lourdes.
Quelques-unes des fonctionnalités prévues pour ça :

* Chargement de modèles `.obj`
* Caméra fluide
* Rendu progressif pour voir l’image s'améliorer
* Interface graphique pour ajuster la scène à la volée

![church](https://imgur.com/RMNrfSz.png)
> Light throught colored glass

## À quoi sert ce wiki ?

Ce wiki rassemble la documentation technique de toutes les parties importantes du projet :

* Détails sur le [path tracing](Ray-tracing-&-Material) et notre système de matériaux
* Arbre d'accélération [BVH](BVH)
* Gestion des objets via [primitives](primitive-objects) ou import de [fichiers `.obj`](custom-objects)
* Éclairage via [sources ponctuelles/directionnelles](Lights), [caustiques](Caustics) et sampling via [skybox HDRI](Skybox)
* Le **parsing** des formats d'image ([png](PNG-Parsing-FR), [hdr](HDR-Parsing-FR), [bmp](BMP-Parsing))
* [Post-traitement](Post-Processing), [modes debug](Debug)
* Et bien plus encore, à découvrir via la sidebar à droite

## Plus de rendus

![low poly snowy house](https://imgur.com/2TyJPyi.png)
> A low poly snowy house

![ruin scan](https://imgur.com/CmThDod.png)
> Render of a 3d scanned ruin

![dragon in a box](https://imgur.com/H4MObPD.png)
> Glass dragon in a box, inspired by [@SebastianLague](https://www.youtube.com/@SebastianLague)

![mirror](https://imgur.com/dKkyjzc.png)
> A plane and a sphere, with a great metallic checker

![Primitives](https://imgur.com/zx3LZ4E.png)
> Nos magnifiques primitives exposées dans un musée (il n'y a pas de plan dans la scène par contre).