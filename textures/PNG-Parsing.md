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
* **Méthode de filtrage** (1 octet)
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

### Décompression

La compression que j'ai gérée et la compression DEFLATE qui est normalement toujours utilisée pour les PNG.
Cette compression mélange le codage LZ77 (détecte et supprime les séquences d'octets répétitives, en les remplaçant par des références aux occurrences précédentes) avec un codage de Huffman (applique une méthode de compression entropique en attribuant des mots de code plus courts aux caractères les plus fréquents).

On se retrouve donc avec un imense bitstream compressé. Ce bitstream va contenir plusieurs blocks consécutifs, chacuns compressés avec une table unique.
Il est important aussi de comprendre que je parle ici de bitstream car dans une compression deflate, on ne lit pas octet par octet mais bit par bit. La compression avec huffman se détache d'une taille de symbole fixe.

Avant de commencer à décoder, il est bon de comprendre le principe de l'algorithme d'huffman. L'idée est d'avoir des symboles a tailles variables selon leur fréquence. Par exemple on encodera sur 2 bits les 2 characteres les plus fréquents, et au contraire sur par exemple 15 bits un charactere moins fréquent. Chacun de ces symboles doivent être unique d'une manière a ce que en lisant bit par bit, on ne puisse pas confondre 2 symboles. Un exemple concret sera donné lorsqu'on verra une table en pratique.








Ta section est globalement bien orientée, tu poses les bonnes bases. Mais ton explication a plusieurs imprécisions, parfois un flou technique, et des fautes qui nuisent à la clarté. Voici une **version corrigée, restructurée et renforcée**, sans casser ton ton ni ton style :

---

### Décompression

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

#### Lecture des tables Huffman dynamiques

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

#### À quoi servent HLIT, HDIST et HCLEN ?

Voici ce que représentent concrètement ces valeurs :

##### HLIT (Number of Literal/Length codes)

Il indique combien de **symboles** différents sont utilisés dans ce bloc :

* Valeur lue sur 5 bits
* Vraie valeur : `HLIT + 257` (donc entre 257 et 286)
* Ces symboles incluent les 256 octets possibles (valeurs littérales), plus les longueurs (257–285), plus éventuellement un code de fin (256)

##### HDIST (Number of Distance codes)

Il indique combien de **codes de distance** sont définis :

* Valeur lue sur 5 bits
* Vraie valeur : `HDIST + 1` (donc entre 1 et 32)
* Ces codes servent à indiquer les **"combien en arrière"** dans les références LZ77

##### HCLEN (Number of Code Length codes)

Il indique combien de longueurs de code sont utilisées pour **encoder les deux tableaux précédents** (HLIT et HDIST) :

* Valeur lue sur 4 bits
* Vraie valeur : `HCLEN + 4` (entre 4 et 19)
* Ces longueurs sont lues dans un ordre précis (spécifié par la spec), puis utilisées pour créer une table Huffman temporaire

> Une fois cette mini-table construite, on l’utilise pour lire les vraies longueurs de code des symboles (literals/lengths + distances), puis à partir de ça on reconstruit les **2 vraies tables Huffman** du bloc.


#### Décoder notre mini-table temporaire

La première vraie étape consiste à **décoder la mini-table Huffman** temporaire, qui va nous permettre de lire les vraies longueurs de code des symboles du bloc.

On commence donc par lire `HCLEN + 4` longueurs de code. Chacune de ces longueurs est encodée sur **3 bits**, donc elles vont de 0 à 7.

Ces valeurs ne sont **pas** directement stockées dans l’ordre des indices 0 à 18. Elles doivent être placées dans un tableau de **19 entrées** en suivant un ordre précis imposé par la spécification DEFLATE :

```
[16, 17, 18, 0, 8, 7, 9, 6, 10, 5, 11, 4, 12, 3, 13, 2, 14, 1, 15]
```

Autrement dit, la **première** longueur de code qu’on lit ira dans la case **16**, la deuxième dans la case **17**, la troisième dans la case **18**, la quatrième dans la case **0**, etc. Les **19 - (HCLEN + 4)** valeurs restantes seront remplies avec des zéros.

---

On se retrouve alors avec un tableau de 19 entiers entre 0 et 7. Chacun représente la **longueur du code Huffman** associé à son index. À partir de ce tableau, on peut générer la **table Huffman temporaire**, qui nous permettra de lire les longueurs de code des symboles du bloc (literals/lengths et distances).

##### Rappel du principe du Huffman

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

##### Retour au format DEFLATE

Dans notre cas, les symboles ne sont pas `A`, `B`, `C`, `D`, mais des **entiers de 0 à 18**. Chaque code Huffman lu dans le bitstream correspondra à un **index dans notre tableau de longueurs**. Ce tableau, à son tour, nous permettra de lire les longueurs des vrais symboles (literals/lengths et distances) du bloc.




A continuer :)


Donc maintenant on peut passer a notre seconde etape : **décoder les deux tables `hlit` et `hdist`**

On va donc faire la meme chose de nouveau mais legerement differament. La premiere fois on a completé un tableau de 19 longeurs en lisant simplement hclen * 3 bits. Cette fois ci on ne lis pas betement 3 bits par 3 bits pour recuperer les logueurs des tableaux hlit et hdist, on va lire avec les huffman codes de la micro table hclen.

Donc on va faire la meme chose que dans l'exemble ABCD mais avec notre table

On lis donc a chaque fois un code de huffman. Si celui ci nous donne un index <= 15, c'est que la taille est litteralement ce nombre (par exemple le premier code de huffman lu est correspond a l'index 5 du tableau, alors la la longueur du code huffman du symbole `00000000` sera de taille 5 bits (si t'as oublié de quoi on parle quand je parle de symbole tu peux retourner au tout debut de l'explication).
Pour gagner toujours un peu plus de place on asigne les autres codes a d'autres actions.
Si on a le code correpondant a 16, alors on lis les deux prochains bits (ce qui donne un nb entre 0 et 3), on additionne 3 et on repete ce nombre de fois la derniere taille.
Si le code correspond  a 17, on lis 3 bits en plus et on additionne 3 (donc un nombre final entre 3 et 10) et on met sur cette longueur des tailles de 0 (taille de 0 = pas de huffman code, charactere inutilisé)
Si on a 18 c'est exactement la meme chose sauf qu'on lis 7 bits et on additionne 11 (donc on repete entre 11 et 138 fois 0)

Une fois qu'on a lu touuuutes nos tailles, on fait encore la meme chose que pour la petite table mais sur les 2 grandes, associer chaque index a un huffman code de la taille indiquée.

On se retrouve donc bien avec deux table avec a chaque fois des huffman codes associés aux valeurs, nos tables finales pour décoder la data sont construites



Et pour finir, la troisieme et derniere etape : transformer cette merde en un beau paquet d'octet decompréssés et bien ordonnées.

Pour ce faire on refait a peu pres la meme chose qu'avec des plus grandes tables, et un joli buffer pour enregistrer les infos decompréssées.

C'est donc a ce moment qu'on lis les codes huffman de la table `hlit`. Je disais au tout début qu'on récupérait un nombre entre 0 et 285, et bien c'est ce moment.

Je vais le répéter maitenant qu'on sait d'ou vient ce nombre. Si il est entre 0 et 255, je met ce nombre direct dans mon buffer final. Si c'est 256 j'arrete de lire, c'est la fin.
Et si c'est entre 257 et 285 c'est le meme delire que tout a l'heure mais c'est pas exactement de simples repetitions.
Chaque nombre entre 257 et 285 va correspondre a 2 valeurs : repeat length et extra bits. Ces valeurs sont standards, je ne les inventes pas et cela donne des tables comme ça :
```
length_base[29] = {
  3, 4, 5, 6, 7, 8, 9, 10,
  11, 13, 15, 17,
  19, 23, 27, 31,
  35, 43, 51, 59,
  67, 83, 99, 115,
  131, 163, 195, 227, 258
};
length_extra_bits[29] = {
  0, 0, 0, 0, 0, 0, 0, 0,
  1, 1, 1, 1,
  2, 2, 2, 2,
  3, 3, 3, 3,
  4, 4, 4, 4,
  5, 5, 5, 5, 0
};
```

on recupere donc length_base[le nombre en question - 257] et length_extra_bits[le nombre en question - 257]

si length_extra_bits == 0 alors on repete uniquement ce fameux truc length base fois, Si il y a un extra bits, alors on lis a la suite ce nombre de bits et on l'additionne a length base pour avoir le npmbre de repetition.

Il suit ensuite une distance, qu'on recupere de la meme maniere mais pas avec les meme tables.

On se retrouve avec un taille de repetition et une distance, et on va simplement aller a cette distance et copier "taille de repetition" a l'emplacement actuel.

