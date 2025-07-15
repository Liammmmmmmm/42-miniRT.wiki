[English version of the page here](Home)

# Overview

> 💡 **À insérer tout en haut de la page** :
> 🖼️ **Image plein écran d’un rendu marquant** — scène Sponza ou San Miguel, haute résolution, avec lumière naturelle, GI visible, matériaux variés.
> *Légende : Notre miniRT*

## Un simple raytracer... à première vue

Ce projet est basé sur **miniRT**, un projet du cursus 42 qui consiste à coder un raytracer minimaliste en C.
L’objectif de base est simple :

* Quelques primitives géométriques (sphère, plan, cylindre)
* Un éclairage direct
* Une edition de scène sans redémarrage du programme
* Et un affichage via MiniLibX

> 💡 *Image ici : rendu basique (formes simples, ombres dures) conforme au sujet original*
> *Légende : Rendu correspondant aux attentes minimales de miniRT.*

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

> 💡 *Image : scène réaliste avec métaux, verres, lumière douce*
> *Légende : Exemple de rendu path tracing avec matériaux complexes.*

## Conçu pour la complexité

Le moteur est conçu pour rester utilisable, même sur des scènes lourdes.
Quelques-unes des fonctionnalités prévues pour ça :

* Chargement de modèles `.obj`
* Caméra fluide
* Rendu progressif pour voir l’image s'améliorer
* Interface graphique pour ajuster la scène à la volée

> 💡 *Image : scène dense type Sponza ou San Miguel, selon celle du haut*
> *Légende : Scène complexe rendue en path tracing, avec accélération BVH.*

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

> 💡 *Images : plusieurs rendus différents, ambiances variées*
> *Légende : Quelques scènes rendues avec le moteur — intérieurs, extérieurs, objets translucides, etc.*
