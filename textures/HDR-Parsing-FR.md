[English version of the page here](HDR-Parsing)

## Parser un fichier HDR

Avant de plonger dans la logique, répondons à une question importante : pourquoi parser un fichier HDR ? Quel intérêt par rapport à un PNG classique, par exemple ?

La réponse est simple : le format HDR est parfaitement adapté pour stocker des skybox. Contrairement à un PNG où chaque couleur est codée sur trois octets (un pour chaque canal R, G, B, donc 0 à 255), un pixel HDR utilise 4 octets : R, G, B et E. Ce dernier octet, `E`, est un exposant utilisé pour retrouver la valeur réelle du pixel avec la formule :

```
(r, g, b) * 2^(e - 128)
```

Résultat : la plage de valeurs possibles pour un pixel ne s’arrête pas à 255 mais peut monter jusqu’à environ 8e40. Et ça, c’est un game changer pour une skybox. Tu peux avoir un ciel bleu relativement sombre, tout en gardant un soleil *extrêmement* lumineux – bien au-delà de ce qu’un PNG pourrait représenter.

Et dans un ray tracer, c’est crucial : une source de lumière très intense comme le soleil doit pouvoir se démarquer clairement du reste du ciel, sans devoir tricher.


## Parsing du header

Un fichier HDR commence toujours par une signature de 10 octets : la chaîne `#?RADIANCE` (parfois `#?RGBE`, sans que ce soit très clair pourquoi il y a deux variantes – probablement des différences historiques ou d’implémentation, mais dans tous les cas, les deux sont valides).

Si le fichier ne commence pas par une de ces signatures, ce n’est pas un HDR.

Juste après vient un header au format texte. Rien de binaire ici, c’est juste une suite de lignes ASCII.

Quelques règles simples :

* Les lignes qui commencent par `#` sont des commentaires. On les ignore.
* Les lignes vides ne servent à rien... sauf la première ligne vide *après* les métadonnées, qui marque la fin du header.
* Le reste du header contient des infos plus ou moins utiles. Voici celles que j’ai effectivement utilisées :

---

* **FORMAT** : indique le format d’encodage des pixels. Il en existe plusieurs, mais dans la pratique, on tombe presque toujours sur `"32-bit_rle_rgbe"`. C’est le seul format que je gère, donc si ce n’est pas celui-là, je ne traite pas l’image. Pas de fallback.

* **EXPOSURE** : valeur d’exposition à appliquer globalement à l’image. Elle agit comme un multiplicateur sur chaque pixel :

  ```
  final_pixel = pixel * 2^exposure
  ```

* **GAMMA** : correction gamma à appliquer à l’image.

---

Une ligne vide marque donc la fin du header. Juste après, on trouve une ligne contenant les dimensions de l’image, sous la forme :

```
-Y <height> +X <width>
```

ou une variante équivalente, avec les signes `+` ou `-` indiquant l’orientation des axes (haut vers le bas, gauche vers la droite, etc.) de l'image.

Et après ça… on attaque le vrai contenu de l’image.

## Parsing des donnés

Une fois qu’on a passé le header et récupéré la taille de l’image, on tombe sur les pixels. Et là, c’est un peu spécial : ils sont compressés *ligne par ligne* avec un RLE (Run-Length Encoding) custom au format RGBE.

Mais avant de lire n’importe quoi, il faut d’abord vérifier si la ligne est effectivement encodée avec ce RLE. On check les **4 premiers octets** de la ligne :

* `0x02 0x02` : marqueur de début de ligne compressée.
* Ensuite, deux octets : largeur basse puis largeur haute. En pratique, `line_width = (byte3 << 8) | byte4`.

Si ces conditions ne sont pas réunies (ou si la largeur ne correspond pas à ce qu’on a lu dans le header), alors ce n’est **pas** une ligne RLE valide, et il faut gérer manuellement ou rejeter le fichier (j'ai rejeté les fichiers avec ce genre de problèmes et je n'ai pas eu un seul hdr que je ne pouvais pas parser).

### Format d’une ligne RLE valide

Une ligne compressée est composée de **4 canaux** indépendants (R, G, B, E), encodés successivement. Chaque canal est une séquence de bytes RLE qui doit produire `width` valeurs.

Le format du RLE est simple, on va lire octet par octet et on commencera à chaque fois par un octet de controle :

* Si l’octet de contrôle (`c`) est **supérieur à 128**, alors il représente une *répétition* :

  * `count = c - 128`
  * On lit **1 octet** de plus, et on le répète `count` fois.
* Si `c ≤ 128`, on lit **`c` octets bruts**, sans compression.

Ce schéma se répète pour chaque canal, toujours dans l’ordre : R, G, B, puis E.

Avec ce format, si on a par exemple les octets suivants :
```
133 100 5 120 110 115 45 25
```
On lit 133 qui est suppérieur a 128, donc on répète (133 - 128) fois l'octet suivant. On a ensuite 5, 5 est inferieur à 128, on lit donc les 5 prochains octet bruts.
On se retrouve donc avec les octets décompressés
```
100 100 100 100 100 120 110 115 45 25
```

On stocke les donnés de chaque lignes une par une, et c'est tout, on en à déjà finis pour les hdr.

## Conclusion

Les fichiers .hdr ne sont pas très compliqué à parser car ils ont une compression assez basique, et ils sont très utiles pour faire des skybox.