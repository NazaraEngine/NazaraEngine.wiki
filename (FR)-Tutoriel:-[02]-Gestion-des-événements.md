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

Si vous avez suivi le tutoriel précédent, ce code ne vous est pas étranger et est constitué de quatre parties:
1. L'initialisation du moteur et la création de notre fenêtre.
2. La création d'un monde paramétré pour le rendu 2D.
3. La création d'une entité pour la caméra redirigeant le rendu vers la fenêtre.
4. Notre boucle principale, maintenant l'application ouverte et actualisant la fenêtre.

Bien que nous n'ayons ici aucune gestion des événements apparentes, le moteur en effectue pourtant derrière: si vous cliquez sur la traditionnelle croix rouge de fermeture de la fenêtre, celle-ci se ferme. Cela peut sembler anodin mais pourtant ce qu'il s'est passé derrière est que le moteur a reçu un événement demandant la fermeture de la fenêtre de la part du système et a fermé celle-ci.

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
* **OnKeyReleased:** Déclenché lorsqu'une touche est relâchée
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
		if (Nz::Keyboard::IsKeyPressed(Nz::Keyboard::Scancode::Escape))
                        Ndk::Application::Instance()->Quit(); // Cette ligne casse la boucle Run() de l'application
	});
```

Lancez votre programme, appuyez sur des touches de votre clavier au hasard (en ayant le focus de la fenêtre), et profitez.

![Le résultat en images](https://i.snag.gy/zdAsye.jpg)

Ce qu'il se passe est assez clair: à chaque fois que nous allons appuyer sur une touche de notre clavier, un événement **OnKeyPressed** sera généré et notre fonction y étant attachée, elle sera appelée, affichant alors le nom de la touche pressée (notez que le retour de la fonction `Nz::Keyboard::GetKeyName` dépend de la plateforme et ne sera pas le même partout).

Mais au fait, comment fonctionnent-ils ces signaux ?

### Rapide tour d'horizon des signaux

Un signal est un événement auquel un acteur externe vient se rattacher, afin d'être notifié par le déclenchement du signal, passant par la même occasion un ensemble d'événements, dans le cas précis les événements de fenêtrage.

En terme de code, ça se résume à ceci:
```cpp
#include <Nazara/Core/Signal.hpp>
#include <iostream>

void callback(int a)
{
    std::cout << "Callback called with " << a << std::endl;
}

int main()
{
    Nz::Signal<int> sign;    //< Les types indiqués en template sont les paramètres des fonctions callbacks
    sign.Connect(&callback); //< renvoie un objet représentant la connexion signal-fonction

    sign(42); //< La fonction est appelée.
}
```

Voici donc une utilisation de base des signaux intégrés au moteur: nous déclarons un signal avec un nombre et type précis de paramètres (vous pouvez en avoir autant que vous désirez), nous y connectons notre fonction de retour (*callback*) et déclenchons le signal avec certains arguments.

La fonction membre **Connect** renvoie un objet léger représentant la connexion entre le signal et le callback, vous permettant de le déconnecter à n'importe quel moment (oui, même durant un callback !).

```cpp
#include <Nazara/Core/Signal.hpp>
#include <iostream>
 
void test(int a)
{
    std::cout << "test(" << a << ")" << std::endl;
}
 
class A
{
    public:
        void test(int a)
        {
            std::cout << "A::test(" << a << ")" << std::endl;
        }
};
 
int main()
{
    Nz::Signal<int> sign;
 
    auto connection = sign.Connect(test);
    Nz::Signal<int>::Connection connection2(connection); //< Les connexions peuvent être copiées sans problème
 
    A instance;
    auto connection3 = sign.Connect(instance, &A::test); //< Nous pouvons aussi connecter une fonction membre
 
    sign(42); //< Les deux fonctions sont appelées
 
    std::cout << connection2.IsConnected() << std::endl; // 1
    connection.Disconnect();
    std::cout << connection2.IsConnected() << std::endl; // 0, la déconnexion est répercutée même en utilisant un autre objet
 
    sign(666); //< Appel de la fonction membre uniquement
 
    connection3.Disconnect();
 
    sign(0); // Rien ne se passe
}
```

Il me reste à vous parler d'une dernière notion assez importante liée aux signaux: les slots.  
Si vous avez déjà utilisé Qt ce mot peut vous paraître familier; dans Qt un slot n'est ni plus ni moins qu'un callback, Nazara n'utilise pas ce terme dans ce sens-là:
**Dans Nazara, un slot est un objet propriétaire d'une connexion unique entre un signal et son callback**

Ce que ça signifie, c'est qu'un slot vous garanti deux choses, la première c'est qu'une seule connexion tout au plus peut exister pour ce slot, la seconde c'est que la destruction du slot entraînera la destruction de la connexion.  
Cette dernière notion est la plus importante, imaginez-vous connecter l'EventHandler vu plus haut avec un objet de votre programme par l'intermédiaire d'un signal. Que se passera-t-il lorsque votre objet sera détruit et qu'un événement sera déclenché ?  
![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/79/Operation_Upshot-Knothole_-_Badger_001.jpg/250px-Operation_Upshot-Knothole_-_Badger_001.jpg)

Effectivement, le signal de l'EventHandle essayerait alors d'appeler la méthode d'un objet n'existant plus, et ça n'est pas très marrant à débugger.

Associer au plus tôt notre connexion à un slot nous permet d'éviter ces ennuis :)

*Petite remarque, le même problème peut se produire en cas d'utilisation de la sémantique de mouvement: l'objet changeant d'adresse. C'est à vous de le gérer explicitement dans le constructeur et l'assignateur par mouvement en déconnectant manuellement le slot et en le reconnectant à la bonne adresse.*

Pour déclarer un slot, il est vivement recommandé de passer par la macro `NazaraSlot` prenant ces paramètres:
`NazaraSlot(TargetClass, TargetSignal, SlotName);`

TargetClass dans le cas plus haut serait EventHandler, TargetSignal est le nom du signal en question (OnKeyEntered par exemple) et SlotName est le nom que vous désirez donner à l'objet slot, nommez-le comme bon vous semble.

```cpp
class SignalTest
{
    public:
        // Désactivons la sémantique de mouvement pour ne pas compliquer l'exemple
        SignalTest(SignalTest&&) = delete;
        SignalTest& operator=(SignalTest&&) = delete;

        void Connect(Nz::EventHandler& eventHandler)
        {
             m_onTextEnteredSlot.Connect(eventHandler.OnTextEntered, this, &SignalTest::Callback);
        }

    private:
        void Callback(const Nz::EventHandler* /*eventHandler*/, const Nz::WindowEvent::TextEvent& /*event*/)
        {
            // faites ce que vous voulez ici
        }

        NazaraSlot(Nz::EventHandler, OnTextEntered, m_onTextEnteredSlot);
}
```

Et nous voici avec un callback parfaitement sûr, dont la connexion sera rompue automatiquement à la destruction de l'objet !

Quelques petites remarques sur les signaux pour terminer:  
- La macro `NazaraSlot` est faite pour fonctionner uniquement avec un signal émetteur définit par `NazaraSignal`, que je vous recommande pour définir vos propres signaux au niveau de classes (si votre utilisation sort de ce cadre, jetez un coup d'œil à la classe `Nz::Signal<>::ConnectionGuard` qui est à la base des slots).
- L'ordre d'exécution des signaux n'a aucune garantie d'être le même que l'ordre de connexion, veillez à ne pas baser la logique de votre programme là-dessus.
- Beaucoup de classes du moteur définissent un ensemble de signaux que vous êtes libres d'utiliser, explorez les headers pour les trouver (ils sont tous situés à la fin de la partie publique de la classe).

### Conclusion

Pfiou, voilà un gros morceau de passé, désolé pour ceux qui ont manqué de décrocher mais il fallait que je parle tôt des signaux car ils sont à la base de nombreux systèmes du moteur (dont justement les événéments).

Ne vous inquiétez pas, la prochaine partie devrait être plus simple et introduire moins de notions abstraites. :) 