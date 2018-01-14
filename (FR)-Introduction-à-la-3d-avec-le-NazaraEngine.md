# Introduction
Pour cette introduction nous allons utiliser [l'exemple First Scene de Lynix](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/examples/FirstScene/main.cpp)

Dans cette exemple nous allons avoir besoin de tout les modules de Nazara et du NDK

Cet exemple présente :

- La création et gestion d'une fenêtre (Traitement des évènements clavier/souris)
- La gestion du clavier (Récupération de l'état d'une touche)
- Des outils pour afficher une scène basique via le chargement d'un modèle (et son affichage)
- L'éclairage directionnel
- La gestion d'une caméra free-fly (Avec déplacement fluide)
- La gestion basique d'une horloge
- La gestion de la console

# Préparation

Avant toute chose n'oubliez pas de récupérer les fichiers dans le dossier [Spaceship](https://github.com/DigitalPulseSoftware/NazaraEngine/tree/master/examples/bin/resources/Spaceship) et la [skybox](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/examples/bin/resources/skybox-space.png)

# Le code

Avant le `main` nous déclarons une petite fonction permettant de rendre le déplacement de la caméra moins ridige :
```cpp
Nz::Vector3f DampedString(const Nz::Vector3f& currentPos, const Nz::Vector3f& targetPos, float frametime, float springStrength = 3.f);
```
> Le code de cette fonction est à la fin de l'exemple pour les curieux

Ensuite nous déclarons dans la fonction `main` une Ndk::Application
(en rédaction)