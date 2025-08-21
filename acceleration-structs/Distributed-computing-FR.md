[English version of the page here](Distributed-computing-FR)

# Distributed computing : Le Maître et ses Workers

Nous parlerons ici d'une partie plutot simple en surface, mais un enfer de coordination en background : le **computing distribué**. Si rendre une image 4K avec 1000 samples par pixel sur votre laptop vous fait regretter de ne pas etre né avec des ordinateurs quantiques, cette section est pour vous. L'idée est simple : diviser pour régner, mais à l'échelle du réseau.

## Le Principe de Base : Client-Serveur

Notre architecture repose sur un modèle classique mais diablement efficace : le **client-serveur**. Imaginez une ruche : une reine qui coordonne et des ouvrières qui bossent. Ici, c'est pareil, mais avec moins de pollen et plus de pixels.

### Le Serveur (The Master)

Le serveur, c'est le cerveau de l'opération, le chef d'orchestre. Son rôle est noble mais minimaliste :

1.  **Porte d'entrée** : Il tourne en boucle sur une machine, à l'écoute sur un port réseau, attendant patiemment que des clients veuillent bien lui prêter main-forte.
2.  **Livre de recettes** : Il connaît parfaitement la scène à render (la caméra, les objets, les matériaux, etc.). C'est la seule entité qui possède cette vision globale.
3.  **Distributeur de tâches** : Quand un client se connecte et demande "What should I do, boss ?", le serveur lui donne la map, et le client lui renvoie ce qu'il calcule.
4.  **Collecteur de résultats** : Enfin, et c'est son dernier grand rôle, il réceptionne les **samples** calculés par les clients et les ajoute sagement à l'image finale, qui s'ameliore petit à petit.

### Le Client (The Worker)

Le client, c'est la muscle de l'opération. Une bête de calcul sans état d'âme (et sans interface graphique).

1.  **Machine à calculer** : Son seul but dans la vie est de manger des calculs de rayons et de recracher des samples. Il ne connaît rien du monde en dehors de la tâche qu'on lui a donnée.
2.  **Sans interface (Headless)** : Pas de fenêtre, pas d'affichage. Cela permet de lancer des clients sur des machines distantes très légères, voire sur des serveurs dans le cloud. Toute leur puissance est dédiée au calcul pur (nous avons nous meme loué des gpu sur des serveurs pour accelerer certaines rendus).
3.  **Éphémère** : Un client se connecte, fait son job, envoie ses résultats, et peut soit recevoir une nouvelle tâche sauf s'il a été déconnecté. La logique est simple et robuste.


## Le Réseau en C : Bienvenue au Niveau Bas

Ici, on quitte le monde douillet des bibliothèques haut niveau pour plonger dans les tréfords des **sockets BSD** et de la programmation système. Accrochez-vous, on va envoyer du `char *` jusqu'a vous faire regreter le.
Il sera difficile de faire comprendre l'enfer qu'est le reseau en c sans exemple concret, on va donc manger un peu de code ici :)

### La Danse des Sockets

Toute la magie (noire) du réseau repose sur les **sockets**. Imaginez ça comme des tuyaux avec une personne a chaque bout : le serveur en crée un et se met à l'écoute, et les clients en créent un autre pour appeler.

```c
// --- Côté Serveur (setup) ---
int server_fd = socket(AF_INET, SOCK_STREAM, 0); // Création du tuyaux

// ... on configure l'adresse et le port (struct sockaddr_in)...

// La boucle principale : accept() est l'opération bloquante, le grand sommeil
while (1) {
    int client_socket = accept(server_fd, (struct sockaddr *)&client_addr, &addrlen);
    // À ce stade, un client a connecté son tuyau au notre !
    // ... Il faut maintenant gérer cette connexion...
}
```
> Les yeux connaisseur pourront d'ailleur remarquer que les socket reseaux utilisent... des FD ! Effectivement, on en découvre tous les jours et dans un ordinateur tout est un fd, un fichier, un terminal, et maintenant un socket reseau. Effectivement pour plus de simplicité, notre socket met une moustache et se camoufle en un simple fd, plus simple a gérer.

Le problème ? `accept()` bloque. Si on reste là, on ne pourra gérer qu'un client à la fois. C'est là que notre ami le **multithreading** entre en jeu.

### Un Client, Un Thread (The "Accept Loop")

La solution est élégante et classique : dès qu'un client se connecte, on confie son `client_socket` (son **file descriptor** ou `fd`) à un thread dédié. Le thread principal peut ainsi retourner illico à `accept()` pour accueillir le prochain client.

C'est indispensable pour pouvoir gérer plusieurs clients, mais on se retrouve en conséquence avec des threads a gérer.

### Le Petit Rituel d'Authentification (Le "Handshake")

Avant de confier du travail à un inconnu, on vérifie son identité (de maniere tres basique, on calcule des petites images tranquilles pas un film disney). Le protocole est simple mais efficace :

1.  **Défi (Challenge)** : Dès la connexion, le serveur génère une chaîne aléatoire (un **nonce**) et l'envoie au client.
2.  **Réponse (Response)** : Le client connaît un mot de passe secret. Il combine le mot de passe et le nonce, calcule leur hash (avec **djb2** dans notre cas, on pousse pas trop) et renvoie cette signature au serveur.
3.  **Vérification** : Le serveur fait exactement le même calcul de son côté. Si les deux hashs correspondent, le client est légitime. Sinon, `close(client_fd)`.

L'avantage de ce systeme est que ni le client ni le serveur n'expose son mot de passe, tout en envoyant une clé unique a la connexion.

**Le point important** : Cet échange est le tout premier qui a lieu. Une fois passé, le canal de communication est considéré comme fiable et on peut passer aux choses sérieuses : l'envoi de tâches et la réception de samples.

Ce systeme n'est cependant pas infaible du tout. Un client avec un bon mot de passe peut alors envoyer ce qu'il veut, et par exemple avec un programme modifier un client peut casser le rendu final. 


## Le Protocole Maison : Envoyer l'univers dans un Tuyau

Une fois le client authentifié, il est temps de lui donner les outils pour travailler. Notre objectif : lui envoyer **l'intégralité de la scène** (la géométrie, les matériaux, l'accélérateur BVH, etc.). On ne laisse pas le client toucher a quoi que ce soit, on évite les problemes. Pour imager cela, on envoit a notre nouvel ouvrier le plan complet de l'usine pour qu'il puisse y travailler en distanciel.

Pour que cette opération complexe reste gérable, on a mis au point un petit protocole maison, basé sur l'envoi de **paquets avec un header custom**.

### L'Art du Header Maison

Le principe est simple et puissant : chaque envoi de données importantes est précédé d'un petit header qui dit "Attention, voici ce qui arrive !".

Notre header tient dans 10 octets :
```c
uint64_t data_size;  // La taille des données qui suivent ce header
uint16_t data_type;  // Un ID qui indique la NATURE des données (une valeur d'enum)
```

Mais attention, le socket ne nous laisse envoyer que des char, comment faire ?? La réponse est plutot simple, on joue avec les pointeurs et les casts, comme seuls les développeurs C savent le faire. Car apres tout 1 unit64_t, soit 8 octets, c'est 8 char non ?

```c
// --- Côté Serveur ---
char	header[10];

*(uint64_t *)header = size;
*(uint16_t *)(header + 8) = type;
send(sockfd, header, 10, 0);
```

C'est là que la magie (ou l'horreur, en fonction de votre pov) opère. On traite un simple tableau de `char` comme un `uint64_t`, puis comme un `uint16_t`, sans se soucier de l'alignement mémoire. Le C nous fait confiance, et c'est terrifiant et libérateur.

Le client receptionne cela et fait l'inverse de son coté et hop, on a les donnés.

### La Philosophie C : "Les Types ? Une Suggestion."

Cette approque illustre parfaitement la philosophie du C. Le langage vous donne des outils bas-niveau extrêmement puissants et vous fait confiance pour les utiliser à bon escient. Vous pouvez interpréter un même bloc de mémoire (`char[10]`) comme deux types entièrement différents (`uint64_t` / `uint16_t`) en quelques opérations de pointeurs. C'est ce qui rend le C à la fois dangereux et incroyablement efficace pour ce genre de tâche.

![types meme](https://imgur.com/NdRUZm0.png)


## Le Client Renvoie la Marchandise : Optimisation du Flux

Une fois le client lancé, il calcule et **accumule** des samples pour  le serveur. Mais on ne peut pas se permettre qu'il spam le serveur avec des milliers de petits paquets : ça tuerait la bande passante et les performances du serveur.

Notre solution : une politique d'envoi groupé avec un **timer minimal**. Le client attend au moins **30 secondes** entre deux envois. Cela permet :
1.  De regrouper un maximum de samples en un seul envoi.
2.  De réduire drastiquement la surcharge réseau (overhead) due aux en-têtes TCP.
3.  D'éviter de surcharger le serveur qui doit intégrer ces données.

### L'En-tête de Réponse du Client

Quand le timer est écoulé, le client prépare un paquet pour le serveur. Comme pour la réception, il utilise un **header custom** de 14 octets pour décrire les données qui suivent :

```c
char header[14];

*(uint64_t *)header = data_size;
*(uint16_t *)(header + 8) = accumulated_samples;
*(uint32_t *)(header + 10) = current_animation_frame;
```

**Signification des champs :**
- **`data_size`** : La taille brute (en octets) du bloc de données de samples qui suit l'en-tête. C'est crucial pour que le serveur sache combien d'octets lire.
- **`accumulated_samples`** : Le nombre de samples que représente ce paquet. Permet au serveur de cumuler a ses samples sans tout casser.
- **`current_animation_frame`** : Un identifiant de frame. **Indispensable pour les animations !** Cela empêche le serveur de mélanger les samples d'une frame N avec ceux d'une frame N+1, ce qui créerait un artefact illisible.

Ce système simple mais robuste garantit que la collaboration entre toutes les machines reste efficace et cohérente.


## Synchronisation : Le Ballet des Machines

Le vrai défi du computing distribué n'est pas de faire calculer les machines, mais de les faire **travailler ensemble** de manière cohérente, surtout sur une animation où la scène évolue.

### Le Décompte Final (Render Statique)

Lors d'un render d'image fixe, chaque client calcule jusqu'à atteindre le nombre de samples demandé par le serveur. Mais ils n'arrivent pas tous en même temps !

- **Le Serveur Patient** : Quand un client fini, il envoie son dernier paquet. Le serveur, lui, attend **30 secondes supplémentaires** après la "fin théorique" du render. Cette fenêtre permet de s'assurer de bien recevoir les **derniers samples** de tous les clients, même ceux qui ont une connexion lente ou un dernier calcul un peu long. C'est la politesse minimale pour éviter de couper quelqu'un en plein envoi.

### La Course contre la Montre (Animation)

Pour une animation, c'est une autre paire de manches. Chaque frame est un nouveau render, avec un **état de scène potentiellement différent**.

- **Nouvelle Map, Nouvelle Donne** : À chaque nouvelle frame, le serveur **renvoie la scène mise à jour** (la map) à tous les clients connectés, en utilisant le même protocole de header custom. Les clients jettent alors leur ancien état et recommencent à zéro sur la nouvelle frame.
- **Rester en Phase** : Le champ `current_animation_frame` dans l'en-tête client devient vital. Il permet au serveur d'**ignorer silencieusement** les paquets de samples qui arrivent en retard pour une frame précédente. Un client lent sur la frame 42 alors que tout le monde est passé à la frame 43 ? Ses paquets seront jetés. C'est cruel, mais nécessaire pour que le render de l'animation avance à un rythme constant.

## Conclusion

Notre système de computing distribué, bien que rudimentaire, est incroyablement efficace. Il transforme un réseau d'ordinateurs disparates en une seule et immense machine à calculer, capable de venir à bout de renders complexes (merci les cluster de dell de 42).

---

**Note a OVH**

> *Pour booster un peu nos vitesses de rendu, on a tenté de louer 2 H100 chez OVH. Après un ticket au support, la réponse fut un refus poli, estimant que notre projet de ray tracer n'était "pas assez sérieux" pour justifier l'accès à une telle ressource. On se contentera des 5090...*
