### Introduction

Les caustics sont les motifs lumineux brillants que l'on observe lorsque la lumière est focalisée après avoir été réfléchie par une surface courbe ou réfractée à travers un objet transparent. Notre moteur de rendu simule ces effets complexes en utilisant une technique appelée Photon Mapping.

Le principe est de simuler le trajet d'un grand nombre de photons depuis les sources lumineuses jusqu'à ce qu'elles frappent les surfaces de la scène. Cela se déroule en deux passes principales.

### Passe 1 : Le Lancer de Photons (Construction de la Carte)
La première étape consiste à construire une "carte" qui représente l'illumination indirecte due aux caustics.

Émission : Des milliers de photons sont émis depuis chaque source lumineuse de la scène. Chaque photon transporte une petite fraction de l'énergie totale de la lumière. La direction de départ de chaque photon est choisie de manière aléatoire pour couvrir toutes les possibilités.

Trajet : Chaque photon est ensuite tracé à travers la scène, rebondissant sur les objets qu'il rencontre. Son comportement dépend du matériau de la surface :

S'il frappe une surface réfléchissante (métallique), il rebondit simplement, en changeant de direction.

S'il frappe une surface transparente (diélectrique, comme du verre ou de l'eau), il se sépare : une partie est réfléchie et une autre est réfractée (elle traverse l'objet en déviant).

Stockage : Un photon n'est pas stocké à chaque rebond. Il n'est enregistré dans notre "carte de photons" que lorsqu'il frappe une surface diffuse (non-spéculaire) après avoir été réfléchi ou réfracté par une surface spéculaire. C'est cette condition qui nous permet de ne capturer que les photons contribuant aux effets de caustics.

À la fin de cette passe, nous obtenons un nuage de points en 3D, où chaque point représente un photon stocké avec sa position et l'énergie lumineuse qu'il transporte.

### Passe 2 : L'Estimation de la Radiance (Phase de Rendu)
La deuxième étape a lieu pendant le rendu final de l'image.

Intersection : Lorsqu'un rayon lancé depuis la caméra frappe une surface en un point P, le moteur de rendu calcule l'éclairage direct comme d'habitude. Pour ajouter les caustics, il doit estimer l'énergie lumineuse déposée par les photons autour de ce point P.

Recherche des Voisins : Pour ce faire, le moteur interroge la carte de photons. Il recherche efficacement les k photons les plus proches du point P (par exemple, les 50 plus proches). Cette recherche est rendue extrêmement rapide grâce à une structure de données optimisée appelée k-d tree.

Estimation de la Radiance : Une fois les k plus proches voisins trouvés, le système mesure la distance jusqu'au photon le plus éloigné parmi eux. Cette distance définit le rayon r d'une petite sphère d'influence autour du point P.

L'énergie de tous les photons à l'intérieur de cette sphère est additionnée.

Cette énergie totale est ensuite divisée par la surface de la sphère (πr²).

Le résultat est une estimation de la densité de lumière, ou radiance, qui correspond à l'intensité de l'effet de caustic à cet endroit précis. Cette couleur est alors ajoutée à la couleur finale du pixel.

En combinant ces deux passes, le système peut recréer de manière réaliste et efficace les motifs lumineux complexes des caustics.