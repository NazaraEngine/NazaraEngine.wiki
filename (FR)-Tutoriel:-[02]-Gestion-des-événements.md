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
![_What you're saying Windows? Can't hear you._](http://i0.kym-cdn.com/photos/images/original/000/368/968/658.jpg)

Nous allons donc maintenant nous intéresser à la gestion des événements, et pour ce faire nous allons nous intéresser à la classe `Nz::EventHandler`, pas besoin de l'inclure car elle l'est déjà par le header de la classe `Nz::Window` :)

Cette classe est instanciée et détenue par la fenêtre, son rôle est de réceptionner les événements de cette dernière et de les notifier, autrement dit déclencher les signaux associés aux événements.

Voici la liste des événements qu'il est possible d'intercepter:
* **OnGainedFocus:** Déclenché lorsque la fenêtre gagne le focus (lorsqu'elle devient l'application active)
* **OnLostFocus:** Déclenché lorsque la fenêtre perd le focus (qu'une autre application devient l'application active)
* **OnKeyPressed:** Déclenché lors de l'appui d'une touche (la fenêtre doit avoir le focus pour déclencher cet événement)
* **OnKeyReleased:** Déclenché lorsqu'une touche est relâchée (de même
* **OnMouseButtonPressed:** Déclenché lorsqu'un bouton de la souris est cliqué (de même, la fenêtre doit avoir le focus)
* **OnMouseButtonReleased:** Déclenché lorsqu'un bouton de la souris est relâché
* **OnMouseButtonDoubleClicked:** Déclenché lorsqu'un bouton de la souris est cliqué rapidement deux fois (des événements Pressed/Released sont quand même déclenchés).
* **OnMouseEntered:** Appelé lorsque la souris rentre dans la zone d'affichage de la fenêtre depuis l'extérieur (nécessite le focus).
* **OnMouseLeft:** Appelé lorsque la souris sort de la zone d'affichage de la fenêtre.
* **OnMouseMoved:** Appelé lorsque la souris effectue un déplacement à l'intérieur de la zone d'affichage de la fenêtre.
* **OnMouseWheelMoved:** Appelé lorsque la molette de la souris est tournée lorsque la souris survole la zone d'affichage de la fenêtre.
* **OnMoved:** Appelé lorsque la fenêtre est déplacée sur l'écran.
* **OnQuit:** Appelé lorsqu'une demande de fermeture est envoyée à la fenêtre (peut venir d'un clic sur le bouton de fermeture, du système d'exploitation à l'extinction, ...)
* **OnResized:** Appelé lorsque la fenêtre change de taille.
* **OnTextEntered:** Appelé en même temps que l'appui sur une touche (sauf touche ne produisant aucun texte), permet de récupérer le "texte" produit par cette touche (filtré par le système).

Chaque événement donne accès à des informations différentes relatives à son contexte, par exemple l'événement "OnKeyPressed" donne accès à la touche pressée, mais aussi à quelques informations (est-ce que l'événement est issu d'une répétition de touche, est-ce que la touche système était enfoncé à ce moment, etc.).

Mais trêve de théorie, passons à la pratique !

Avant toute chose, il nous faut récupérer l'objet EventHandler associé à la fenêtre:

```cpp
	Nz::EventHandler& eventHandler = mainWindow.GetEventHandler();
```

Faites attention à cet objet, car sa durée de vie est très fortement liée à celle de la fenêtre.  
(Petite précision: il n'est pas nécessaire que la fenêtre soit créée pour pouvoir récupérer cet objet, mais aucun événement ne sera transmis tant que ce ne sera pas le cas).

Nous allons maintenant nous attacher à l'événement **OnKeyPressed** à l'aide d'une lambda:
```cpp
	eventHandler.OnKeyPressed.Connect([] (const Nz::EventHandler*, const Nz::WindowEvent::KeyEvent& e)
	{
		std::cout << Nz::Keyboard::GetKeyName(e.code) << std::endl;

		// Profitons-en aussi pour nous donner un moyen de quitter le programme
		if (e.code == Nz::Keyboard::Escape)
			Ndk::Application::Instance()->Quit(); // Cette ligne casse la boucle Run() de l'application
	});
```

Lancez votre programme, appuyez sur des touches de votre clavier au hasard (en ayant le focus de la fenêtre), et profitez.

![Le résultat en images](https://i.snag.gy/zdAsye.jpg)

Ce qu'il se passe est assez clair: à chaque fois que nous allons appuyer sur une touche de notre clavier, un événement **OnKeyPressed** sera généré et notre fonction y étant attachée, elle sera appelée, affichant alors le nom de la touche pressée (notez que le retour de la fonction `Nz::Keyboard::GetKeyName` dépend de la plateforme et ne sera pas le même partout).

Mais au fait, comment fonctionnent-ils ces signaux ?

Un signal est un événement auquel un acteur externe vient se rattacher, afin d'être notifié par le déclenchement du signal, passant par la même occasion un ensemble d'événements, dans le cas précis les événements de fenêtrage.



<rapide tour d'horizon des signaux, slots>