# 42-miniRT

<p align='center'>
   	<a href="https://www.linux.org/">
      	<img src="https://img.shields.io/badge/OS-Linux-blue?logo=linux&logoColor=white"
            alt="OS - Linux"></a>
   	<a href="https://wakatime.com/badge/user/7d36b55a-b5ff-46c4-b7fd-57604568d382/project/2be7688e-8980-4f81-b3b5-0d735d78b506">
		<img src="https://wakatime.com/badge/user/7d36b55a-b5ff-46c4-b7fd-57604568d382/project/2be7688e-8980-4f81-b3b5-0d735d78b506.svg"
			alt="wakatime"></a>
	<a href="https://wakatime.com/badge/user/2cf422fc-7a8c-481e-9a55-c4b5a1e914c2/project/e05ba099-dace-459e-9e7f-91951edb42a6">
      	<img src="https://wakatime.com/badge/user/2cf422fc-7a8c-481e-9a55-c4b5a1e914c2/project/e05ba099-dace-459e-9e7f-91951edb42a6.svg"
            alt="wakatime"></a>
	<a href="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white">
		<img src="https://img.shields.io/badge/C-00599C?logo=c&logoColor=white"
			alt="C"></a>
	<a href="https://github.com/Liammmmmmmm/42-miniRT/wiki">
		<img src="https://img.shields.io/badge/Wiki-Documentation-green?logo=github&logoColor=white"
			alt="Wiki"></a>
</p>

![Sponza](https://imgur.com/QvYqsTx.png)

## Introduction

Tout a commencé par un projet **miniRT** classique du cursus 42 : coder un raytracer basique en C avec quelques sphères et un plan. Mais avec [madelvin](https://github.com/delmath), on s'est rapidement dit : *"Et si on poussait ça un peu plus loin ?"*

Six mois plus tard, nous voici avec un **path tracer** complet capable de générer des meilleurs rendus que ce qu'on aurrait pu imaginer au depart.

## Ce qu'on a réussi à créer

Au final, on a transformé ce petit raytracer en quelque chose de bien plus ambitieux :

- **Un vrai path tracer** qui simule fidèlement la physique de la lumière
- **Une interface d'edit** pour créer et modifier des scènes en temps réel (en integrant tout un systeme de composants a la mlx)
- **Support de modèles 3D** : fini les sphères, place aux dragons et aux cathédrales !

![dinner table](https://imgur.com/b63ZIF1.png)
> On s'y croirait non ?

## Envie d'en savoir plus ?

On a documenté (presque) tout dans notre **[Wiki](https://github.com/Liammmmmmmm/42-miniRT/wiki)** ! 

Que vous soyez curieux de comprendre comment fonctionne le path tracing, que vous vouliez implémenter votre propre BVH, ou simplement voir plus de jolis rendus, vous trouverez votre bonheur dans la documentation.

**Quelques points d'entrée sympas :**
- **[Path Tracing & Matériaux](https://github.com/Liammmmmmmm/42-miniRT/wiki/Ray-tracing-&-Material)** - Le cœur du moteur de rendu
- **[BVH](https://github.com/Liammmmmmmm/42-miniRT/wiki/BVH)** - Comment on gère les scènes à millions de triangles
- **[Skybox HDRI](https://github.com/Liammmmmmmm/42-miniRT/wiki/Skybox)** - Pour des éclairages réalistes
- **[Caustiques](https://github.com/Liammmmmmmm/42-miniRT/wiki/Caustics)** - Parce que c'est beau les reflets dans l'eau

## Installation

```bash
sudo apt install libx11-dev libx11-xcb-dev libxext-dev libxrandr-dev libxfixes-dev libxrender-dev libxinerama-dev libbsd-dev libglew-dev libglfw3-dev

git clone https://github.com/Liammmmmmmm/42-miniRT.git
git submodule update --init
cd 42-miniRT

make

./miniRT scenes/example.rt
```

## Authors

**[Liammmmmmmm](https://github.com/Liammmmmmmm)** & **[delnath](https://github.com/delmath)**

*Projet réalisé dans le cadre du cursus 42, mais on avoue qu'on s'est un peu emportés...*

---

📖 **[Consultez notre Wiki pour la documentation complète](https://github.com/Liammmmmmmm/42-miniRT/wiki)**
