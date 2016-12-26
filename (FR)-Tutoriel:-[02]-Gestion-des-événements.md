## Tutoriel 02 - Gérer les événements
Prérequis:

1. Tutoriel 01 - Hello World

Ce tutoriel vous expliquera comment gérer les événements d'une fenêtre ouverte avec Nazara à l'aide notamment du système de signaux du moteur.

Tout d'abord, que sont les événements dont on parle ?  
Il faut savoir que votre système d'exploitation (Windows, Linux, Android, etc.) communique avec votre application à l'aide de messages qu'il envoie aux fenêtres que vous avez créé, pour indiquer par exemple que la fenêtre a changé de taille, que la souris s'est déplacée, ou encore qu'une touche du clavier a été pressée.

Ce sont donc les fenêtres qui reçoivent ces événements et non directement votre application (une même application peut créer plusieurs fenêtres), et les événements doivent donc être gérés à ce niveau.

Retour sur le moteur, les fenêtres sont symbolisées par la classe `Nz::Window` et ses classes filles (dont `Nz::RenderWindow`), nous partirons donc sur un code très simple pour illustrer le fenêtrage:

```cpp
#include <Nazara/Graphics.hpp>
#include <Nazara/Renderer.hpp>
#include <Nazara/Utility.hpp>
#include <NDK/Application.hpp>
#include <NDK/Components.hpp>
#include <NDK/Systems.hpp>
#include <NDK/World.hpp>
#include <iostream>

int main(int argc, char* argv[])
{
	Ndk::Application application(argc, argv);

	Nz::RenderWindow& mainWindow = application.AddWindow<Nz::RenderWindow>();
	mainWindow.Create(Nz::VideoMode(800, 600, 32), "Test");


	Ndk::World& world = application.AddWorld();
	world.GetSystem<Ndk::RenderSystem>().SetGlobalUp(Nz::Vector3f::Down());
	world.GetSystem<Ndk::RenderSystem>().SetDefaultBackground(Nz::ColorBackground::New(Nz::Color(117, 122, 214)));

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

Si vous avez suivi le tutoriel précédent, ce code ne vous est pas étranger et est constituée de quatre parties:
1. L'initialisation du moteur et la création de notre fenêtre.
2. La création d'un monde paramétré pour le rendu 2D.
3. La création d'une entité pour la caméra redirigeant le rendu vers la fenêtre.
4. Notre boucle principale, maintenant l'application ouverte et actualisant la fenêtre.

Bien que nous n'ayons ici aucune gestion des événements apparente, le moteur en effectue pourtant derrière: si vous cliquez sur la traditionnelle croix rouge de fermeture de la fenêtre, celle-ci se ferme. Cela peut sembler anodin mais pourtant ce qu'il s'est passé derrière est que le moteur a reçu un événement demandant la fermeture de la fenêtre de la part du système et a fermé celle-ci.

Rajoutez maintenant la ligne suivante après la création de la fenêtre 
 ```cpp
mainWindow.EnableCloseOnQuit(false);
```

Compilez et testez: la fenêtre refuse maintenant de se fermer.

Le système d'exploitation envoie toujours un événement de fermeture à notre fenêtre que nous décidons d'ignorer, purement et simplement.

![](http://i0.kym-cdn.com/photos/images/masonry/000/372/558/3b2.jpg)

