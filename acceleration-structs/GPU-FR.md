[English version of the page here](GPU)

# Path Tracing sur GPU avec Compute Shaders (GLSL)

## Objectif de base : Conquête du GPU

Au départ, notre ambition était simple, presque naïve : transposer notre path tracer CPU monothreadé, écrit en C, vers un monde plus vaste et plus rapide — celui du GPU. Armés de nos connaissances (absentes) en GLSL et de notre code bien rodé, nous nous attendions à un simple périple de traduction, une marche tranquille du C vers le shader.

Mais **QUE NÉNI**, ce que nous avons vécu était tout sauf paisible.

Nous avons déclenché une guerre.

---

Dès nos premiers pas, le GPU nous a fait comprendre que rien ne serait donné gratuitement. À la moindre faute d'inattention, un simple bug logique se traduisait par une **invasion de pixels corrompus**, un **bruit visuel aléatoire** dévorant tout l’écran comme un démon affamé. Oubliez les `printf`, oubliez le `debugger` : ici, pour comprendre ce qui se passe, il faut **afficher des floats en les encodant en couleur**. Oui, littéralement du `vec3(color.x / max_value)` à l’œil nu, ou a grand coup de `vec3(telle.valeur.precise == 42.42)`.

Chaque erreur était une énigme. Chaque bug, un boss à vaincre.

Et puis il y eut **le marécage du temps de compilation**. Le shader final, concaténé manuellement depuis nos dizaines de fichiers GLSL (car pas de `#include`, ni de modularité décente, encore une fois, nous y connaissons rien), devenait un mastodonte indigeste. **Plus de 11 minutes** pour compiler. Onze minutes par itération. Une éternité. Chaque test, chaque petit ajustement devenait un sacrifice.
Le temps devenait notre ennemi.

Mais le pire, notre vrai némésis, fut la **limite arbitraire et mesquine des 16 SSBOs**. À chaque ajout de données — textures, matériaux, géométrie, lumière — l’étau se resserrait. Le GPU, impitoyable, nous renvoyait en erreur dès qu’on osait en déclarer un de trop. Il fallut fusionner, compresser, inventer des structures fourre-tout, trahir toute propreté pour **s’entasser dans un espace ridiculement limité**.

Et n'oublions pas **la malédiction des boucles trop longues** : 16 secondes d’exécution sur un seul thread, et le GPU **abandonne**. Pas de "désolé", pas de "retry", juste un **crash silencieux**. Une scène trop complexe ? Une caustique trop profonde ? BAM. Terminé. La boucle infinie a été jugée et exécutée.

---

Bref, ce devait être une simple traduction.
Ce fut une **odyssée**.
Mais nous sommes revenus. Avec des shaders qui tournent, et un path tracer qui crache du pixel à la vitesse de la lumière (littéralement — enfin presque).

Et là, sur la carte 42, une sphère rouge trône encore fièrement, témoin d’une bataille aussi longue que sanglante.
Pour les curieux, ces cicatrices du passé sont conservées dans [le commit `0c271dc`](https://github.com/Liammmmmmmm/42-miniRT/commit/0c271dc).
Qu'on n'oublie jamais.


## 2. Pipeline de compilation

Bon, maintenant un peu de sérieux. Commençons par le **pipeline de compilation** de nos shaders GLSL.

Nous avons choisi (ou plutôt, découvert après coup) une approche *très manuelle* :
nos fichiers GLSL sont **écrits sans préprocesseur**. Non pas par choix philosophique, mais simplement parce que nous ne savions pas que le préprocesseur GLSL existait réellement (`#include`, `#define`, etc.). Résultat : **pas de modularité native**, aucune possibilité d’inclure proprement des morceaux de code — chaque fichier est donc inclus manuellement, **dans le bon ordre**, par concaténation.

La compilation se fait **au runtime**, via OpenGL. 
Les fichiers GLSL sont chargés, concaténés dans un tableau de `char *`, puis envoyés directement à `glShaderSource`.

### Problèmes rencontrés

Le **problème majeur** vient du fait que notre shader final — une fois toutes les sources concaténées — devient rapidement **énorme**. Au fur et à mesure que notre moteur se complexifiait (BVH, texturing, importance sampling, etc.), le temps de compilation a explosé, atteignant jusqu’à **11 minutes** sur certaines machines déjà puissantes.

Pour réduire ce temps (au prix de notre sanité mentale pendant le debug), nous avons été contraints de **manuellement “inliner”** une grosse partie de nos fonctions.
Cela a permis de réduire le temps de compilation à environ **3 minutes**, mais au prix d’une lisibilité complètement sacrifiée : un shader final de plus de **2500 lignes**, dont 500 dans une seule fonction, avec des répétitions partout, aucun découpage logique, et un mal de tête à chaque modification.
Nous avons bien sur conservé nos sources non "inliné" manuellement.

**Aucune modularité, un cache automatique d'openGL, mais aucune forme de réutilisation.**
Chaque modification, aussi mineure soit-elle, implique de recompiler **tout**.

C’est un pipeline brut, archaïque, mais fonctionnel — et c’est ce qui nous a permis d’aller jusqu’au bout malgré les limitations structurelles du langage et de l’API.


## 3. Transfert de données CPU → GPU

Nous ne pensions pas que **transférer de la mémoire de la RAM vers la VRAM** serait si compliqué. Naïvement, on s’imaginait que charger des textures et des données de scène serait une affaire de quelques buffers et appels d’API bien placés.

Évidemment, non.

Dans notre cas, **toutes** les données — scène, géométrie, matériaux, caméras, textures, BVH, etc. — sont envoyées au GPU via des **SSBOs** (Shader Storage Buffer Objects). C’est le seul mécanisme suffisamment souple qu’on ait pu exploiter pour contenir des structures complexes et volumineuses.

Mais là aussi, tout n’est pas si simple.

L’un des premiers pièges a été **l’alignement mémoire**. En GLSL, une structure contenant un `vec3` ne prend pas 12 octets, mais est **alignée sur 16 octets**. Si on ne respecte pas cette contrainte côté CPU, les données arrivent décalées, corrompues, ou pire : faussement correctes.

Il a donc fallu :
* Ajouter manuellement du **padding** dans nos structures C pour que tout reste aligné avec les attentes du GPU,
* Ou parfois **profiter des trous laissés** par les alignements pour y glisser des petites variables (booléens, floats isolés...) — à condition de bien comprendre la règle de packing.

C’est un détail invisible à l’exécution, mais un cauchemar de **debug silencieux** quand ça ne colle pas.

Après les problemes d'alignements, on a été confrontés à un mur pour les textures.

### Pas de bindless textures

Impossible d’utiliser des `sampler2D[]` ou toute forme d’accès dynamique à des textures multiples. Pourquoi ? Parce que **bindless textures ne sont pas compatibles avec les compute shaders** dans le contexte OpenGL qu’on utilise.
Résultat : impossible de passer un tableau de textures, même basique.

### Pas de texture atlas

La solution classique aurait été de **packer** toutes les textures dans une **grande image unique** (texture atlas). Mais c’est impraticable dans notre cas : l’utilisateur peut charger **n'importe quelle scène**, avec **plusieurs textures 4K**, sans préavis ni taille fixe. On ne peut ni garantir que tout rentre dans une seule image, ni préallouer un atlas assez grand sans gaspiller la VRAM ou exploser les limites matérielles.

### Pas d’image 3D

On a envisagé l’usage d’une **image 3D**, une pile de textures. Mais là encore, bloqué : les textures fournies par l’utilisateur peuvent être **50 images de tailles différentes**. Pas de taille fixe = pas d'image 3D utilisable.

### La solution bancale : textures dans SSBOs

La seule issue possible a été d’**encoder manuellement les textures dans des SSBOs**. Chaque texture est transformée en tableau de `vec4`, avec des métadonnées associées (largeur, hauteur, offset global, etc.). On perd toutes les optimisations du hardware texture sampling, et on doit faire le **sampling à la main** dans le shader.

C’est lourd, verbeux, et franchement inefficace — mais c’est **le seul moyen générique** qu’on ait trouvé pour supporter un nombre et une taille variable de textures, sans restrictions à l’entrée.


## 4. Limitations techniques rencontrées

### a. Limite du nombre de SSBOs

GLSL impose une limite assez basse sur le nombre de SSBOs accessibles en même temps : **16** sur beaucoup de drivers.
Et comme nous avons choisi de tout transmettre par SSBO (objets, matériaux, textures, lumières, etc.), cette contrainte est rapidement devenue un problème critique.

Pour contourner ça, nous avons dû :

* **Compacter** nos données au maximum,
* **Fusionner** des buffers logiquement séparés,
* **Réutiliser des structures**, quitte à perdre en clarté.

Par exemple, nous utilisons une **seule liste pour les sphères, cônes et cylindres**, avec une structure unifiée qui contient les champs communs aux trois, et des indicateurs pour différencier les cas spécifiques. C’est sale, mais c’est passé.

### b. Temps de compilation (déjà abordé)

Déjà expliqué dans la section compilation, mais pour rappel :
Le shader devenant trop gros, **GLSL met plusieurs minutes à compiler**, surtout en l’absence de modularité.

Nous avons contourné cela en **écrasant toute la logique dans une seule fonction géante (\~500 lignes)**, avec suppression de la plupart des fonctions intermédiaires.
Ça accélère un peu la compilation, mais ça détruit complètement la lisibilité.

### c. Boucles longues = plantage

Sur certains GPU ou drivers, une **boucle qui tourne plus de 16 secondes** sur un thread entraîne l’**arrêt pur et simple du shader**.
Pas d’erreur récupérable, pas de warning : juste un shader interrompu brutalement, sans explication.

Ça a directement affecté certaines de nos fonctionnalités avancées :

* Notamment le **rendering de caustiques**, qui peut boucler plus de 16s pour un seul thread.

Pour contourner cette limite :

* Nous avons dû **changer d’algorithme**, abandonnant certaines structures comme le **KD-tree** (trop profond et coûteux en parcours),
* Et en les remplaçant par des méthodes plus simples mais plus stables comme une **grille régulière** (spatial grid), qui évite les parcours longs.

---

En résumé : entre les **limitations arbitraires** du langage, les **timeouts silencieux**, et les **restrictions de ressources**, coder un ray tracer sur GPU avec des compute shaders OpenGL, c’est marcher dans un champ de mines en tongs.


## 5. Performances

Le **gain de performance est réel**, mais **dépend fortement des scènes** et de leur complexité (nombre d'objets, matériaux, tailles des textures, etc.).

Sur des scènes moyennes à complexes, on observe un **facteur ×10** en vitesse de rendu par rapport à notre version CPU monothreadée.
Ce boost nous a permis de passer d’un rendu image-par-image à un **système interactif fluide**, avec **déplacements temps réel** dans la scène et rafraîchissement progressif.

Évidemment, plus la scène charge le GPU (textures volumineuses, nombreux rebonds, sampling dense), plus le gain se tasse. Mais même dans les cas extrêmes, la version GPU reste **nettement plus exploitable** que le CPU.


## 6. Bilan

**Migrer un ray tracer CPU vers un compute shader GPU est faisable**, mais **difficilement scalable** sans accès à des fonctionnalités modernes comme :

* **Bindless textures**,
* Une **gestion dynamique des buffers**,
* Ou des pipelines plus flexibles comme **Vulkan** ou **CUDA**.

L’approche **"shader-only"** en GLSL, avec compute shaders et OpenGL, **atteint vite ses limites** :

* en taille de code,
* en modularité,
* en nombre de ressources,
* et en ergonomie de développement (debug quasi inexistant, compilation lente, limitations silencieuses...).

Notre ignorance globale sur les shaders n'a surement pas aidé non plus dans notre parcours sur ce sujet, on fera mieux la prochaine fois :)
