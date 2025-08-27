Introduction
Un k-d tree (arbre k-dimensionnel) est une structure de données spatiale utilisée pour organiser un ensemble de points dans un espace à k dimensions. Dans notre cas (k=3), il est utilisé pour structurer le nuage de photons dans l'espace 3D de la scène.

Son objectif principal est de rendre les recherches spatiales, comme la recherche des plus proches voisins, extrêmement rapides. Au lieu de comparer un point avec tous les autres photons de la scène (ce qui serait très lent), le k-d tree permet d'éliminer d'immenses portions de l'espace en quelques étapes, transformant une recherche lente en une opération quasi-instantanée.

On peut le voir comme une version avancée du jeu "20 Questions", où chaque question divise l'espace de recherche en deux pour trouver rapidement un point.

Construction de l'Arbre
La construction du k-d tree est un processus qui prend en entrée le nuage de photons non trié et le réorganise de manière hiérarchique. Notre implémentation utilise une approche itérative (basée sur une pile) pour des raisons d'efficacité et pour éviter les limites de la récursion.

Partition de l'Espace : Le principe est de diviser récursivement le nuage de points en deux sous-ensembles de taille égale.

Au premier niveau (la racine de l'arbre), on divise l'espace selon l'axe X.

Aux niveaux suivants, on alterne l'axe de division : Y, puis Z, puis on recommence avec X, etc.

Choix du Pivot : Pour un axe donné, l'algorithme trouve le photon médian. C'est le photon qui, si tous les photons étaient triés sur cet axe, se trouverait exactement au milieu. Tous les photons avec une coordonnée inférieure à celle du médian vont dans le sous-arbre de gauche, et tous ceux avec une coordonnée supérieure vont dans le sous-arbre de droite.

Nœuds Internes et Feuilles : Ce processus de division crée l'arbre :

Nœud Interne : Chaque nœud qui effectue une division stocke l'axe de coupe (X, Y, ou Z), la position du plan de coupe (la coordonnée du photon médian), et des pointeurs vers ses deux enfants (gauche et droit).

Nœud Feuille : Lorsque le nombre de photons dans un sous-ensemble devient très petit (inférieur à un seuil prédéfini), la division s'arrête. Ce nœud devient une "feuille" et stocke directement la petite liste des photons qu'il contient.

Recherche dans l'Arbre : Les k Plus Proches Voisins (k-NN)
Une fois l'arbre construit, il peut être utilisé pour trouver efficacement les k photons les plus proches d'un point P.

Descente : La recherche commence à la racine. À chaque nœud, on compare la coordonnée du point P sur l'axe de coupe du nœud. Cela nous indique quel chemin (gauche ou droit) est le plus susceptible de contenir les voisins les plus proches. L'algorithme descend dans l'arbre en suivant ce chemin jusqu'à atteindre une feuille.

Examen de la Feuille : Une fois dans une feuille, une recherche par force brute est effectuée sur le petit nombre de photons qu'elle contient. Les distances sont calculées, et une liste des k meilleurs candidats est maintenue et mise à jour.

Retour en Arrière (Backtracking) : C'est l'étape la plus importante. En remontant l'arbre, à chaque nœud, l'algorithme effectue une vérification cruciale : il regarde si la sphère de recherche (définie par la distance au plus éloigné des k voisins trouvés jusqu'à présent) intersecte le plan de coupe du nœud.

Si la sphère ne traverse pas le plan, cela signifie que l'autre sous-arbre ne peut contenir aucun photon plus proche. On peut donc l'ignorer en toute sécurité, ce qui permet de gagner un temps considérable.

Si la sphère traverse le plan, il existe une chance qu'un voisin encore plus proche se trouve dans l'autre sous-arbre. L'algorithme doit alors également descendre et explorer cette autre branche.

Grâce à ce mécanisme de taille intelligente, le k-d tree garantit de trouver les véritables plus proches voisins sans jamais avoir à parcourir la totalité des points.