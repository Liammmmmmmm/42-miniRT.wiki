[English version of the page here](PNG-Parsing)

La parsing d'un fichier PNG est loin d'être une chose facile, et nottament la compression DEFLATE qui est loin d'être facile a comprendre.

On trouve déjà beaucoup de documentation sur le sujet, mais j'ai personnelement eu beaucoup de mal a comprendre son fonctionnement concret. Mon but ici sera donc de l'expliquer étape par étape, au mieux et avec mes mots. En espérant que cela puisse aider des gens dans ce périple du parsing de png !

---

## Structure de base d’un fichier PNG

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

### Types de chunks

Les types de chunks sont sensibles à la casse (majuscules/minuscules). Les lettres du type indiquent des informations sur le chunk :

* Une **majuscules** dans la première lettre indique un **chunk critique** : il est indispensable pour pouvoir afficher l’image (`IHDR`, `IDAT`, `IEND`, etc.).
* Une **minuscule** indique un chunk **optionnel** : il contient des métadonnées ou des informations supplémentaires (`tEXt`, `pHYs`, `tIME`, etc.), mais peut être ignoré sans empêcher l’affichage.

## Chunks critiques

Je ne parlerai ici **d’aucun chunk optionnel**, car je n’en ai personnellement pas eu besoin pour mon parser.

Je ne détaillerai pas non plus l’un des quatre chunks critiques : **PLTE**. Le format PNG supporte l’utilisation de palettes de couleurs, mais c’est devenu assez rare, donc j’ai choisi de les ignorer.

> ⚠️ Mon parser est donc **incompatible** avec les PNG qui utilisent une palette.

---

### IHDR

C’est le **premier chunk** d’un fichier PNG, et il contient les **informations globales** de l’image :

* **Largeur** de l’image (4 octets, big-endian)
* **Hauteur** de l’image (4 octets)
* **Profondeur de bits** (1 octet) — par exemple 8 pour 8 bits par composante
* **Type de couleur** (1 octet) — ex. 2 = RGB, 6 = RGBA, etc.
* **Méthode de compression** (1 octet) — toujours 0 (DEFLATE)
* **Méthode de filtrage** (1 octet)
* **Méthode d’entrelacement** (1 octet) — 0 = pas d’entrelacement, 1 = interlace Adam7

> Personnellement, je n’ai pas géré les deux derniers champs, car je n’en ai pas eu besoin : tous mes tests ont été faits sur des PNG non entrelacés et sans traitement spécial de filtrage.

---

### IEND

Ce chunk **ne contient aucune donnée**. Il sert juste à marquer la **fin du fichier PNG**.
Il doit toujours être **le dernier chunk** du fichier.

---

### IDAT

Ce chunk contient **les données d’image proprement dites**, mais elles sont **compressées** (avec DEFLATE).

Il peut y avoir **plusieurs chunks IDAT** consécutifs : les données doivent être simplement concaténées dans l’ordre pour reconstituer le flux à décompresser.

Dans mon cas, j’ai fait simple : j’ai fusionné tous les IDAT rencontrés, puis j’ai tout décompressé **en une seule fois**.

C’est cette décompression qui arrive dans la partie suivante… et c’est là que les choses sérieuses commencent. Accrochez-vous.

## Décompression

Le format PNG utilise l'algorithme de compression **DEFLATE**.

Cette méthode combine deux idées majeures :

* **LZ77** : un algorithme de compression par dictionnaire. Il détecte des séquences répétées et les remplace par des références (distance + longueur) à des occurrences précédentes dans le flux.
* **Huffman** : un codage entropique qui attribue des codes binaires plus courts aux symboles les plus fréquents.

Le résultat est un **bitstream compressé**, c’est-à-dire une suite de **bits** (et non d’octets alignés). C’est crucial à comprendre : **on lit bit par bit**, car le codage de Huffman est **à taille variable**, donc on ne peut pas lire proprement en blocs de 8 bits.

Ce flux de bits est divisé en **blocs DEFLATE** consécutifs. Chaque bloc peut :

* être **non compressé** (cas rare, bloc "stored")
* utiliser **une table de Huffman fixe**
* utiliser **une table de Huffman dynamique**, transmise dans le bloc lui-même

Dans le cas des PNG, on rencontre **presque toujours** des blocs avec **table de Huffman dynamique** (c’est donc le seul que j'ai géré de mon coté).


Avant d’attaquer la lecture réelle, un petit rappel utile :
Le principe du codage de Huffman, c’est de représenter les symboles (par exemple un octet ou un couple "longueur/distance") par des **codes binaires de taille variable**.
Un symbole fréquent aura un code court (genre 2 ou 3 bits), un symbole rare aura un code long (parfois jusqu’à 15 bits).

L’important, c’est que **les codes sont préfix-free** : aucun code n’est le préfixe d’un autre. Cela garantit qu’en lisant les bits un par un, on sait toujours quand un code est complet.

> On verra un exemple concret quand on construira une table Huffman à partir du flux compressé.

---

### Lecture des tables Huffman dynamiques

Quand un bloc utilise une **table de Huffman dynamique**, la première étape est de lire les informations qui vont permettre de reconstruire cette table. Cela peut sembler ironique : **pour décompresser les données, il faut d'abord décompresser… la table de décompression.** Il va en effet falloir créer une table de huffman temporaire pour décoder la table de huffman.

On commence donc par lire **3 entiers** directement dans le bitstream :

* `HLIT` (5 bits) → Nombre de **longueur de codes pour les symboles Littéral/Longueur**, **moins 257**
* `HDIST` (5 bits) → Nombre de **longueur de codes pour les distances**, **moins 1**
* `HCLEN` (4 bits) → Nombre de **longueur de codes pour coder HLIT+HDIST**, **moins 4**

Pour résumer :

* On lit **HLIT + 257** longueurs de codes pour les **symboles** (0–285)
* On lit **HDIST + 1** longueurs de codes pour les **distances**
* On lit **HCLEN + 4** longueurs de codes pour les **longueurs de code**, elles-mêmes encodées via une mini-table de Huffman temporaire

---

### À quoi servent HLIT, HDIST et HCLEN ?

Voici ce que représentent concrètement ces valeurs :

#### HLIT (Number of Literal/Length codes)

Il indique combien de **symboles** différents sont utilisés dans ce bloc :

* Valeur lue sur 5 bits
* Vraie valeur : `HLIT + 257` (donc entre 257 et 286)
* Ces symboles incluent les 256 octets possibles (valeurs littérales), plus les longueurs (257–285), plus éventuellement un code de fin (256)

#### HDIST (Number of Distance codes)

Il indique combien de **codes de distance** sont définis :

* Valeur lue sur 5 bits
* Vraie valeur : `HDIST + 1` (donc entre 1 et 32)
* Ces codes servent à indiquer les **"combien en arrière"** dans les références LZ77

#### HCLEN (Number of Code Length codes)

Il indique combien de longueurs de code sont utilisées pour **encoder les deux tableaux précédents** (HLIT et HDIST) :

* Valeur lue sur 4 bits
* Vraie valeur : `HCLEN + 4` (entre 4 et 19)
* Ces longueurs sont lues dans un ordre précis (spécifié par la spec), puis utilisées pour créer une table Huffman temporaire

> Une fois cette mini-table construite, on l’utilise pour lire les vraies longueurs de code des symboles (literals/lengths + distances), puis à partir de ça on reconstruit les **2 vraies tables Huffman** du bloc.


### Décoder notre mini-table temporaire

La première vraie étape consiste à **décoder la mini-table Huffman** temporaire, qui va nous permettre de lire les vraies longueurs de code des symboles du bloc.

On commence donc par lire `HCLEN + 4` longueurs de code. Chacune de ces longueurs est encodée sur **3 bits**, donc elles vont de 0 à 7.

Ces valeurs ne sont **pas** directement stockées dans l’ordre des indices 0 à 18. Elles doivent être placées dans un tableau de **19 entrées** en suivant un ordre précis imposé par la spécification DEFLATE :

```
[16, 17, 18, 0, 8, 7, 9, 6, 10, 5, 11, 4, 12, 3, 13, 2, 14, 1, 15]
```

Autrement dit, la **première** longueur de code qu’on lit ira dans la case **16**, la deuxième dans la case **17**, la troisième dans la case **18**, la quatrième dans la case **0**, etc. Les **19 - (HCLEN + 4)** valeurs restantes seront remplies avec des zéros.

---

On se retrouve alors avec un tableau de 19 entiers entre 0 et 7. Chacun représente la **longueur du code Huffman** associé à son index. À partir de ce tableau, on peut générer la **table Huffman temporaire**, qui nous permettra de lire les longueurs de code des symboles du bloc (literals/lengths et distances).

#### Rappel du principe du Huffman

On a vu que Huffman consiste à attribuer des **codes binaires courts aux symboles fréquents** et des **codes plus longs aux symboles rares**, tout en garantissant que **chaque code est unique et préfix-free** (aucun code n’est préfixe d’un autre).

Prenons un exemple simplifié :

Supposons que nos symboles soient `A`, `B`, `C`, `D` et que leurs longueurs de code soient :
```
A: 2
B: 3
C: 3
D: 2
```

Ça signifie que `A` et `D` sont plus fréquents que `B` et `C`. On peut leur attribuer les codes suivants :
```
A: 00
B: 100
C: 101
D: 01
```

Ces codes sont valides : aucun n’est ambigu, aucun n’est préfixe d’un autre.

Imaginons maintenant une chaîne compressée : `01101000110001`

Décodons-la, bit par bit :

* On lit `01` → correspond à `D`
* On lit `101` → correspond à `C`
* On lit `00` → correspond à `A`
* On lit `01` → correspond à `D`
* On lit `100` → correspond à `B`
* On lit `01` → encore un `D`

Ce qui donne la chaîne décompressée : **D C A D B D**

---

#### Retour au format DEFLATE

Dans notre cas, les symboles ne sont pas `A`, `B`, `C`, `D`, mais des **entiers de 0 à 18**. Chaque code Huffman lu dans le bitstream correspondra à un **index dans notre tableau de longueurs**. Ce tableau, à son tour, nous permettra de lire les longueurs des vrais symboles (literals/lengths et distances) du bloc.


### Décoder les deux tables `hlit` et `hdist`

Maintenant qu'on a construit notre **mini-table Huffman temporaire** (à partir de `HCLEN`), on va s’en servir pour lire les **longueurs de code** des deux vraies tables Huffman :

* La table des **literals/lengths** (`HLIT` longueurs à lire)
* La table des **distances** (`HDIST` longueurs à lire)

#### Attention : cette fois, ce ne sont **pas** des longueurs codées en 3 bits comme pour `HCLEN`

Ici, on va **décoder des codes Huffman** à partir de notre **mini-table** (celle des 19 symboles indexés de 0 à 18). Chaque code décodé nous donne **un symbole**, qui a **une signification précise** :

---

#### Rappel des significations des symboles (index de 0 à 18) :

* **0 à 15** : représente directement une **longueur de code** (en bits) pour un symbole.
  Par exemple, si on lit un code Huffman qui correspond à l’index `5`, alors la prochaine valeur (littéral ou distance) aura une longueur de **5 bits**.

* **16** : répéter la **dernière longueur lue**

  * Lire **2 bits supplémentaires**
  * Ajouter 3 → répéter la dernière longueur **entre 3 et 6 fois**

* **17** : insérer des zéros

  * Lire **3 bits supplémentaires**
  * Ajouter 3 → insérer **entre 3 et 10** longueurs de **0**

* **18** : insérer encore plus de zéros

  * Lire **7 bits supplémentaires**
  * Ajouter 11 → insérer **entre 11 et 138** longueurs de **0**

---

#### Concrètement

On lit les codes un à un depuis le flux, en utilisant la **mini-table Huffman temporaire**. À chaque code lu :

* Si c’est un index de 0 à 15 → on l’enregistre comme une longueur directe
* Si c’est 16 → on répète la **dernière** longueur connue
* Si c’est 17 ou 18 → on insère des zéros

On continue **jusqu’à avoir lu `HLIT + HDIST` longueurs**.

> ⚠️ Si le tout premier symbole est un 16, c’est une erreur : il n’y a pas de "dernière longueur" à répéter.

---

### Construction des deux vraies tables Huffman

Une fois le tableau de `HLIT + HDIST` longueurs reconstruit, on le coupe en deux parties :

* Les **`HLIT` premières valeurs** servent à construire la table Huffman des **literals/lengths**
* Les **`HDIST` suivantes** servent à construire la table Huffman des **distances**

On verra en pratique à quoi servent chaque tables.
Dans les deux cas, on applique exactement le même algorithme qu’avant :

> Pour chaque symbole (index), on prend sa **longueur de code**, et on lui attribue un **code Huffman unique** selon les règles habituelles (codes plus courts aux longueurs les plus fréquentes, codage canonique).

---

À la fin de cette étape, on a :

* Une table Huffman pour décoder les **literals/lengths**
* Une autre pour décoder les **distances**

Ce sont ces deux tables qui seront ensuite utilisées pour **décoder les données compressées du bloc**, bit par bit.



### Décoder les données compressées et produire les octets décompressés

C’est maintenant qu’on utilise nos **deux grandes tables Huffman** (`hlit` pour literals/lengths et `hdist` pour distances) pour **lire et reconstituer les données originales**.
> Autrement dit, comment faire de cette chié de bits une image.

---

#### Lecture principale : symboles de la table `hlit`

On lit les bits du flux compressé et on les décode **à l’aide de la table Huffman `hlit`**.

Trois cas possibles selon le symbole obtenu :

---

* **0 à 255** : Octet littéral

  * On l’écrit tel quel dans le **buffer de sortie**.

* **256** : Marqueur spécial : **fin du bloc compressé**

  * On arrête le traitement.

* **257 à 285** : Ce n’est pas un octet littéral, mais un **code de longueur**

  * Il faut alors effectuer une **copie** (ou "back-reference") dans les données déjà décompressées.


#### Déterminer la **longueur à copier**

Chaque valeur de `257` à `285` correspond à une **longueur de répétition**, avec éventuellement des **bits supplémentaires à lire**.

Voici les deux tables standard définies dans le RFC :

```c
int length_base[29] = {
   3,  4,  5,  6,  7,  8,  9, 10,
  11, 13, 15, 17, 19, 23, 27, 31,
  35, 43, 51, 59, 67, 83, 99,115,
  131, 163, 195, 227, 258
};

int length_extra_bits[29] = {
  0, 0, 0, 0, 0, 0, 0, 0,
  1, 1, 1, 1, 2, 2, 2, 2,
  3, 3, 3, 3, 4, 4, 4, 4,
  5, 5, 5, 5, 0
};
```

> Pour un symbole `X` entre 257 et 285 :

* L’**index dans les tableaux** est `X - 257`
* La **longueur de base** est `length_base[X - 257]`
* Le **nombre de bits supplémentaires** à lire est `length_extra_bits[X - 257]`
* Si des bits supplémentaires sont requis, on les lit et on les ajoute à la base.

Résultat : on obtient une **longueur totale** à copier.

---

#### Déterminer la **distance de copie**

Juste après la lecture de la longueur, on doit lire **un code dans la table `hdist`**, qui donne une **distance à rebours** (combien d’octets en arrière on va copier).

On utilise ici aussi deux tableaux standards :

```c
int dist_base[30] = {
    1,    2,    3,    4,    5,    7,     9,   13,
   17,   25,   33,   49,   65,   97,   129,  193,
  257,  385,  513,  769, 1025, 1537,  2049, 3073,
 4097, 6145, 8193, 12289, 16385, 24577
};

int dist_extra_bits[30] = {
  0, 0, 0, 0, 1, 1, 2, 2,
  3, 3, 4, 4, 5, 5, 6, 6,
  7, 7, 8, 8, 9, 9,10,10,
 11,11,12,12,13,13
};
```

> On lit un **code de distance** via la table `hdist`.

* On trouve son index `D`
* La **distance de base** est `dist_base[D]`
* Le **nombre de bits supplémentaires** est `dist_extra_bits[D]`
* On lit les bits supplémentaires (si besoin) et on les ajoute à la base

Résultat : on obtient une **distance de retour** (back-reference)

---

#### Effectuer la **copie dans le buffer de sortie**

On a maintenant :

* Une **longueur L**
* Une **distance D**

Cela signifie :
**"Copier L octets à partir de D octets en arrière dans le buffer de sortie, à la position actuelle."**

⚠️ La copie peut **déborder sur elle-même** (ex. : copier "ABABAB..." à partir de "AB") — c’est voulu et géré naturellement par une copie octet par octet.

---

#### On recommence jusqu’à lire un `256`, qui marque la fin du bloc.

Et voilà, à la fin de cette boucle, on a dans notre buffer une **suite d’octets décompressés**, propre, claire et fidèle à l’original.


## Filtrage

Une fois qu'on a notre suite d'octets décodés, on a presque fini mais il reste une étape indispensable. Chaque ligne de pixel se voit "filtrée" avec un algorithme parmis une liste définie : sub, up, average et peath.

Chaque **ligne** (ou *scanline*) fait :
```
1 octet (type de filtre) + (largeur de l'image × bytes per pixel)
```

Donc, pour chaque ligne :

* Le **premier octet** indique **le filtre appliqué** (valeur entre 0 et 4)
* Les octets suivants sont les **valeurs filtrées** des pixels, **sur la ligne complète**

Avant de commencer à défiltrer, il y a une question à laquelle il faut répondre. A quoi ça sert ??? La réponse est en fait assez simple, les filtres permettent d'augmenter la répétition de codes dans l'image, et donc au moment de la compression permettre de plus compresser les donnés.

---

### Objectif : appliquer l’inverse du filtre

On traite donc chaque ligne **séparément**, en utilisant :

* La ligne précédente (si elle existe)
* Le nombre de **bytes per pixel** (`bpp`) – dépend du format de pixel (par exemple, RGB = 3, RGBA = 4)

### Filtre 0 — **None** : Pas de filtre

```c
pixel = byte
```

Rien à faire. Les octets sont directement les valeurs réelles des pixels.

---

### Filtre 1 — **Sub** : Différence avec le pixel précédent (sur la même ligne)

```c
pixel[i] = filtered[i] + pixel[i - bpp]
```

Si on est au début de la ligne (`i < bpp`), on utilise 0 comme valeur précédente.

Exemple :

```text
filtered =  [12, 1, 2, 3, 2, 1]
bpp = 3
real     = [12, 1, 2]  +  [12+3, 1+2, 2+1]  =>  [12, 1, 2, 15, 3, 3]
```

---

### Filtre 2 — **Up** : Différence avec le pixel au même endroit sur la ligne précédente

```c
pixel[i] = filtered[i] + prev_line[i]
```

Si c’est la première ligne, `prev_line` est considérée comme remplie de 0.

---

### Filtre 3 — **Average** : Moyenne entre le pixel à gauche et celui au-dessus

```c
left  = pixel[i - bpp]     (ou 0 si i < bpp)
above = prev_line[i]       (ou 0 si première ligne)

pixel[i] = filtered[i] + floor((left + above) / 2)
```

⚠️ La moyenne est **tronquée** vers le bas (`floor`), pas arrondie.

---

### Filtre 4 — **Paeth** : Prédiction avec le filtre de Paeth

Le plus complexe.

```c
left  = pixel[i - bpp]     (ou 0 si i < bpp)
above = prev_line[i]       (ou 0 si première ligne)
upper_left = prev_line[i - bpp] (ou 0 si i < bpp ou première ligne)

predictor = paeth(left, above, upper_left)
pixel[i] = filtered[i] + predictor
```

La fonction **Paeth** :

```c
int paeth(int a, int b, int c) {
    int p = a + b - c;
    int pa = abs(p - a);
    int pb = abs(p - b);
    int pc = abs(p - c);

    if (pa <= pb && pa <= pc) return a;
    else if (pb <= pc) return b;
    else return c;
}
```

Ce filtre tente de prédire le pixel actuel à partir des **trois voisins** :

* Gauche (`a`)
* Haut (`b`)
* Diagonale haut-gauche (`c`)

Il choisit celui dont la **différence avec la prédiction théorique** est la plus faible.

---

### Résumé rapide

| Filtre  | Id | Description                          | Formule principale                            |
| ------- | -- | ------------------------------------ | --------------------------------------------- |
| None    | 0  | Pas de filtre                        | `Px = Fx`                                     |
| Sub     | 1  | Différence avec gauche               | `Px = Fx + Px_left`                           |
| Up      | 2  | Différence avec haut                 | `Px = Fx + Px_above`                          |
| Average | 3  | Moyenne de gauche et haut            | `Px = Fx + floor((Px_left + Px_above) / 2)`   |
| Paeth   | 4  | Prédiction Paeth (left, above, diag) | `Px = Fx + Paeth(Px_left, Px_above, Px_diag)` |

## Conclusion

En voila, nous y sommes. On a décompressé une image png.
Bien que je n'ai pas pris en compte certaines parties (les palettes de couleurs par exemple), cela permet tout de meme de parser la majorité des PNG.
J'ai eu du mal à comprendre personnelement comment tout cela fonctionnait au départ, et j'espère que tout cela pourra aider d'autres personnes à comprendre.
