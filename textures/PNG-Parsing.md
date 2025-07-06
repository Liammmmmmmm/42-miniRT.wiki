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

La premiere étape pour décoder un block, est de récupérer la table de huffman nécéssaire à décoder ce block. Or cette table est elle même compressée via huffman.

A reformuler bien :)

Donc en gros on commence avec un gros block de bits
Ce block la premiere chose qu'on fait c'est lire les 5 premiers bits. Le nombre que ça donne on va l'appeler `hlit`. On lui additionne 257 et ce sera le nombre de symboles / longeures.
Qu'est ce que les symboles/logueures ? On verra plus tard qu'on récuperera a chaque lecture un nombre (de 0 a 285, car comme on lis 5 bit au plus on a `11111` ce qui donne 31 + 257 = 285). Si ce nombre est de 0 a 255 c'est que c'est directement cette valeur en brut a ajouter. Imaginons on est en train de lire le premier truc et que ça nous donne jsp 145 ça veut dire que la valeur du premier octet de ta chaine décodée est 145 tout simplement.
Si on a le nombre 256 ça veut dire qu'on est a la fin du block et donc on arrete de lire.
et apres les symboles suivants sont ceux qu'on peut appeller des symboles de repetition. On en a donc entre 0 et 31 selon le nombre lu dans les 5 premier bit et je détaillerai ça plus tard.

On peut maintenant lire les 5 bits suivant. Ceux la on va stoquer le nombre dans `hdist` + 1 et ça sera pour notre table de distance. Ce qu'il faut savoir pour le moment c'est que cette table est un peu a part et on la detaillera plus tard, et le nombre stoqué sera donc entre 1 et 32

Et pour finir on lit 4 bit de plus, donc un nombre entre 0 et 15 auquel on ajoute 4 donc entre 4 et 19, et on l'appelle `hclen`. Ça ça va nous donner de quoi décoder les deux tables precedentes, car en effet on a leurs longueurs mais c'est tout on a rien d'autre et surtout pas de data. Pourquoi on a pas ces data ? Car les tables qui permetterons de decoder les données finales sont elles meme compréssés et encodées avec le meme algo et une table réduite, et cette table c'est `hclen`

On va donc partir sur notre premiere vrai étape : **décoder la micro table `hclen`**
Donc premier truc qu'on va faire c'est lire des logueurs données par `hclen`. Chaque longueur est encodée sur 3 bit (donc ça donne entre 0 et 7) et on en lis hclen fois (si les 4 bits lus étaient par exemple 2, on a ajouté 4 et on lis donc 6x 3 bits et on aura donc une liste de 6 longueurs)

Ces valeurs on va les ordonner dans un tableau de taille 19 (nombre max  de valeurs lisible) et dans un ordre standard qui nous est donné : `16, 17, 18, 0, 8, 7, 9, 6, 10, 5, 11, 4, 12, 3, 13, 2, 14, 1, 15` (la premiere valeur qu'on a lue sera a l'index 16, la deuxieme 17, la troisieme 18, la quatrieme 0 etc) Toutes les valeurs non remplies seront a 0.

On a donc a ce niveau un tableau de 19 valeurs entre 0 et 7, et chaque nombre correspond a la taille du `huffman code` qu'on va générer apres.
> Mais qu'est ce que c'est que c'est huffman codes ?
On y arrive tout de suite.
On va faire un deuxieme tableau de 19, et pour chaque code huffman.

Et donc on y vient, un code huffman ça va etre une suite binaire unique et qui ne pourras pas se supperposer avec une autre. **JE M'EXPLIQUE**
Imaginons qu'on ait plus un tableau de 0 a 18, mais un tableau de `A` à `D`. On va faire en sorte de donner aux symboles (ici lettre de A à D) les plus frequents la taille la plus petites.
On pourrait donc avoir comme tableau de tailles
```
A: 2
B: 3
C: 3
D: 2
```
Ce qui signifirait que A et D sont les lettres les plus frequentes dans la chaine encodéee. Et on donnerait finnalement ce fameux code huffman a chaque lettre, par exemple :
```
A: 00
B: 100
C: 101
D: 01
```
Et la nos codes ne sont pas supperposables. Par exemple si on a la chaine 01101000110001
On commence a la lire, premier bit 0, aucun symbole. deuxieme bit 1 : ça nous donne 01, on a un symbole qui correspond et aucun autre qui commence pareil, c'est donc un D.
Je met donc en gras ce qu'on a lu : **01**101000110001
Ensuite si on continue on a donc un 1, et on sait que si on commence par un 1 on ne peut pas faire que 2 bit de long. On lis donc les 2 suivants. On a ici 101 et hop, c'est un C
**01101**000110001
On continue, on a 00 puis 01 donc un A et encore un D.
**011010001**10001
Puis hop, 100 un B, et on fini avec 01 encore un D
**01101000110001**

On a donc dans cette chaine de seulement 14 bits DCADBD

Le principe avec notre tableau de 19 est exactement le meme sauf que au lieux que a chaque code de huffman lu on ne retourne pas A, B, C ou D mais un nombre entre 0 et 18 correspondant simplement a l'index du code dans le tableau.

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

