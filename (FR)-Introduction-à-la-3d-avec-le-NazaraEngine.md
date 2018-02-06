# Introduction
Pour cette introduction nous allons utiliser [l'exemple First Scene de Lynix](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/examples/FirstScene/main.cpp)

Dans cette exemple nous allons avoir besoin de tous les modules de Nazara et du NDK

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

Ensuite nous déclarons dans la fonction `main` une Ndk::Application, qui est une classe s'occupant de l'initialisation du moteur ainsi que de la gestion de beaucoup de choses.
```cpp
Ndk::Application application;
```
Nazara étant initialisé, nous pouvons créer le monde qui contiendra notre scène.
Dans un ECS, le monde représente bien ce que son nom indique, c'est l'ensemble de ce qui existe au niveau de l'application.
Il contient les systèmes et les entités, ces dernières contenant les composants.
Il est possible d'utiliser plusieurs mondes au sein d'une même application, par exemple pour gérer un mélange de 2D et de 3D, mais nous verrons cela dans un prochain exemple.
```cpp
Ndk::WorldHandle world = application.AddWorld().CreateHandle();
```
> A noter que nous récupérons ici un Handle qui est un observateur intelligent, un pointeur qui suit l'objet en cas de déplacement et s'invalide quand il est détruit.
Nous pouvons maintenant ajouter des systèmes, mais dans cette introduction nous nous contenterons de ceux de base.

La première chose que nous faisons est d'ajouter un background (fond) à notre scène.
Il en existe plusieurs types, le moteur inclut pour l'instant trois d'entre eux:
- `ColorBackground`: Une couleur unie en fond
- `SkyboxBackground`: Une skybox en fond, un cube à six faces rendu autour de la caméra (En perdant la notion de distance)
- `TextureBackground`: Une texture en fond, celle-ci sera affichée derrière la scène

Nous choisirons ici une Skybox, cette dernière étant l'effet le plus réussi et convenant très bien à une scène spatiale.

Pour commencer il faut charger une texture de type cubemap, certaines images sont assemblées de cette façon, comme celle que nous allons utiliser. En réalité les textures "cubemap" regroupent six faces en une, pour faciliter leur utilisation. Nous créons une nouvelle texture et prenons une référence sur celle-ci (à la manière des pointeurs intelligents)
```cpp
Nz::TextureRef texture = Nz::Texture::New();
```
Ensuite nous la chargeons à partir d'un fichier et testons si elle est valide.
```cpp
if (texture->LoadCubemapFromFile("resources/skybox-space.png"))
{
    // Si la création du cubemap a fonctionné
    // On l'utilise ...
}
else 
    std::cout << "Failed to load skybox" << std::endl;
```
Maintenant que l'on a chargé la texture de la skybox, il faut créer la skybox, pour cela nous modifions le code plus haut en créant un `SkyboxBackground` qui sera stocké dans une `Ref` et ensuite nous l'assignons comme background du `RenderSystem`
```cpp
if (texture->LoadCubemapFromFile("resources/skybox-space.png"))
{
	// Si la création du cubemap a fonctionné

	// Nous créons alors le background à partir de notre texture (celui-ci va référencer notre texture, notre pointeur ne sert alors plus à rien).
	Nz::SkyboxBackgroundRef skybox = Nz::SkyboxBackground::New(std::move(texture));

	// Accédons maintenant au système de rendu faisant partie du monde
	Ndk::RenderSystem& renderSystem = world->GetSystem<Ndk::RenderSystem>(); // Une assertion valide la précondition "le système doit faire partie du monde"

	// Nous assignons ensuite notre skybox comme "fond par défaut" du système
	// La notion "par défaut" existe parce qu'une caméra pourrait utiliser son propre fond lors du rendu,
	// le fond par défaut est utilisé lorsque la caméra n'a pas de fond propre assigné
	renderSystem.SetDefaultBackground(std::move(skybox));

	// Notre skybox est maintenant référencée par le système, lui-même appartenant au monde, aucune libération explicite n'est nécessaire
}
```
Ensuite, nous allons rajouter un modèle à notre scène.
Les modèles représentent, globalement, tout ce qui est visible en trois dimensions.
Nous choisirons ici un vaisseau spatial (Quoi de mieux pour une scène spatiale ?).
```cpp
Nz::ModelRef spaceshipModel = Nz::Model::New();
```
Encore une fois, nous récupérons une référence plutôt que l'objet lui-même (cela va être très utile par la suite).

Ensuite nous allons charger notre modèle depuis un fichier, mais nous pouvons ajuster le modèle lors du chargement via
une structure permettant de paramétrer le chargement des modèles.
```cpp
Nz::ModelParameters params;
```
Etant donné que le format OBJ ne précise aucune échelle pour ses données, contrairement à Nazara (une unité = un mètre en 3D). Comme le vaisseau est très grand (Des centaines de mètres de long), nous allons le rendre plus petit pour les besoins de la démo.
```cpp
params.mesh.matrix.MakeScale(Nz::Vector3f(0.01f)); // Un centième de la taille originelle
```
Ce paramètre sert à indiquer la mise à l'échelle désirée lors du chargement du modèle.
(en rédaction)