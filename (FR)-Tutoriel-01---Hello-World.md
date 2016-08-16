## Tutoriel 01 - Afficher un Hello world !

Ce tutoriel vous expliquera comment concevoir en quelques lignes à peine une application fenêtrée avec Nazara, disposant d'un monde régit par un ECS ainsi qu'un élément graphique.

Nous allons utiliser ici deux bibliothèques distinctes : Nazara Engine (Représenté par le namespace Nz) et Nazara Development Kit (NDK, représenté par le namespace Ndk).

Nous partirons de ce code de base, courant en C++:

```c++
    #include <iostream>
    
    int main()
    {
        return EXIT_SUCCESS;
    }
```
Pour commencer, nous allons instancier un objet de type `Ndk::Application`, l'application représente la classe centrale du design de conception du NDK, et permet de gérer les fenêtres et _mondes_ de notre projet.

```c++
    #include <NDK/Application.hpp>
    #include <iostream>
    
    int main()
    {
        Ndk::Application application;
        return EXIT_SUCCESS;
    }
```

**Attention:** Cette classe, bien qu'instanciée par l'utilisateur, ne peut exister qu'en un seul et unique exemplaire à un moment donné du programe.

_Note: Il vous est également possible d'hériter de la classe Ndk::Application pour concevoir votre propre classe personnalisée._

L'application est également la classe qui va initialiser et libérer le moteur, implicitement, lors de sa création et destruction.

La prochaine étape qui nous intéresse consiste à créer une fenêtre, cela se fait aisément:

```c++
    Nz::RenderWindow& mainWindow = application.AddWindow<Nz::RenderWindow>();
    mainWindow.Create(Nz::VideoMode(800, 600, 32), "Test");
```

La première ligne demande à notre application d'instancier un objet fenêtre de type `Nz::RenderWindow` (étant donné que nous désirons effectuer un rendu à l'intérieur), cette classe faisant partie du module de rendu de Nazara, nous n'oublierons pas d'inclure `Nazara/Renderer.hpp`.  
La seconde ligne va créer la fenêtre en question en précisant des paramètres comme le mode vidéo (définissant la taille de la rendu de la fenêtre, c'est-à-dire sans les bordures, et le nombre de bits par pixel), ainsi que son titre et accessoirement d'autres choses que nous ne définirons pas ici.

Créer la fenêtre de cette façon rend l'application propriétaire de la fenêtre, ce qui nous libère de sa gestion mémoire et nous offre d'autres avantages que nous verrons par la suite.

_Note: Il vous est également possible de construire la fenêtre via son constructeur en passant des arguments à la méthode `AddWindow`._


Nous obtenons donc le code suivant:
```c++
    #include <Nazara/Renderer.hpp>
    #include <NDK/Application.hpp>
    #include <iostream>
    
    int main()
    {
        Ndk::Application application;

        Nz::RenderWindow& mainWindow = application.AddWindow<Nz::RenderWindow>();
        mainWindow.Create(Nz::VideoMode(800, 600, 32), "Test");

        return EXIT_SUCCESS;
    }
```

Si vous exécutez ce bout de code, vous aurez peut-être la chance de voir une fenêtre apparaître brièvement pour être refermée immédiatement après, à cause de la fin de notre application.

En rajoutant un appel bloquant comme `std::getchar();` après la création de notre fenêtre, celle-ci resterait mais ne serait pas très réactive, en effet notre programme ne dispose d'aucune boucle principale !

_Note: Tout programme graphique contient une boucle principale, responsable de la gestion des événements mais aussi du rendu de l'application._

Nous allons donc simplement rajouter ce bout de code à notre programme, après la création de la fenêtre:

```c++
        while (application.Run())
        {
            Nz::WindowEvent event;
            while (mainWindow.PollEvent(&event))
            {
                if (event.type == Nz::WindowEventType_Quit)
                    application.Quit();
            }

            mainWindow.Display();
        }
```

Nous voyons donc notre boucle `while` itérant sur la méthode `Ndk::Application::Run`, cette fonction renvoie `true` tant que l'application est ouverte.

Le corps de notre boucle est alors dédié à la gestion d'événements, nous déclarons un objet `Nz::WindowEvent` qui sera rempli par la méthode `PollEvent` de notre fenêtre, cette dernière allant remplir des informations concernant un événement de la fenêtre l'objet en question (les événements sont envoyés par le système d'exploitation et représentent des mouvements de la souris, des pressions sur le clavier ou encore des événements liés à la fenêtre elle-même).  
Comme `PollEvent` renvoie `true` si un événement a été reçu et copié dans l'objet passé en paramètre, il nous faut lui aussi l'inscrire dans une boucle.  
 
Le corps de cette boucle étant simple à identifier (nous fermons l'application en cas d'événement `Nz::WindowEventType_Quit`, ce qui correspond à un clic sur le bouton de fermeture de la fenêtre), il ne sert à rien de rester dessus.

Ne vous préoccupez pas de la dernière ligne, elle sert à signaler que le rendu est prêt et que nous pouvons échanger les surfaces de rendu (double-buffering), ce n'est pas important.

Si nous exécutons notre application, nous avons désormais une fenêtre restant ouverte suffisamment longtemps pour pouvoir la fermer, ce qui est déjà un grand pas en soi !

```c++
    #include <Nazara/Renderer.hpp>
    #include <NDK/Application.hpp>
    #include <iostream>
    
    int main()
    {
        Ndk::Application application;

        Nz::RenderWindow& mainWindow = application.AddWindow<Nz::RenderWindow>();
        mainWindow.Create(Nz::VideoMode(800, 600, 32), "Test");

        while (application.Run())
        {
            Nz::WindowEvent event;
            while (mainWindow.PollEvent(&event))
            {
                if (event.type == Nz::WindowEventType_Quit)
                    application.Quit();
            }

            mainWindow.Display();
        }

        return EXIT_SUCCESS;
    }
```

![](http://i.snag.gy/cex7x.jpg)

La prochaine étape consiste à afficher quelque chose dans cette fenêtre, et donc à créer une scène.

_Une scène est une représentation logique de ce qui est contenu dans votre programme, Nazara n'a pas la solution de "scène" en soi mais plutôt de "mondes", chaque monde contenant ses entités._

Nous allons donc rajouter un monde à notre programme, rajoutez donc ces deux lignes avant la boucle principale: 
```c++
        Ndk::World& world = application.AddWorld();
        world.GetSystem<Ndk::RenderSystem>().SetGlobalUp(Nz::Vector3f::Down());
```

La première ligne va créer notre monde de la même façon que notre fenêtre, en rendant l'application propriétaire.  
Quant à la seconde ligne, ne vous en préoccupez pas pour le moment, elle est très utile lorsque l'objectif est d'effectuer un rendu 2D car elle inverse le repère Y, mais ce n'est pas utile à savoir pour le moment.

Si vous exécutez de nouveau l'application le seul changement que vous percevrez est que l'intérieur de la fenêtre est devenu noir, signe d'un changement en réalité beaucoup plus profond dans notre application: des systèmes ont été créés et sont maintenant mis à jour à chaque tour de boucle !

_Note: Les systèmes sont un des trois composants majeurs d'un ECS (D'où le nom Entity-Component-System) qui est le système gérant la scène dans le moteur, les systèmes sont responsable de la mise à jour de la scène à chaque image pour un groupe d'entités_

Comme nous n'avons pour le moment aucune entité dans notre monde, rien n'est affiché, cependant le système de rendu (ajouté par défaut lors de la création du monde) va remplir l'image à chaque tour de boucle avec ce qu'il peut afficher: rien du tout.

![](http://i.snag.gy/O32bi.jpg)

La première chose nécessaire dans une scène est un point de vue, autrement dit une caméra, et comme tout est une entité dans un ECS, nous devons créer une première entité !
```c++
Ndk::EntityHandle viewEntity = world.CreateEntity();
```

_Note: Nous récupérons un EntityHandle au lieu d'une référence ou d'un pointeur, la différence est qu'un EntityHandle se met à jour si l'entité bouge de position en mémoire (ce qui peut arriver à la création d'une autre entité) ou si elle est détruite_

Notre entité nouvellement créée ne contient absolument rien, elle est assimilable à un nombre (que vous pouvez récupérer avec `viewEntity->GetId()`) sans autre information, nous devons lui rajouter des **composants** pour stocker des informations et développer une utilité à travers le monde via des **systèmes** chargés de s'occuper des entités possédant certains composants.  
Cette architecture s'appelle un **ECS** (Entity-Component-System), fonctionnant par composition à l'exécution plutôt que par héritage, selon l'approche classique.

La grande majorité des entités que vous allez créer dans n'importe quelle scène de votre application nécessite un NodeComponent, ce composant donne notamment une position dans l'espace à votre entité, ainsi qu'un système permettant l'héritage.

La syntaxe pour ajouter un composant est celle-ci:
```c++
viewEntity->AddComponent<Ndk::NodeComponent>();
```

La fonction renvoie une référence vers le composant nouvellement créé, nous ne l'utiliserons pas ici car nous n'avons rien à configurer au niveau de la position de l'espace de notre caméra dans cet exemple, veuillez cependant prendre note que cette référence n'est pas faite pour être conservée car elle peut être invalidée dès la prochaine mise à jour du monde (pour des raisons techniques, les composants peuvent être amenés à se déplacer en mémoire).  
Si vous désirez garder une référence persistante vers un composant, utilisez la classe `Ndk::NodeComponentHandle` (nom du composant suffixé de "Handle").

Le deuxième et dernier composant que nous ajouterons à cette entité est liée à la fonction que nous souhaitons lui donner, un `CameraComponent`.  
Ce composant est utilisé par le système de rendu (souvenez-vous, le `RenderSystem`) en association avec le `NodeComponent` pour donner toutes les informations utiles à notre rendu.

Ajoutez donc le code suivant:  
```c++
Ndk::CameraComponent& viewer = viewEntity->AddComponent<Ndk::CameraComponent>();
viewer.SetTarget(&mainWindow);
viewer.SetProjectionType(Nz::ProjectionType_Orthogonal);
```

La première ligne va, sans grande surprise, créer et ajouter le composant à notre entité, mais les lignes suivantes sont plus intéressantes:  
`viewer.SetTarget(&mainWindow);` va préciser la cible du rendu, c'est-à-dire l'endroit où sera envoyé le résultat du rendu par la carte graphique, dans notre cas nous désirons afficher le résultat sur notre fenêtre.  

_Note: La différence entre une fenêtre `Window` et `RenderWindow` est que cette dernière peut être utilisée pour afficher le rendu, mais il est également possible d'effectuer du rendu sans l'afficher directement via la classe `RenderTexture`, cela s'appelle le Render-To-Texture, ou RTT, nous verrons cette fonctionnalité plus en détail dans un autre tutoriel.

La troisième et dernière ligne, `viewer.SetProjectionType(Nz::ProjectionType_Orthogonal);`, va spécifier que nous voulons une _projection_ orthogonale (au lieu d'une projection en perspective par défaut), je vous invite à vous renseigner sur les matrices de projection si vous souhaitez plus de détails, sinon souvenez-vous juste qu'il faut le préciser si nous voulons un rendu bi-dimensionnel.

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
        Nz::WindowEvent event;
        while (mainWindow.PollEvent(&event))
        {
            if (event.type == Nz::WindowEventType_Quit)
                application.Quit();
        }

        mainWindow.Display();
    }

    return EXIT_SUCCESS;
}
```

Nous avons presque terminé, maintenant que nous avons de quoi afficher, il ne nous manque que quelque chose à afficher !  
Pour perpétuer la belle tradition des hello worlds, nous allons afficher à l'écran du texte.

Pour se faire, nous aurons besoins de deux nouvelles classes dédiées à la gestion des textes d'un point de vue graphique, rassurez-vous elles sont plutôt simples:
* **Nz::SimpleTextDrawer:** Le dessinateur, c'est cette classe qui est responsable de positionner chaque lettre au bon endroit, de leur appliquer une couleur, une taille, etc.
* **Nz::TextSprite:** Le sprite textuel, c'est lui qui va afficher le texte que nous lui aurons associé, cette classe fait partie du module graphique et nous l’inclurons donc.

_Note: `SimpleTextDrawer` n'est qu'une implémentation d'un TextDrawer, faite pour gérer un texte d'une même police, couleur, taille et style, plus tard nous verrons la classe `RichTextDrawer`, faite pour mélanger plusieurs polices, styles, etc. ensemble._

Rajoutons donc ces deux lignes:  
```c++
    Nz::TextSpriteRef textSprite = Nz::TextSprite::New();
    textSprite->Update(Nz::SimpleTextDrawer::Draw("Hello world !", 72));
```

La première ligne va récupérer une référence (`TextSpriteRef` étant un alias de `ObjectRef<TextSprite>`), un pointeur intelligent à compteur (équivalent au shared_ptr), sur notre objet nouvellement créé.  
La seconde ligne va sans surprise faire appel à notre drawer pour dessiner le texte et recevoir le résultat.

_Note: Un TextDrawer n'a pas besoin de vivre aussi longtemps que le TextSprite, à vrai dire le TextDrawer n'est utilisé par le TextSprite qu'au moment de l'appel à `TextSprite::Update`._

Comme nous avons juste besoin de notre `SimpleTextDrawer` une seule fois, nous pouvons utiliser la méthode statique `Draw` pour récupérer une instance à usage unique, cependant il peut être utile parfois de conserver cette instance (attention que notre TextSprite ne possède que des informations brutes pour la carte graphique, les informations de couleur, de police et même le texte affichés ne peuvent être récupérés qu'au niveau du `TextDrawer`).

Cette méthode statique possède la signature suivante:  
```c++
static SimpleTextDrawer Draw(const String& str, unsigned int characterSize, UInt32 style = TextStyle_Regular, const Color& color = Color::White);
```

Je vous invite donc à changer les paramètres utilisés à votre guise !

Maintenant que nous avons quelque chose à afficher, il nous reste une dernière étape: créer une entité pour afficher notre texte, vous connaissez le début:

```c++
    Ndk::EntityHandle text = world.CreateEntity();
    Ndk::NodeComponent& nodeComponent = text->AddComponent<Ndk::NodeComponent>();
```

Nous gardons une référence sur notre composant, elle nous sera utile pour la suite.

Rajoutons maintenant un composant graphique, c'est-à-dire un `Ndk::GraphicsComponent`, ce composant très simple est un point d'ancrage sur lequel nous pouvons attacher la plupart des choses pouvant être affichées à l'écran, qui font partie de la catégorie des **représentables instanciés** (un même objet pouvant être attachés à un nombre illimité d'entités,  nous verrons tout ceci plus en détail dans un autre tutoriel), dont le `TextSprite` fait partie.

Rajoutez donc ce code:  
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
        Nz::WindowEvent event;
        while (mainWindow.PollEvent(&event))
        {
            if (event.type == Nz::WindowEventType_Quit)
                application.Quit();
        }

        mainWindow.Display();
    }

    return EXIT_SUCCESS;
}
```

![](http://i.snag.gy/21ZM2.jpg)

Enfin quelque chose à l'écran !  
Le point d'origine du texte (et des sprites en général) étant le repère en haut à gauche, notre texte se retrouve collé au coin de la fenêtre, voyons si nous pouvons arranger ça.

Rajoutez ce dernier bout de code avant la boucle:  
```c++
    Nz::Boxf textBox = graphicsComponent.GetBoundingVolume().aabb;
    nodeComponent.SetPosition(mainWindow.GetWidth() / 2 - textBox.width / 2, mainWindow.GetHeight() / 2 - textBox.height / 2);
```

Ce qu'il fait est clair, nous récupérons l'AABB du composant graphique de notre entité, c'est-à-dire la 'boite' qui englobe tout ce que nous affichons, nous nous servons ensuite des dimensions de notre texte et de la fenêtre pour positionner le texte exactement au centre de celle-ci.

![](http://i.snag.gy/8ZzA2.jpg)

Avec notre code final:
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

    Nz::Boxf textBox = graphicsComponent.GetBoundingVolume().aabb;
    nodeComponent.SetPosition(mainWindow.GetWidth() / 2 - textBox.width / 2, mainWindow.GetHeight() / 2 - textBox.height / 2);

    while (application.Run())
    {
        Nz::WindowEvent event;
        while (mainWindow.PollEvent(&event))
        {
            if (event.type == Nz::WindowEventType_Quit)
                application.Quit();
        }

        mainWindow.Display();
    }

    return EXIT_SUCCESS;
}
```

***

## Bonus

Notre fond noir étant un peu triste, voici une ligne vous permettant de changer sa couleur:
```c++
    world.GetSystem<Ndk::RenderSystem>().SetDefaultBackground(Nz::ColorBackground::New(Nz::Color(192, 100, 100)));
```

Je vous invite à expérimenter comme bon vous semble !