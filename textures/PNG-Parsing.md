La parsing d'un fichier PNG est loin d'être une chose facile, et nottament la compression DEFLATE qui est loin d'être facile a comprendre.

On trouve déjà beaucoup de documentation sur le sujet, mais j'ai personnelement eu beaucoup de mal a comprendre son fonctionnement concret. Mon but ici sera donc de l'expliquer étape par étape, au mieux et avec mes mots. En espérant que cela puisse aider des gens dans ce périple du parsing de png !

---

### Structure de base d’un fichier PNG

Un fichier PNG commence toujours par une signature de **8 octets** :

```
89 50 4E 47 0D 0A 1A 0A
```

Cette séquence permet d’identifier le fichier comme étant un PNG, tout en détectant certains types d’erreurs (par exemple des problèmes d'encodage de texte ou de transmission réseau).

Ensuite, le fichier est constitué de **chunks** (ou blocs), chacun ayant une structure stricte :

* **Longueur** (4 octets, big-endian) : taille des données du chunk
* **Type** (4 octets ASCII) : identifie la nature du chunk (ex. `IHDR`, `IDAT`, `IEND`, etc.)
* **Données** (n octets) : contenu du chunk proprement dit
* **CRC** (4 octets) : somme de contrôle sur le type et les données, utilisée pour vérifier l’intégrité (je ne l'ai pas utilisé personnelement, mais pour être sur des donnés reçu il vaut mieux le vérifier)

Le format PNG est basé sur ces chunks pour permettre un traitement progressif : comme il a été conçu pour le web, il permettait aux navigateurs de commencer à charger une image avant d’avoir tout reçu.

#### Types de chunks

Les types de chunks sont sensibles à la casse (majuscules/minuscules). Les lettres du type indiquent des informations sur le chunk :

* Une **majuscules** dans la première lettre indique un **chunk critique** : il est indispensable pour pouvoir afficher l’image (`IHDR`, `IDAT`, `IEND`, etc.).
* Une **minuscule** indique un chunk **optionnel** : il contient des métadonnées ou des informations supplémentaires (`tEXt`, `pHYs`, `tIME`, etc.), mais peut être ignoré sans empêcher l’affichage.

### Chunks critiques

Je ne parlerai ici **d’aucun chunk optionnel**, car je n’en ai personnellement pas eu besoin pour mon parser.

Je ne détaillerai pas non plus l’un des quatre chunks critiques : **PLTE**. Le format PNG supporte l’utilisation de palettes de couleurs, mais c’est devenu assez rare, donc j’ai choisi de les ignorer.

> ⚠️ Mon parser est donc **incompatible** avec les PNG qui utilisent une palette.

---

#### IHDR

C’est le **premier chunk** d’un fichier PNG, et il contient les **informations globales** de l’image :

* **Largeur** de l’image (4 octets, big-endian)
* **Hauteur** de l’image (4 octets)
* **Profondeur de bits** (1 octet) — par exemple 8 pour 8 bits par composante
* **Type de couleur** (1 octet) — ex. 2 = RGB, 6 = RGBA, etc.
* **Méthode de compression** (1 octet) — toujours 0 (DEFLATE)
* **Méthode de filtrage** (1 octet) — toujours 0 également, mais elle implique les fameux filtres ligne par ligne
* **Méthode d’entrelacement** (1 octet) — 0 = pas d’entrelacement, 1 = interlace Adam7

> Personnellement, je n’ai pas géré les deux derniers champs, car je n’en ai pas eu besoin : tous mes tests ont été faits sur des PNG non entrelacés et sans traitement spécial de filtrage.

---

#### IEND

Ce chunk **ne contient aucune donnée**. Il sert juste à marquer la **fin du fichier PNG**.
Il doit toujours être **le dernier chunk** du fichier.

---

#### IDAT

Ce chunk contient **les données d’image proprement dites**, mais elles sont **compressées** (avec DEFLATE).

Il peut y avoir **plusieurs chunks IDAT** consécutifs : les données doivent être simplement concaténées dans l’ordre pour reconstituer le flux à décompresser.

Dans mon cas, j’ai fait simple : j’ai fusionné tous les IDAT rencontrés, puis j’ai tout décompressé **en une seule fois**.

C’est cette décompression qui arrive dans la partie suivante… et c’est là que les choses sérieuses commencent. Accrochez-vous.


