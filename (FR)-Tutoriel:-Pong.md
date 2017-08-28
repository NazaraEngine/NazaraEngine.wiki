# Introduction

Dans ce tutoriel, nous verrons comment réaliser un simple pong. Nous procéderons par étape et tenterons d'expliquer au mieux l'évolution de ce mini projet. Nous commencerons par définir le projet, à synthétiser son concept. Nous continuerons par définir les bases communes à la majorité des applications pour utiliser le moteur. Ensuite, nous rajouterons la notion d'état et montrerons rapidement comment afficher des objets. Naturellement, les notions liées à la physique suivront et nous terminerons par aborder brièvement la partie relative au contrôle.

## Rationalisation

Pong est l'un des premiers jeux vidéo d'arcade, il a été créé par la société Atari et conçu par Nolan Bushnell & Allan Alcorn. Il est inspiré par le tennis de table et relève de règles somme toute sommaire: deux adversaires s'opposent en manipulant chacun une raquette et en tentant de garder la balle sur la zone de jeu.

Quels sont les éléments cruciaux de ce petit jeu ? On peut penser à plusieurs éléments:
- Une fenêtre qui représente la zone de jeu
- Une balle
- Des raquettes
- Des contrôles pour déplacer ces raquettes

## Mise en place

Je vous invite à lire le tutoriel relatif à l'[introduction](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel:-%5B00%5D-Introduction) pour avoir quelques notions de bases sur le moteur.

La première étape consiste à mettre en place les bases. Nous commencerons par créer un nouveau dossier dénommé, de manière très très surprenante, "Pong" dans le dossier "examples" et effectuerons un copier-coller du "build.lua" de Tut02. Ensuite, nous n'aurons plus qu'à modifier le nom du dit projet et rajouter nos éventuels ".cpp" dans ce fichier de configuration.

Ensuite, créons un fichier "main.cpp" qui contiendra le minimum nécessaire pour notre application. En l'état, nous aurons une [application](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/SDK/include/NDK/Application.hpp) qui propose une simplification de certains points liés à la gestion du moteur. Une [fenêtre](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/include/Nazara/Renderer/RenderWindow.hpp) pour afficher nos éléments. Un [monde](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/SDK/include/NDK/World.hpp) qui contiendra nos entités (la balle et les deux raquettes, ...) et qui propose un paradigme lié aux systèmes à composantes d'entités, très utile dans la conception et la réalisation de jeux vidéo. Ainsi qu'une [caméra](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/SDK/include/NDK/Components/CameraComponent.hpp) pour filmer nos éléments.

```cpp
#include <NDK/Application.hpp>
#include <NDK/Components.hpp>
#include <Nazara/Renderer/RenderWindow.hpp>

int main()
{
	Ndk::Application app;

	// We add a window to our application
	Nz::RenderWindow& window = app.AddWindow<Nz::RenderWindow>();
	// It will be (800, 600) pixels with 32 bit depth (full color)
	if (!window.Create(Nz::VideoMode(800, 600, 32), "Pong"))
	{
		NazaraError("Failed to create window. See NazaraLog.log for further informations");
		return EXIT_FAILURE;
	}
	// We limit ourselves to the vertical sync to avoid overconsume cpu
	window.EnableVerticalSync(true);

	// We add the world which will handle the entities
	Ndk::World& world = app.AddWorld();
	// To render in 2D mode
	world.GetSystem<Ndk::RenderSystem>().SetGlobalUp(Nz::Vector3f::Down());

	// We create our 2D camera which will render in our window
	Ndk::EntityHandle camera(world.CreateEntity());
	// We need to add a position to the entity
	camera->AddComponent<Ndk::NodeComponent>();
	// And, of course, say that it is a special entity to film
	Ndk::CameraComponent& CameraComponent = camera->AddComponent<Ndk::CameraComponent>();
	CameraComponent.SetProjectionType(Nz::ProjectionType_Orthogonal); // 2D view (by default 3D)
	CameraComponent.SetTarget(&window); // We say to broadcast what we film to that window

	// We make it run
	while (app.Run())
	{
		// We update the window
		window.Display();
	}

	return EXIT_SUCCESS;
}
```

Après avoir compilé ce code, vous devriez voir apparaître une fenêtre toute noire que vous pourrez juste fermer. Rien d'extraordinaire pour le moment ! Si cette partie demeure obscure, le [Hello World!](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel:-%5B01%5D-Hello-World) aborde de manière plus approfondie cette partie.

## Une question d'état

Il est rare qu'un jeu ne soit composé que d'un seul état. On a souvent une bande annonce de la part des éditeurs, des menus, des cinématiques, ... Toutes ces choses représentent un état dans lequel notre jeu se situe et qui implique des règles intrinsèques. Pour de plus amples informations, vous pouvez consulter le tutoriel sur les [états](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel-:-Les-states).

Ici, nous allons juste avoir besoin d'un seul état: "GameState" qui représentera notre pong. On peut donc remplacer notre boucle principale par ceci:

```cpp
	// We add our state machine with the newly created GameState
	Ndk::StateMachine fsm(std::make_shared<GameState>(world, window));

	// We make it run
	while (app.Run())
	{
		// We update the state machine which will ensure that our states are updated
		if (!fsm.Update(app.GetUpdateTime()))
		{
			NazaraError("Failed to update state machine.");
			return EXIT_FAILURE;
		}

		window.Display();
	}
```

Maintenant, demandons-nous ce que contiendra cet état. Le plus logique serait cette balle ainsi que les deux raquettes mais, prévoyons tout de même de garder la taille de la fenêtre afin de savoir où placer nos éléments:

```cpp
#pragma once

#ifndef NAZARA_EXAMPLES_DEMOPONG_GAMESTATE_HPP
#define NAZARA_EXAMPLES_DEMOPONG_GAMESTATE_HPP

#include <NDK/Entity.hpp>
#include <NDK/State.hpp>
#include <NDK/StateMachine.hpp>
#include <NDK/World.hpp>
#include <Nazara/Math/Vector2.hpp>
#include <Nazara/Renderer/RenderWindow.hpp>

class GameState : public Ndk::State
{
	public:
		GameState(Ndk::World& world, Nz::RenderWindow& window);

		void Enter(Ndk::StateMachine& fsm) override;

		void Leave(Ndk::StateMachine& fsm) override;

		bool Update(Ndk::StateMachine& fsm, float elapsedTime) override;

	private:
		// Helper function to create our different entities
		Ndk::EntityHandle CreateEntity(Ndk::World& world, const Nz::Vector2f& position, const Nz::String& imageName);

		Ndk::EntityHandle m_ball;
		Ndk::EntityHandle m_leftPad;
		Ndk::EntityHandle m_rightPad;
		const Nz::Vector2f m_windowSize;
};

#endif // NAZARA_EXAMPLES_DEMOPONG_GAMESTATE_HPP
```

La définition de cette classe est un peu plus technique, nous donnerons le code en expliquant les passages:

```cpp
#include "GameState.hpp"

#include <NDK/Components.hpp>
#include <Nazara/Graphics/Sprite.hpp>

// It is not a good practice to do that but it is intended to be simple
const Nz::Vector2f PAD_SIZE = Nz::Vector2f(10.f, 40.f);
const Nz::Vector2f BALL_SIZE = Nz::Vector2f(10.f, 10.f);

GameState::GameState(Ndk::World& world, Nz::RenderWindow& window) :
State(),
m_windowSize(window.GetSize())
{
	// We create our entities at their respective positions, ball is centered and pads are set to left and right
	m_ball = CreateEntity(world, m_windowSize / 2.f - BALL_SIZE / 2.f, "Ball");
	m_leftPad = CreateEntity(world, Nz::Vector2f(0.f, m_windowSize.y / 2.f - PAD_SIZE.y / 2.f), "Pad");
	m_rightPad = CreateEntity(world, Nz::Vector2f(m_windowSize.x - PAD_SIZE.x, m_windowSize.y / 2.f - PAD_SIZE.y / 2.f), "Pad");
}

void GameState::Enter(Ndk::StateMachine& fsm)
{
}

void GameState::Leave(Ndk::StateMachine& fsm)
{
}

bool GameState::Update(Ndk::StateMachine& fsm, float elapsedTime)
{
	return true;
}

Ndk::EntityHandle GameState::CreateEntity(Ndk::World& world, const Nz::Vector2f& position, const Nz::String& name)
{
	// We create a new entity
	Ndk::EntityHandle entity = world.CreateEntity();
	// We set the position (which is part of the node component, like the rotation or the scale)
	Ndk::NodeComponent& nodeComponent = entity->AddComponent<Ndk::NodeComponent>();
	nodeComponent.SetPosition(position);

	// We want to represent our entity
	Ndk::GraphicsComponent& graphicsComponent = entity->AddComponent<Ndk::GraphicsComponent>();
	// So we create a sprite, which is a simple 2D element (like a rectangle)
	Nz::SpriteRef sprite = Nz::Sprite::New();
	if (name == "Pad")
	{
		sprite->SetSize(PAD_SIZE);
		sprite->SetColor(Nz::Color::White);
	}
	else
	{
		sprite->SetSize(BALL_SIZE);
		sprite->SetColor(Nz::Color::Red);
	}
	// Now we attach the sprite on the entity such that our ball is red and our pads are white
	graphicsComponent.Attach(sprite);
	return entity;
}
```

Vous devriez être en mesure de voir une fenêtre noire sur laquelle se trouve une balle rouge au centre et les deux raquettes sur les côtés. N'oubliez pas de mettre à jour le fichier de configuration "build.lua" afin d'y inclure cette partie de code avant de recompiler !

## Physique

Pour le moment, rien ne bouge, c'est un peu triste. Nous allons tout d'abord modifier la création de nos entités afin d'y inclure cette notion. Il faut d'abord se donner des identifiants pour chaque catégorie d'entités (balle, raquette et bord), afin de les traiter d'un même lot d'un point de vue physique, et que l'on nommera "X_COLLISION_ID" et qui auront pour valeur un entier (choisi au hasard). Brièvement, il suffit de rajouter deux composantes à notre entité afin d'y inclure les notions de physiques ([CollisionComponent2D](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/SDK/include/NDK/Components/CollisionComponent2D.hpp) pour la partie statique et [PhysicsComponent2D](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/SDK/include/NDK/Components/PhysicsComponent2D.hpp) pour celle dynamique). 

```cpp
Ndk::EntityHandle GameState::CreateBaseEntity(Ndk::World& world, const Nz::Vector2f& position)
{
	Ndk::EntityHandle entity = world.CreateEntity();
	Ndk::NodeComponent& nodeComponent = entity->AddComponent<Ndk::NodeComponent>();
	nodeComponent.SetPosition(position);
	return entity;
}

Ndk::EntityHandle GameState::CreateEntity(Ndk::World& world, const Nz::Vector2f& position, const Nz::String& name)
{
	Ndk::EntityHandle entity = CreateBaseEntity(world, position);

	Ndk::GraphicsComponent& graphicsComponent = entity->AddComponent<Ndk::GraphicsComponent>();
	Nz::SpriteRef sprite = Nz::Sprite::New();
	// We define a collision box for our entities
	Nz::BoxCollider2DRef collision = Nz::BoxCollider2D::New(Nz::Vector2f::Zero());
	if (name == "Pad")
	{
		sprite->SetSize(PAD_SIZE);
		sprite->SetColor(Nz::Color::White);
		// We set it to the good size and put the corresponding "collision id"
		collision = Nz::BoxCollider2D::New(Nz::Rectf(Nz::Vector2f::Zero(), PAD_SIZE));
		collision->SetCollisionId(PAD_COLLISION_ID);
	}
	else
	{
		sprite->SetSize(BALL_SIZE);
		sprite->SetColor(Nz::Color::Red);
		// Same here
		collision = Nz::BoxCollider2D::New(Nz::Rectf(Nz::Vector2f::Zero(), BALL_SIZE));
		collision->SetCollisionId(BALL_COLLISION_ID);
	}
	graphicsComponent.Attach(sprite);

	// We add the component of collision, which represents something immobile but which interacts in the world
	// Typically, the ground, the walls, or the things like that
	entity->AddComponent<Ndk::CollisionComponent2D>(collision);
	// But we also add a component of physics, which implies that it will not be immobile during the whole time
	entity->AddComponent<Ndk::PhysicsComponent2D>();
	return entity;
}
```

Il va également être utile de définir une petite fonction pour remettre la balle en position lorsqu'elle quitte le terrain et qui sera également appellée au début, afin de lancer le jeu. Elle s'occupe également de donner une direction initiale à la balle lors de la remise en jeu.

```cpp
// Called from constructor
void GameState::ResetBall()
{
	Ndk::PhysicsComponent2D& physicsComponent2D = m_ball->GetComponent<Ndk::PhysicsComponent2D>();
	physicsComponent2D.SetPosition(m_windowSize / 2.f - BALL_SIZE / 2.f);
	// This is not a good practice to use "std::rand()"
	bool leftOrRight = std::rand() % 2;
	// We make our ball go between an angle of -45° to +45° or 135° to 225°
	float angle = std::rand() % 90 - 45.f;
	if (leftOrRight)
		angle += 180.f;
	physicsComponent2D.SetVelocity(100.f * Nz::Vector2f(std::cos(Nz::FromDegrees(angle)), -std::sin(Nz::FromDegrees(angle))));
}
```

Tout ceci est très bien, mais il ne faudrait pas oublier de définir les limites de notre terrain. Pour cela, nous allons définir quatre entités, deux définissant les murs en haut et en bas et qui ne font rien de particulier, et deux pour ceux à gauche et à droite qui vont signaler une sortie du terrain.

```cpp
// Called from constructor
void GameState::AddBorders(Ndk::World& world)
{
	const float borderSize = 100.f;
	// Horizontal borders are straightforward
	Ndk::EntityHandle upperBord = CreateBaseEntity(world, Nz::Vector2f(0.f, -borderSize));
	Ndk::EntityHandle lowerBord = CreateBaseEntity(world, Nz::Vector2f(0.f, m_windowSize.y));
	Nz::BoxCollider2DRef horizontalBorder = Nz::BoxCollider2D::New(Nz::Rectf(0.f, 0.f, m_windowSize.x, borderSize));
	upperBord->AddComponent<Ndk::CollisionComponent2D>(horizontalBorder);
	lowerBord->AddComponent<Ndk::CollisionComponent2D>(horizontalBorder);

	// Vertical borders will be bound ball reset and later to score
	Ndk::EntityHandle leftBord = CreateBaseEntity(world, Nz::Vector2f(-borderSize, 0.f));
	Ndk::EntityHandle rightBord = CreateBaseEntity(world, Nz::Vector2f(m_windowSize.x, 0.f));
	Nz::BoxCollider2DRef verticalBorder = Nz::BoxCollider2D::New(Nz::Rectf(0, 0.f, borderSize, m_windowSize.y));
	// Do not forget to define that it a special kind of physical object
	verticalBorder->SetCollisionId(BORDER_COLLISION_ID);
	leftBord->AddComponent<Ndk::CollisionComponent2D>(verticalBorder);
	rightBord->AddComponent<Ndk::CollisionComponent2D>(verticalBorder);
}
```

Maintenant que nous avons tous nos éléments en place, il suffit de relier une collision entre notre balle et les bords de but à la fonction pour réinitialiser la balle. Ainsi que de faire rebondir la balle lorsqu'elle rencontre une des raquettes.

```cpp
// Called from constructor
void GameState::AddCallbacks(Ndk::World& world)
{
	Ndk::PhysicsSystem2D& physicsSystem2D = world.GetSystem<Ndk::PhysicsSystem2D>();
	Nz::PhysWorld2D& physWorld = physicsSystem2D.GetWorld();

	// We add a callback to the physical motor between the ball and the borders
	Nz::PhysWorld2D::Callback callbackBallBorder;
	// When collision is done, we reset the ball
	callbackBallBorder.postSolveCallback = [this](Nz::PhysWorld2D& w, Nz::RigidBody2D& ball, Nz::RigidBody2D& border, void* userdata) -> void {
		ResetBall();
	};
	physWorld.RegisterCallbacks(BALL_COLLISION_ID, BORDER_COLLISION_ID, callbackBallBorder);

	static Nz::Vector2f originalVelocity;

	// We add another callback to make bounce the ball on the pad
	Nz::PhysWorld2D::Callback callbackBallPad;
	callbackBallPad.preSolveCallback = [](Nz::PhysWorld2D& w, Nz::RigidBody2D& ball, Nz::RigidBody2D& pad, void* userdata) -> bool {
		originalVelocity = ball.GetVelocity();
		return true;
	};
	callbackBallPad.postSolveCallback = [](Nz::PhysWorld2D& w, Nz::RigidBody2D& ball, Nz::RigidBody2D& pad, void* userdata) -> void {
		Nz::Vector2f resultingVelocity = originalVelocity;
		if (ball.GetPosition().x < pad.GetPosition().x)
			resultingVelocity.x = -resultingVelocity.x;
		else
			resultingVelocity.x = resultingVelocity.x;
		ball.SetVelocity(resultingVelocity);
	};
	physWorld.RegisterCallbacks(BALL_COLLISION_ID, PAD_COLLISION_ID, callbackBallPad);
}
```

## Contrôle

Tout fonctionne pour le moment, mais ce n'est toujours pas un jeu. En effet, on ne peut tout simplement pas y jouer puisque nous ne pouvons contrôler les raquettes ! Pour remédier à ce problème, rien de plus simple. Il suffit de relier les pressions des touches à un déplacement en les récupérant directement depuis la fenêtre par le biais de l'[EventHandler](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/include/Nazara/Utility/EventHandler.hpp). Deux manières sont possibles pour récupérer les interactions de l'utilisateur: soit [directement](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel-:-les-d%C3%A9placements-au-clavier-%5B2D%5D) soit de manière plus avancée par l'[EventHandler](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel:-%5B02%5D-Gestion-des-%C3%A9v%C3%A9nements). Ici, nous privilégions la seconde approche qui propose davantage de fonctionnalités.

```cpp
// Called from constructor
void GameState::AddKeyboard(Nz::RenderWindow& window)
{
	Nz::EventHandler& eventHandler = window.GetEventHandler();
	eventHandler.OnKeyPressed.Connect([this](const Nz::EventHandler*, const Nz::WindowEvent::KeyEvent& e)
	{
		Ndk::PhysicsComponent2D& rightPad= m_rightPad->GetComponent<Ndk::PhysicsComponent2D>();
		float velocity = 100.f;
		// Player one got Up and Down keys
		if (e.code == Nz::Keyboard::Up)
			rightPad.SetVelocity(Nz::Vector2f(0.f, -velocity));
		else if (e.code == Nz::Keyboard::Down)
			rightPad.SetVelocity(Nz::Vector2f(0.f, velocity));

		// Player two got Z and S keys
		Ndk::PhysicsComponent2D& leftPad = m_leftPad->GetComponent<Ndk::PhysicsComponent2D>();
		if (e.code == Nz::Keyboard::Z)
			leftPad.SetVelocity(Nz::Vector2f(0.f, -velocity));
		else if (e.code == Nz::Keyboard::S)
			leftPad.SetVelocity(Nz::Vector2f(0.f, velocity));
	});
}
```

Voilà, vous devriez être en mesure de jouer à ce magnifique jeu !