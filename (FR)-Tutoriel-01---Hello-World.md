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
    }
```

Nous voyons donc notre boucle `while` itérant sur la méthode `Ndk::Application::Run`, cette fonction renvoie `true` tant que l'application est ouverte.

Le corps de notre boucle est alors dédié à la gestion d'événements, nous déclarons un objet `Nz::WindowEvent` qui sera rempli par la méthode `PollEvent` de notre fenêtre, cette dernière allant remplir des informations concernant un événement de la fenêtre l'objet en question (les événements sont envoyés par le système d'exploitation et représentent des mouvements de la souris, des pressions sur le clavier ou encore des événements liés à la fenêtre elle-même).  
Comme `PollEvent` renvoie `true` si un événement a été reçu et copié dans l'objet passé en paramètre, il nous faut lui aussi l'inscrire dans une boucle.  
 
Le corps de cette boucle étant simple à identifier (nous fermons l'application en cas d'événement `Nz::WindowEventType_Quit`, ce qui correspond à un clic sur le bouton de fermeture de la fenêtre), il ne sert à rien de rester dessus.

Si nous exécutons notre application, nous avons désormais une fenêtre restant ouverte suffisamment longtemps pour pouvoir la fermer, ce qui est déjà un grand pas en soi !