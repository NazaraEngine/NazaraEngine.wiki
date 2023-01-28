## Tutoriel 01 - Afficher un Hello world !

Ce tutoriel vous expliquera comment concevoir en quelques lignes à peine une application fenêtrée avec Nazara, disposant d'un monde régi par un ECS ainsi qu'un élément graphique.

Nazara est un moteur modulaire, et le module que nous allons utiliser ici est NazaraGraphics, nous aurons donc besoin de celui-ci et ses dépendances (NazaraCore, NazaraUtility, NazaraPlatform et NazaraRenderer).

Avec [xmake](https://xmake.io), ceci suffirait : 
```lua
add_repositories("nazara-repo https://github.com/NazaraEngine/xmake-repo.git")
add_requires("nazaraengine", { debug = is_mode("debug") })

set_runtimes(is_mode("debug") and "MDd" or "MD")

target("NazaraProject")
    add_files("src/main.cpp")
    add_packages("nazaraengine", { components = {"graphics"} })
```

Nous partirons de ce code de base, courant en C++ :

```c++
#include <iostream>
    
int main()
{
    return EXIT_SUCCESS;
}
```

Pour commencer, nous allons instancier un objet de type `Nz::Application` (du module Core), celui-ci est template et nous pouvons lui indiquer les modules que nous comptons utiliser pour qu'il les initialise, ici `Nz::Graphics` (du module Graphics).

```c++
#include <Nazara/Core.hpp>
#include <Nazara/Graphics.hpp>
#include <iostream>
    
int main()
{
    Nz::Application<Nz::Graphics> app;
    return app.Run();
}
```

`Nz::Application` est également la classe qui va initialiser et libérer le moteur, ainsi que s'occuper de faire tourner l'application du début à la fin.  
La façon la plus simple de l'utiliser (mais pas la seule) consiste à appeler sa méthode `Run` dès que tous les préparatifs sont effectués.
Cette méthode va faire tourner une boucle infinie, si vous exécutez le code maintenant vous risquez de voir un coeur de processeur tourner à fond.

De base, une application ne fait pas grand chose, mais nous allons pouvoir lui rajouter des composants (`ApplicationComponent`), ceux-ci permettent de remplir les différentes fonctions dont nous avons besoin, encore une fois de façon modulaire.

Dans cet exemple, comme nous souhaitons ouvrir une fenêtre, nous allons rajouter un `AppWindowingComponent` et lui demander d'en ouvrir une pour nous.
Rajoutez le header `#include <Nazara/Platform/AppWindowingComponent.hpp>` pour y avoir accès et rajoutez ceci avant le `return`:
```cpp
    auto& windowing = app.AddComponent<Nz::AppWindowingComponent>();
```

Ceci rajoute un composant applicatif permettant de s'occuper du fenêtrage et de récupérer une référence dessus. C'est via ce composant que nous allons pouvoir gérer toutes les fenêtres (ou plus souvent, l'unique fenêtre) de notre application.

La prochaine étape qui nous intéresse consiste à créer une fenêtre, cela se fait aisément en utilisant le composant :
```c++
    Nz::Window& mainWindow = windowing.CreateWindow(Nz::VideoMode(1280, 720), "Tut01 - Hello world");
```

Cette  ligne va créer la fenêtre en question en précisant des paramètres comme le mode vidéo (définissant la taille de rendu de la fenêtre, c'est-à-dire sans compter les bordures), ainsi que son titre et optionnellement les flags de style (présence de bordure, possibilité de la redimensionner, etc.).

Nous obtenons donc le code suivant :

```c++
#include <Nazara/Core.hpp>
#include <Nazara/Graphics.hpp>
#include <Nazara/Platform/AppWindowingComponent.hpp>
#include <iostream>
    
int main()
{
    Nz::Application<Nz::Graphics> app;

    auto& windowing = app.AddComponent<Nz::AppWindowingComponent>();
    Nz::Window& mainWindow = windowing.CreateWindow(Nz::VideoMode(1280, 720), "Tut01 - Hello world");

    return app.Run();
}
```

Normalement en exécutant ce bout de code, vous devriez voir apparaitre une fenêtre de la taille et du titre demandés, que vous pouvez redimensionner, déplacer, et fermer (ce qui ferma l'application). Tout ceci est grâce au `Nz::AppWindowingComponent`.

![](https://i.snipboard.io/1HWXuC.jpg)

Évidemment, peu de gens se contentent d'une fenêtre vide, et nous allons vouloir obtenir un rendu dedans, et pour ce faire nous allons rajouter une scène pour gérer une caméra et des entités de façon plus générale.

Pour tout ceci, le moteur s'intègre facilement avec [EnTT](https://github.com/skypjack/entt) (attention à bien utiliser la même version que celle du moteur - vérifiez les releases).  
EnTT est un ECS (Entity-Component-System), qui permet de gérer des _entités_ (vides) à laquelles on peut rattacher à la volée des _composants_ qui vont être gérés par des _systèmes_, il s'agit d'une façon très populaire de gérer les entités dans le monde du jeu vidéo.

_Note: Il est tout à fait possible d'utiliser le moteur avec un autre ECS (ou même sans ECS) via l'interface plus bas niveau du moteur, ce n'est pas exposé dans ce tutoriel pour des mesures de simplicité._

-- Adaptation à suivre ici

Nous allons donc rajouter un monde à notre programme, rajoutez donc ces deux lignes avant la boucle principale :

```c++
        Ndk::World& world = application.AddWorld();
        world.GetSystem<Ndk::RenderSystem>().SetGlobalUp(Nz::Vector3f::Down());
```

La première ligne va créer notre monde de la même façon que notre fenêtre, en rendant l'application propriétaire.  
Quant à la seconde ligne, ne vous en préoccupez pas pour le moment, elle est très utile lorsque l'objectif est d'effectuer un rendu 2D car elle inverse le repère Y, mais ce n'est pas utile à savoir pour l'instant.

Si vous exécutez de nouveau l'application le seul changement que vous percevrez est que l'intérieur de la fenêtre est devenu noir, signe d'un changement en réalité beaucoup plus profond dans notre application : des systèmes ont été créés et sont maintenant mis à jour à chaque tour de boucle !

_Note : Les systèmes sont l'un des trois composants majeurs d'un ECS (d'où le nom Entity-Component-System) qui est le système gérant la scène dans le moteur. Les systèmes sont responsables de la mise à jour de la scène à chaque image pour un groupe d'entités._

Comme nous n'avons pour le moment aucune entité dans notre monde, rien n'est affiché. Cependant le système de rendu (ajouté par défaut lors de la création du monde) va remplir l'image à chaque tour de boucle avec ce qu'il peut afficher : rien du tout.

![](http://i.snag.gy/O32bi.jpg)

La première chose nécessaire dans une scène est un point de vue, autrement dit une caméra, et comme tout est une entité dans un ECS nous devons en créer une première !

```c++
Ndk::EntityHandle viewEntity = world.CreateEntity();
```

_Note : Nous récupérons un EntityHandle au lieu d'une référence ou d'un pointeur : la différence est qu'un EntityHandle se met à jour si l'entité bouge de position en mémoire (ce qui peut arriver à la création d'une autre entité) ou si elle est détruite._

Notre entité nouvellement créée ne contient absolument rien, elle est assimilable à un nombre (que vous pouvez récupérer avec `viewEntity->GetId()`) sans autre information. Nous devons lui rajouter des **composants** pour stocker des informations et développer une utilité à travers le monde via des **systèmes** chargés de s'occuper des entités possédant certains composants.  
Cette architecture s'appelle un **ECS** (Entity-Component-System), fonctionnant par composition à l'exécution plutôt que par héritage, selon l'approche classique.

La grande majorité des entités que vous allez créer dans n'importe quelle scène de votre application nécessite un NodeComponent, qui donne notamment une position dans l'espace à votre entité, ainsi qu'un système permettant l'héritage.

La syntaxe pour ajouter un composant est celle-ci :

```c++
viewEntity->AddComponent<Ndk::NodeComponent>();
```

La fonction renvoie une référence vers le composant nouvellement créé, nous ne l'utiliserons pas ici car nous n'avons rien à configurer au niveau de la position de l'espace de notre caméra dans cet exemple. Veuillez cependant prendre note que cette référence n'est pas faite pour être conservée car elle peut être invalidée dès la prochaine mise à jour du monde (pour des raisons techniques, les composants peuvent être amenés à se déplacer en mémoire).  
Si vous désirez garder une référence persistante vers un composant, utilisez la classe `Ndk::NodeComponentHandle` (nom du composant suffixé de "Handle").

Le deuxième et dernier composant que nous ajouterons à cette entité est lié à la fonction que nous souhaitons lui donner : un `CameraComponent`.  
Ce composant est utilisé par le système de rendu (souvenez-vous, le `RenderSystem`) en association avec le `NodeComponent` pour donner toutes les informations utiles à notre rendu.

Ajoutez donc le code suivant :

```c++
Ndk::CameraComponent& viewer = viewEntity->AddComponent<Ndk::CameraComponent>();
viewer.SetTarget(&mainWindow);
viewer.SetProjectionType(Nz::ProjectionType_Orthogonal);
```

La première ligne va, sans grande surprise, créer et ajouter le composant à notre entité, mais les lignes suivantes sont plus intéressantes : `viewer.SetTarget(&mainWindow);` va préciser la cible du rendu, c'est-à-dire l'endroit où sera envoyé le résultat du rendu par la carte graphique, dans notre cas nous désirons afficher le résultat sur notre fenêtre.

_Note : La différence entre une fenêtre `Window` et `RenderWindow` est que cette dernière peut être utilisée pour afficher le rendu, mais il est également possible d'effectuer du rendu sans l'afficher directement via la classe `RenderTexture` : cela s'appelle le Render-To-Texture, ou RTT, nous verrons cette fonctionnalité plus en détail dans un autre tutoriel._

La troisième et dernière ligne, `viewer.SetProjectionType(Nz::ProjectionType_Orthogonal);`, va spécifier que nous voulons une _projection_ orthogonale (au lieu d'une projection en perspective par défaut) ; je vous invite à vous renseigner sur les matrices de projection si vous souhaitez plus de détails, sinon souvenez-vous juste qu'il faut le préciser si nous voulons un rendu bi-dimensionnel.

```c++
#include <Nazara/Renderer.hpp>
#include <Nazara/Utility.hpp>
#include <NDK/Application.hpp>
#include <NDK/Components.hpp>
#include <NDK/Systems.hpp>
#include <iostream>

int main()
{
    Ndk::Application application;

    Nz::RenderWindow& mainWindow = application.AddWindow<Nz::RenderWindow>();
    mainWindow.Create(Nz::VideoMode(800, 600, 32), "Test");

    Ndk::World& world = application.AddWorld();
    world.GetSystem<Ndk::RenderSystem>().SetGlobalUp(Nz::Vector3f::Down());

    Ndk::EntityHandle viewEntity = world.CreateEntity();
    viewEntity->AddComponent<Ndk::NodeComponent>();

    Ndk::CameraComponent& viewer = viewEntity->AddComponent<Ndk::CameraComponent>();
    viewer.SetTarget(&mainWindow);
    viewer.SetProjectionType(Nz::ProjectionType_Orthogonal);

    while (application.Run())
    {
        mainWindow.Display();
    }

    return EXIT_SUCCESS;
}
```

Nous avons presque terminé. Maintenant que nous avons de quoi afficher, il ne nous manque que quelque chose à afficher !  
Pour perpétuer la belle tradition des hello worlds, nous allons afficher à l'écran du texte.

Pour ce faire, nous aurons besoin de deux nouvelles classes dédiées à la gestion des textes d'un point de vue graphique. Rassurez-vous, elles sont plutôt simples :
* **Nz::SimpleTextDrawer :** Le dessinateur, c'est cette classe qui est responsable de positionner chaque lettre au bon endroit, de leur appliquer une couleur, une taille, etc.
* **Nz::TextSprite :** Le sprite textuel, c'est lui qui va afficher le texte que nous lui aurons associé. Cette classe fait partie du module graphique et nous l’inclurons donc.

_Note : `SimpleTextDrawer` n'est qu'une implémentation d'un TextDrawer, faite pour gérer un texte d'une même police, couleur, taille et style. Plus tard nous verrons la classe `RichTextDrawer`, faite pour mélanger plusieurs polices, styles, etc. ensemble._

Rajoutons donc ces deux lignes :

```c++
    Nz::TextSpriteRef textSprite = Nz::TextSprite::New();
    textSprite->Update(Nz::SimpleTextDrawer::Draw("Hello world !", 72));
```

La première ligne va récupérer une référence (`TextSpriteRef` étant un alias de `ObjectRef<TextSprite>`), un pointeur intelligent à compteur (équivalent au shared_ptr) sur notre objet nouvellement créé.  
La seconde ligne va sans surprise faire appel à notre drawer pour dessiner le texte et recevoir le résultat.

_Note : Un TextDrawer n'a pas besoin de vivre aussi longtemps que le TextSprite, à vrai dire le TextDrawer n'est utilisé par le TextSprite qu'au moment de l'appel à `TextSprite::Update`._

Comme nous avons juste besoin de notre `SimpleTextDrawer` une seule fois, nous pouvons utiliser la méthode statique `Draw` pour récupérer une instance à usage unique. Cependant il peut être utile parfois de conserver cette instance (attention, notre TextSprite ne possède que des informations brutes pour la carte graphique ; les informations de couleur, de police et même le texte affiché ne peuvent être récupérés qu'au niveau du `TextDrawer`).

Cette méthode statique possède la signature suivante :

```c++
static SimpleTextDrawer Draw(const String& str, unsigned int characterSize, UInt32 style = TextStyle_Regular, const Color& color = Color::White);
```

Je vous invite donc à changer les paramètres utilisés à votre guise !

Maintenant que nous avons quelque chose à afficher, il nous reste une dernière étape : créer une entité pour afficher notre texte, vous connaissez le début :

```c++
    Ndk::EntityHandle text = world.CreateEntity();
    Ndk::NodeComponent& nodeComponent = text->AddComponent<Ndk::NodeComponent>();
```

Nous gardons une référence sur notre composant, elle nous sera utile pour la suite.

Rajoutons maintenant un composant graphique, c'est-à-dire un `Ndk::GraphicsComponent`. Ce composant très simple est un point d'ancrage sur lequel nous pouvons attacher la plupart des choses pouvant être affichées à l'écran, qui font partie de la catégorie des **représentables instanciés** (un même objet pouvant être attachés à un nombre illimité d'entités,  nous verrons tout ceci plus en détail dans un autre tutoriel), dont le `TextSprite` fait partie.

Rajoutez donc ce code :

```c++
    Ndk::GraphicsComponent& graphicsComponent = text->AddComponent<Ndk::GraphicsComponent>();
    graphicsComponent.Attach(textSprite);
```

Et observez le résultat !

```c++
#include <Nazara/Graphics.hpp>
#include <Nazara/Renderer.hpp>
#include <Nazara/Utility.hpp>
#include <NDK/Application.hpp>
#include <NDK/Components.hpp>
#include <NDK/Systems.hpp>
#include <NDK/World.hpp>
#include <iostream>

int main()
{
    Ndk::Application application;

    Nz::RenderWindow& mainWindow = application.AddWindow<Nz::RenderWindow>();
    mainWindow.Create(Nz::VideoMode(800, 600, 32), "Test");

    Ndk::World& world = application.AddWorld();
    world.GetSystem<Ndk::RenderSystem>().SetGlobalUp(Nz::Vector3f::Down());


    Ndk::EntityHandle viewEntity = world.CreateEntity();
    viewEntity->AddComponent<Ndk::NodeComponent>();

    Ndk::CameraComponent& viewer = viewEntity->AddComponent<Ndk::CameraComponent>();
    viewer.SetTarget(&mainWindow);
    viewer.SetProjectionType(Nz::ProjectionType_Orthogonal);


    Nz::TextSpriteRef textSprite = Nz::TextSprite::New();
    textSprite->Update(Nz::SimpleTextDrawer::Draw("Hello world !", 72));

    Ndk::EntityHandle text = world.CreateEntity();
    Ndk::NodeComponent& nodeComponent = text->AddComponent<Ndk::NodeComponent>();

    Ndk::GraphicsComponent& graphicsComponent = text->AddComponent<Ndk::GraphicsComponent>();
    graphicsComponent.Attach(textSprite);

    while (application.Run())
    {
        mainWindow.Display();
    }

    return EXIT_SUCCESS;
}
```

![](http://i.snag.gy/21ZM2.jpg)

Enfin quelque chose à l'écran !  
Le point d'origine du texte (et des sprites en général) étant le repère en haut à gauche, notre texte se retrouve collé au coin de la fenêtre. Voyons si nous pouvons arranger ça.

Rajoutez ce dernier bout de code avant la boucle :

```c++
    Nz::Boxf textBox = graphicsComponent.GetBoundingVolume(0).aabb;
    Nz::Vector2ui windowSize = mainWindow.GetSize();
    nodeComponent.SetPosition(windowSize.x / 2 - textBox.width / 2, windowSize.y / 2 - textBox.height / 2);
```

Ce qu'il fait est clair, nous récupérons l'AABB du composant graphique de notre entité, c'est-à-dire la 'boite' qui englobe tout ce que nous affichons. Nous nous servons ensuite des dimensions de notre texte et de la fenêtre pour positionner le texte exactement au centre de celle-ci.

![](http://i.snag.gy/8ZzA2.jpg)

Avec notre code final :

```c++
#include <Nazara/Graphics.hpp>
#include <Nazara/Renderer.hpp>
#include <Nazara/Utility.hpp>
#include <NDK/Application.hpp>
#include <NDK/Components.hpp>
#include <NDK/Systems.hpp>
#include <NDK/World.hpp>
#include <iostream>

int main()
{
    Ndk::Application application;

    Nz::RenderWindow& mainWindow = application.AddWindow<Nz::RenderWindow>();
    mainWindow.Create(Nz::VideoMode(800, 600, 32), "Test");

    Ndk::World& world = application.AddWorld();
    world.GetSystem<Ndk::RenderSystem>().SetGlobalUp(Nz::Vector3f::Down());


    Ndk::EntityHandle viewEntity = world.CreateEntity();
    viewEntity->AddComponent<Ndk::NodeComponent>();

    Ndk::CameraComponent& viewer = viewEntity->AddComponent<Ndk::CameraComponent>();
    viewer.SetTarget(&mainWindow);
    viewer.SetProjectionType(Nz::ProjectionType_Orthogonal);


    Nz::TextSpriteRef textSprite = Nz::TextSprite::New();
    textSprite->Update(Nz::SimpleTextDrawer::Draw("Hello world !", 72));

    Ndk::EntityHandle text = world.CreateEntity();
    Ndk::NodeComponent& nodeComponent = text->AddComponent<Ndk::NodeComponent>();

    Ndk::GraphicsComponent& graphicsComponent = text->AddComponent<Ndk::GraphicsComponent>();
    graphicsComponent.Attach(textSprite);

    Nz::Boxf textBox = graphicsComponent.GetBoundingVolume(0).aabb;
    Nz::Vector2ui windowSize = mainWindow.GetSize();
    nodeComponent.SetPosition(windowSize.x / 2 - textBox.width / 2, windowSize.y / 2 - textBox.height / 2);

    while (application.Run())
    {
        mainWindow.Display();
    }

    return EXIT_SUCCESS;
}
```

***

## Bonus

Notre fond noir étant un peu triste, voici une ligne vous permettant de changer sa couleur :

```c++
    world.GetSystem<Ndk::RenderSystem>().SetDefaultBackground(Nz::ColorBackground::New(Nz::Color(117, 122, 214)));
```

Je vous invite à expérimenter comme bon vous semble !
  
[(FR) Tutoriel: [02] Gestion des événements](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel:-%5B02%5D-Gestion-des-%C3%A9v%C3%A9nements)