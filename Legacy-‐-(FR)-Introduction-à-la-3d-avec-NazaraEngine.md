# ⚠️ Cette page wiki concerne une ancienne version du moteur (branche legacy), elles sont gardées à titre informatif mais ne sont pas à jour pour la version actuelle de Nazara  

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

Avant toute chose, n'oubliez pas de récupérer les fichiers dans le dossier [Spaceship](https://github.com/DigitalPulseSoftware/NazaraEngine/tree/master/examples/bin/resources/Spaceship) et la [skybox](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/examples/bin/resources/skybox-space.png)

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

Pour commencer il faut charger une texture de type cubemap, certaines images sont assemblées de cette façon, comme celle que nous allons utiliser. En réalité les textures "cubemap" regroupent six faces en une, pour faciliter leur utilisation. Nous créons une nouvelle texture et prenons une référence sur celle-ci (à la manière des pointeurs intelligents).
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
Maintenant que l'on a chargé la texture de la skybox, il faut créer la skybox, pour cela nous modifions le code plus haut en créant un `SkyboxBackground` qui sera stocké dans une `Ref` et ensuite nous l'assignons comme background du `RenderSystem`.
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
Ensuite, nous allons ajouter un modèle à notre scène.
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

Etant donné que le format OBJ ne précise aucune échelle pour ses données, contrairement à Nazara (une unité = un mètre dans Nazara). Comme le vaisseau est très grand (Des centaines de mètres de long), nous allons le rendre plus petit pour les besoins de la démo.
```cpp
params.mesh.matrix.MakeScale(Nz::Vector3f(0.01f)); // Un centième de la taille originelle
```
Ce paramètre sert à indiquer la mise à l'échelle désirée lors du chargement du modèle.

Les UVs de ce fichier sont retournées (repère OpenGL, origine coin bas-gauche) par rapport à ce que le moteur attend (haut-gauche). Nous devons donc indiquer au moteur de les retourner lors du chargement.
```cpp
params.mesh.texCoordScale.Set(1.f, -1.f);
```

Nazara va, par défaut, optimiser les modèles pour un rendu plus rapide, cela peut prendre du temps et n'est pas nécessaire ici. Donc nous changeons le paramètre suivant :
```cpp
params.mesh.optimizeIndexBuffers = false;
```

On charge enfin le modèle depuis son fichier. Le moteur va charger le fichier et essayer de retrouver les fichiers associés (comme les matériaux, textures, ...).
```cpp
if (!spaceshipModel->LoadFromFile("resources/Spaceship/spaceship.obj", params))
{
	// Si le chargement a échoué (fichier inexistant/invalide), il ne sert à rien de continuer
	std::cout << "Failed to load spaceship" << std::endl;
	std::getchar();

	return EXIT_FAILURE;
}
```

Nous voulons afficher quelques statistiques relatives au modèle, comme le nombre de sommets et de triangles. Pour cela, nous devons accéder au mesh (maillage 3D).
```cpp
Nz::Mesh* mesh = spaceshipModel->GetMesh();
std::cout << mesh->GetVertexCount() << " sommets" << std::endl;
std::cout << mesh->GetTriangleCount() << " triangles" << std::endl;
```
> Si nous voulions stocker le mesh pour nous en servir après, nous devrions alors récupérer une référence pour nous assurer qu'il ne sera pas supprimé tant que nous l'utilisons, mais ici nous faisons un accès direct et ne nous servons plus du pointeur par la suite. Il est donc acceptable d'utiliser un pointeur nu ici.

Le format OBJ ne précise pas l'utilisation d'une normal map, nous devons donc la charger manuellement. Pour commencer on récupère le matériau du mesh, celui-ci en possède plusieurs mais celui qui nous intéresse, celui de la coque, est le second (Cela est bien entendu lié au modèle en lui-même).
```cpp
Nz::Material* material = spaceshipModel->GetMaterial(1); // Encore une fois nous ne faisons qu'un accès direct.
```
On lui indique ensuite le chemin vers la normal map.
```cpp
if (!material->SetNormalMap("resources/Spaceship/Texture/normal.png"))
{
	// Le chargement a échoué, peut-être le fichier n'existe pas, ou n'est pas reconnu par le moteur
	// Mais ce n'est pas une erreur critique, le rendu peut quand même se faire (Mais sera moins détaillé)
	std::cout << "Failed to load normal map" << std::endl;
}
```
Bien, nous avons un modèle valide, mais celui-ci ne consiste qu'en des informations de rendu, de matériaux et de textures.
Commençons donc par créer une entité vide, cela se fait en demandant au monde de générer une nouvelle entité.
```cpp
Ndk::EntityHandle spaceship = world->CreateEntity();
```
Nous avons désormais une entité, mais celle-ci ne contient rien et n'a d'autre propriété qu'un identifiant. Nous devons donc lui rajouter les composants que nous voulons.

Un NodeComponent donne à notre entité une position, rotation, échelle, et nous permet de l'attacher à d'autres entités (ce que nous ne ferons pas ici). Étant donné que par défaut, un NodeComponent se place en (0,0,0) sans rotation et avec une échelle de 1,1,1 et que cela nous convient, nous n'avons pas besoin d'agir sur le composant créé.
```cpp
spaceship->AddComponent<Ndk::NodeComponent>();
```
Bien, notre entité nouvellement créé dispose maintenant d'une position dans la scène, mais est toujours invisible. Nous lui ajoutons donc un GraphicsComponent.
```cpp
Ndk::GraphicsComponent& spaceshipGraphics = spaceship->AddComponent<Ndk::GraphicsComponent>();
```
Ce composant sert de point d'attache pour tous les renderables instanciés (tels que les modèles, les sprites, le texte, etc.). Cela signifie également qu'un modèle peut être attaché à autant d'entités que nécessaire.
> Afin de maximiser les performances, essayez d'avoir le moins de renderables instanciés/matériaux et autres ressources possible le moteur fonctionne selon le batching et regroupera par exemple tous les modèles identiques ensembles lors du rendu.
```cpp
spaceshipGraphics.Attach(spaceshipModel);
```
Nous avons besoin également d'une caméra pour servir de point de vue à notre scène, celle-ci sera à l'écart du modèle regardant dans sa direction.

On conserve la rotation à part via des angles d'eulers pour la caméra free-fly.
```cpp
Nz::EulerAnglesf camAngles(0.f, -20.f, 0.f);
```
Nous créons donc une seconde entité.
```cpp
Ndk::EntityHandle camera = world->CreateEntity();
```
> La création d'entité est une opération légère au sein du moteur, mais plus vous aurez d'entités et plus le processeur devra travailler.
Notre caméra a elle aussi besoin d'être positionnée dans la scène.
```cpp
Ndk::NodeComponent& cameraNode = camera->AddComponent<Ndk::NodeComponent>();
cameraNode.SetPosition(0.f, 0.25f, 2.f); // On place la caméra à l'écart
cameraNode.SetRotation(camAngles);
```
Elle a besoin d'un composant pour représenter un point de vue de la scène, le CameraComponent.
```cpp
Ndk::CameraComponent& cameraComp = camera->AddComponent<Ndk::CameraComponent>();
```
Ajoutons un composant écouteur, si nous venions à avoir du son.
```cpp
camera->AddComponent<Ndk::ListenerComponent>();
```
Et on n'oublie pas de définir les plans délimitant le champs de vision (Seul ce qui se trouvera entre les deux plans sera rendu).

La distance entre l'oeil et le plan éloigné
```cpp
cameraComp.SetZFar(5000.f);
```
La distance entre l'oeil et le plan rapproché (0 est une valeur interdite car la division par zéro l'est également).
```cpp
cameraComp.SetZNear(0.1f);
```
**Attention :**  Attention que le ratio entre les deux (zFar/zNear) doit rester raisonnable, dans le cas contraire vous risquez un phénomène de "Z-Fighting" (Impossibilité de déduire quelle surface devrait apparaître en premier) sur les surfaces éloignées.

Il ne nous manque plus maintenant que de l'éclairage, sans quoi la scène sera complètement noire.

Il existe trois types de lumières:
1. DirectionalLight: Lumière infinie sans position, envoyant de la lumière dans une direction particulière
2. PointLight: Lumière située à un endroit précis, envoyant de la lumière finie dans toutes les directions
3. SpotLight: Lumière située à un endroit précis, envoyant de la lumière vers un endroit donné, avec un angle de diffusion

Nous allons créer une lumière directionnelle pour représenter la nébuleuse de notre skybox. Encore une fois, nous créons notre entité.
```cpp
Ndk::EntityHandle nebulaLight = world->CreateEntity();
```
Nous lui ajoutons une position dans la scène.
```cpp
Ndk::NodeComponent& nebulaLightNode = nebulaLight->AddComponent<Ndk::NodeComponent>();
```
Et ensuite le composant principal, le LightComponent.
```cpp
Ndk::LightComponent& nebulaLightComp = nebulaLight->AddComponent<Ndk::LightComponent>(Nz::LightType_Directional);
```
Il nous faut ensuite configurer la lumière. Pour commencer, sa couleur, la nébuleuse étant d'une couleur jaune, j'ai choisi ces valeurs.
```cpp
nebulaLightComp.SetColor(Nz::Color(255, 182, 90));
```
Nous appliquons ensuite une rotation de sorte que la lumière dans la même direction que la nébuleuse.
```cpp
nebulaLightNode.SetRotation(Nz::EulerAnglesf(0.f, 102.f, 0.f));
```

(en rédaction)