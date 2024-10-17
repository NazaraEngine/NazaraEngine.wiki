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
#include <Nazara/Core.hpp>
#include <Nazara/Graphics.hpp>
#include <Nazara/Platform/WindowingAppComponent.hpp>
#include <Nazara/Renderer.hpp>
#include "State/GameState.hpp"

int main()
{
	Nz::Application<Nz::Graphics> app;

	// We add a window to our application
	auto& windowing = app.AddComponent<Nz::WindowingAppComponent>();
	// It will be (1280, 720) pixels with
	Nz::Window& mainWindow = windowing.CreateWindow(Nz::VideoMode(1280, 720), "Pong");

	// We add an ecs which will handle the entities
	auto& ecs = app.AddComponent<Nz::EntitySystemAppComponent>();
	// We add the world which will handle the entities
	auto& world = ecs.AddWorld<Nz::EnttWorld>();

	// We add a velocity system which will be usefull later
	auto& velocitySystem = world.AddSystem<Nz::VelocitySystem>();

	// We add a render system which will render our entities
	auto& renderSystem = world.AddSystem<Nz::RenderSystem>();
	Nz::WindowSwapchain& windowSwapchain = renderSystem.CreateSwapchain(mainWindow);

	// We create our 2D camera which will render in our window
	entt::handle cameraEntity = world.CreateEntity();
	{
		cameraEntity.emplace<Nz::NodeComponent>();
		// And, of course, say that it is a special entity to film
		auto& cameraComponent = cameraEntity.emplace<Nz::CameraComponent>(std::make_shared<Nz::RenderWindow>(windowSwapchain), Nz::ProjectionType::Orthographic);
		//cameraComponent.UpdateClearColor(Nz::Color(0.46f, 0.48f, 0.84f, 1.f));
	}

	// We make it run
	return app.Run();
}
```

Après avoir compilé ce code, vous devriez voir apparaître une fenêtre toute noire que vous pourrez juste fermer. Rien d'extraordinaire pour le moment ! Si cette partie demeure obscure, le [Hello World!](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel:-%5B01%5D-Hello-World) aborde de manière plus approfondie cette partie.

## Une question d'état

Il est rare qu'un jeu ne soit composé que d'un seul état. On a souvent une bande annonce de la part des éditeurs, des menus, des cinématiques, ... Toutes ces choses représentent un état dans lequel notre jeu se situe et qui implique des règles intrinsèques. Pour de plus amples informations, vous pouvez consulter le tutoriel sur les [états](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel-:-Les-states).

Ici, nous allons juste avoir besoin d'un seul état: "GameState" qui représentera notre pong. On peut donc remplacer notre boucle principale par ceci:

```cpp
// We add our state machine with the newly created GameState
Nz::StateMachine fsm{ std::make_shared<GameState>(world, mainWindow)};

app.AddUpdaterFunc([&](Nz::Time elapsedTime) {
    std::this_thread::sleep_for(std::chrono::milliseconds(1000 / 240));

    // We update the state machine which will ensure that our states are updated
    if (!fsm.Update(elapsedTime)) {
        NazaraError("Failed to update state machine");
        app.Quit();
    }
});
```

Maintenant, demandons-nous ce que contiendra cet état. Le plus logique serait cette balle ainsi que les deux raquettes mais, prévoyons tout de même de garder la taille de la fenêtre afin de savoir où placer nos éléments. Nous allons donc créer notre state dans un nouveau fichier qu'on placera dans ``State/GameState.hpp``

```cpp
#pragma once

#include <Nazara/Core.hpp>
#include <Nazara/Platform/Window.hpp>

class GameState : public Nz::State
{
public:
    GameState(Nz::EnttWorld& world, Nz::Window& window);
    void Enter(Nz::StateMachine& fsm) override;
    void Leave(Nz::StateMachine& fsm) override;
    bool Update(Nz::StateMachine& fsm, Nz::Time elapsedTime) override;

private:
    // Helper function to create our different entities
    entt::handle CreateEntity(Nz::EnttWorld& world, const Nz::Vector2f& position, const std::string& imageName);
	
    entt::handle m_ball;
	entt::handle m_leftPad;
	entt::handle m_rightPad;

	const Nz::Vector2f m_windowSize;
    Nz::EnttWorld& m_world;
};
```

La définition de cette classe est un peu plus technique, nous donnerons le code en expliquant les passages:

```cpp
#include "GameState.hpp"

#include <Nazara/Graphics/Sprite.hpp>
#include <Nazara/Platform/Window.hpp>
#include <Nazara/Utility.hpp>
#include <Nazara/Graphics.hpp>

#include <iostream>
#include <format>

// It is not a good practice to do that but it is intended to be simple
const Nz::Vector2f PAD_SIZE					= Nz::Vector2f(10.f, 40.f);
const Nz::Vector2f BALL_SIZE				= Nz::Vector2f(10.f, 10.f);
const Nz::Vector2f HOZIRONTAL_BORD_SIZE     = Nz::Vector2f(1280.f, 10.f);
const Nz::Vector2f VERTICAL_BORD_SIZE       = Nz::Vector2f(10.f, 720.f);

GameState::GameState(Nz::EnttWorld& world, Nz::Window& window) : State(), m_windowSize(window.GetSize()), m_world(world){
    // We create our entities at their respective positions, ball is centered and pads are set to left and right
	m_ball = CreateEntity(world, m_windowSize / 2.f - BALL_SIZE / 2.f, "Ball");
	m_leftPad = CreateEntity(world, Nz::Vector2f(10.f, m_windowSize.y / 2.f - PAD_SIZE.y / 2.f), "Pad");
	m_rightPad = CreateEntity(world, Nz::Vector2f(m_windowSize.x - PAD_SIZE.x - 10, m_windowSize.y / 2.f - PAD_SIZE.y / 2.f), "Pad");
}

void GameState::Enter(Nz::StateMachine& fsm)
{
}

void GameState::Leave(Nz::StateMachine& fsm)
{
}

bool GameState::Update(Nz::StateMachine& fsm, Nz::Time elapsedTime)
{
	return true;
}

entt::handle GameState::CreateEntity(Nz::EnttWorld& world, const Nz::Vector2f& position, const std::string& name) {
    // We create a new entity
	entt::handle entity = world.CreateEntity();
    // We set the position (which is part of the node component, like the rotation or the scale)
	Nz::NodeComponent& nodeComponent = entity.emplace<Nz::NodeComponent>();
	nodeComponent.SetPosition(position);

    // We want to represent our entity
	Nz::GraphicsComponent& graphicsComponent = entity.emplace<Nz::GraphicsComponent>();
    // So we create a sprite, which is a simple 2D element (like a rectangle)
	auto materialInstance = Nz::Graphics::Instance()->GetDefaultMaterials().basicMaterial->Instantiate();
	std::shared_ptr<Nz::Sprite> sprite = std::make_shared<Nz::Sprite>(materialInstance);

	if (name == "Pad") {
		sprite->SetSize(PAD_SIZE);
		sprite->SetColor(Nz::Color(1.f, 1.f, 1.f));
	}
	else if (name == "Ball"){
		sprite->SetSize(BALL_SIZE);
		sprite->SetColor(Nz::Color(1.f, 0.f, 0.f));
	}
    // Now we attach the sprite on the entity such that our ball is red and our pads are white
	graphicsComponent.AttachRenderable(sprite);

    // The entity is now ready to be moved
	Nz::VelocityComponent& velocityComponent = entity.emplace<Nz::VelocityComponent>();
	
	return entity;
}
```

Vous devriez être en mesure de voir une fenêtre noire sur laquelle se trouve une balle rouge au centre et les deux raquettes sur les côtés. N'oubliez pas de mettre à jour le fichier de configuration "build.lua" afin d'y inclure cette partie de code avant de recompiler !

## Physique

Pour le moment, rien ne bouge, c'est un peu triste. Nous allons tout d'abord modifier la création de nos entités afin d'y inclure cette notion. Pour cela nous allons faire nous même le moteur physique du jeu. Même si nous aurions pu utilisé Chipmunk2D

```cpp
entt::handle GameState::CreateBaseEntity(Nz::EnttWorld& world, const Nz::Vector2f& position) {
	entt::handle entity = world.CreateEntity();
	Nz::NodeComponent& nodeComponent = entity.emplace<Nz::NodeComponent>();
	nodeComponent.SetPosition(position);
	return entity;
}

entt::handle GameState::CreateEntity(Nz::EnttWorld& world, const Nz::Vector2f& position, const std::string& name) {
	entt::handle entity = CreateBaseEntity(world, position);

	Nz::GraphicsComponent& graphicsComponent = entity.emplace<Nz::GraphicsComponent>();
	auto materialInstance = Nz::Graphics::Instance()->GetDefaultMaterials().basicMaterial->Instantiate();
	std::shared_ptr<Nz::Sprite> sprite = std::make_shared<Nz::Sprite>(materialInstance);

	if (name == "Pad") {
		sprite->SetSize(PAD_SIZE);
		sprite->SetColor(Nz::Color(1.f, 1.f, 1.f));
	}
	else if (name == "Ball"){
		sprite->SetSize(BALL_SIZE);
		sprite->SetColor(Nz::Color(1.f, 0.f, 0.f));
	}

	graphicsComponent.AttachRenderable(sprite);

	Nz::VelocityComponent& velocityComponent = entity.emplace<Nz::VelocityComponent>();
	return entity;
}
```

Il va également être utile de définir une petite fonction pour remettre la balle en position lorsqu'elle quitte le terrain et qui sera également appellée au début, afin de lancer le jeu. Elle s'occupe également de donner une direction initiale à la balle lors de la remise en jeu.

```cpp
// Called from constructor
void GameState::ResetBall()
{
	Nz::NodeComponent& nodeComponent = m_ball.get<Nz::NodeComponent>();
	nodeComponent.SetPosition(m_windowSize / 2.f - BALL_SIZE / 2.f);
	// This is not a good practice to use "std::rand()"
	bool leftOrRight = std::rand() % 2;
	// We make our ball go between an angle of -45° to +45° or 135° to 225°
	float angle = std::rand() % 90 - 45.f;
	if (leftOrRight)
		angle += 180.f;
    //We are getting the VelocityComponent
	Nz::VelocityComponent& velocityComponent = m_ball.get<Nz::VelocityComponent>();
    velocityComponent.UpdateLinearVelocity(500.f * Nz::Vector2f(std::cos(Nz::DegreeToRadian(angle)), -std::sin(Nz::DegreeToRadian(angle))));
}
```

Tout ceci est très bien, mais il ne faudrait pas oublier de définir les limites de notre terrain. Pour cela, nous allons définir quatre entités, deux définissant les murs en haut et en bas et qui ne font rien de particulier, et deux pour ceux à gauche et à droite qui vont signaler une sortie du terrain. N'oubliez pas de définir ces 4 entités dans le .hpp

```cpp
GameState::GameState(Nz::EnttWorld& world, Nz::Window& window) : State(), m_windowSize(window.GetSize()), m_world(world){
	m_ball = CreateEntity(world, m_windowSize / 2.f - BALL_SIZE / 2.f, "Ball");
	m_leftPad = CreateEntity(world, Nz::Vector2f(10.f, m_windowSize.y / 2.f - PAD_SIZE.y / 2.f), "Pad");
	m_rightPad = CreateEntity(world, Nz::Vector2f(m_windowSize.x - PAD_SIZE.x - 10, m_windowSize.y / 2.f - PAD_SIZE.y / 2.f), "Pad");

    //We're adding our new entitites
	m_upperBord = CreateEntity(world, Nz::Vector2f(0, m_windowSize.y - 10), "HorizontalBorder");
	m_lowerBord = CreateEntity(world, Nz::Vector2f(0, 0), "HorizontalBorder");
	m_rightBord = CreateEntity(world, Nz::Vector2f(m_windowSize.x - 10.f, 0), "VerticalBorder");
	m_leftBord = CreateEntity(world, Nz::Vector2f(0, 0), "VerticalBorder");
	
	ResetBall();
}

entt::handle GameState::CreateEntity(Nz::EnttWorld& world, const Nz::Vector2f& position, const std::string& name) {
	entt::handle entity = CreateBaseEntity(world, position);

	Nz::GraphicsComponent& graphicsComponent = entity.emplace<Nz::GraphicsComponent>();
	auto materialInstance = Nz::Graphics::Instance()->GetDefaultMaterials().basicMaterial->Instantiate();
	std::shared_ptr<Nz::Sprite> sprite = std::make_shared<Nz::Sprite>(materialInstance);

	if (name == "Pad") {
		sprite->SetSize(PAD_SIZE);
		sprite->SetColor(Nz::Color(1.f, 1.f, 1.f));
	}
	else if (name == "Ball"){
		sprite->SetSize(BALL_SIZE);
		sprite->SetColor(Nz::Color(1.f, 0.f, 0.f));
	}
	else if (name == "HorizontalBorder") {
		sprite->SetSize(HOZIRONTAL_BORD_SIZE);
        //Grey Color
		sprite->SetColor(Nz::Color(0.741, 0.765, 0.780));
	}
	else if (name == "VerticalBorder") {
		sprite->SetSize(VERTICAL_BORD_SIZE);
        //Grey Color
		sprite->SetColor(Nz::Color(0.741, 0.765, 0.780));
	}
	graphicsComponent.AttachRenderable(sprite);

	Nz::VelocityComponent& velocityComponent = entity.emplace<Nz::VelocityComponent>();
	
	return entity;
}
```

Maintenant que nous avons tous nos éléments en place, il suffit de relier une collision entre notre balle et les bords de but à la fonction pour réinitialiser la balle. Ainsi que de faire rebondir la balle lorsqu'elle rencontre une des raquettes. N'oubliez pas d'ajouter ``CheckPhysics()`` Dans la méthode ``Update(Nz::StateMachine& fsm, Nz::Time elapsedTime)``

```cpp
//This function check if two objects are in collision
bool isInCollision(entt::handle& obj1, entt::handle& obj2) {
	auto nodeComponentObj1 = obj1.get<Nz::NodeComponent>();
	auto PosObj1 = nodeComponentObj1.GetPosition();
	
	auto nodeComponentObj2 = obj2.get<Nz::NodeComponent>();
	auto PosObj2 = nodeComponentObj2.GetPosition();
	
	auto graphicsComponentObj1 = obj1.get<Nz::GraphicsComponent>();
	auto BoxObj1 = graphicsComponentObj1.GetAABB();

	auto graphicsComponentObj2 = obj2.get<Nz::GraphicsComponent>();
	auto BoxObj2 = graphicsComponentObj2.GetAABB();

	if (PosObj1.x <= PosObj2.x + BoxObj2.width && PosObj1.x + BoxObj1.width>= PosObj2.x) {
		if (PosObj1.y <= PosObj2.y + BoxObj2.height && PosObj1.y + BoxObj1.height >= PosObj2.y) {
			return true;
		}
	}
	return false;
}

//Reverse the Y axis of the ball
void GameState::BounceBallY() {
	std::cout << "bournce y" << std::endl;
	auto& velocityComponent = m_ball.get<Nz::VelocityComponent>();
	auto velocity = velocityComponent.GetLinearVelocity();
	velocity.y = -velocity.y;
	velocityComponent.UpdateLinearVelocity(velocity);
}

//Reverse the X axis of the ball
void GameState::BounceBallX() {
	std::cout << "bounce x" << std::endl;
	auto& velocityComponent = m_ball.get<Nz::VelocityComponent>();
	auto velocity = velocityComponent.GetLinearVelocity();
	velocity.x = -velocity.x;
	velocityComponent.UpdateLinearVelocity(velocity);
}

//Check if the ball is in collision with something
void GameState::checkPhysics() {
	if (isInCollision(m_ball, m_leftPad) || isInCollision(m_ball, m_rightPad)) {
		BounceBallX();
	} 
	else if (isInCollision(m_ball, m_upperBord) || isInCollision(m_ball, m_lowerBord)) {
		BounceBallY();
	}
	else if (isInCollision(m_ball, m_leftBord)) {
		ResetBall();
	}
	else if (isInCollision(m_ball, m_rightBord)) {
		ResetBall();
	}
}
```

## Contrôle

Tout fonctionne pour le moment, mais ce n'est toujours pas un jeu. En effet, on ne peut tout simplement pas y jouer puisque nous ne pouvons contrôler les raquettes ! Pour remédier à ce problème, rien de plus simple. Il suffit de relier les pressions des touches à un déplacement en les récupérant directement depuis la fenêtre par le biais de l'[EventHandler](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/include/Nazara/Utility/EventHandler.hpp). Deux manières sont possibles pour récupérer les interactions de l'utilisateur: soit [directement](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel-:-les-d%C3%A9placements-au-clavier-%5B2D%5D) soit de manière plus avancée par l'[EventHandler](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel:-%5B02%5D-Gestion-des-%C3%A9v%C3%A9nements). Ici, nous privilégions la seconde approche qui propose davantage de fonctionnalités.

```cpp
// Called from constructor
void GameState::AddKeyboard(Nz::Window& window) {
	Nz::WindowEventHandler& eventHandler = window.GetEventHandler();

	Nz::VelocityComponent& rightPad = m_rightPad.get<Nz::VelocityComponent>();
	Nz::VelocityComponent& leftPad = m_leftPad.get<Nz::VelocityComponent>();

    //When the player press one key
	eventHandler.OnKeyPressed.Connect([&](const Nz::WindowEventHandler*, const Nz::WindowEvent::KeyEvent& key) {
		float velocity = 500.f;

        //Player A go up
		if (key.scancode == Nz::Keyboard::Scancode::Up)
			rightPad.UpdateLinearVelocity(Nz::Vector2f(0.f, velocity));
        //Player A do down
		else if (key.scancode == Nz::Keyboard::Scancode::Down)
			rightPad.UpdateLinearVelocity(Nz::Vector2f(0.f, -velocity));
		//Player B go up
		if (key.virtualKey == Nz::Keyboard::VKey::Z)
			leftPad.UpdateLinearVelocity(Nz::Vector2f(0.f, velocity));
        //Player B do down
		else if (key.virtualKey == Nz::Keyboard::VKey::S)
			leftPad.UpdateLinearVelocity(Nz::Vector2f(0.f, -velocity));
	});

    //When the player release one key
	eventHandler.OnKeyReleased.Connect([&](const Nz::WindowEventHandler*, const Nz::WindowEvent::KeyEvent& key) {
		if (key.scancode == Nz::Keyboard::Scancode::Up)
			rightPad.UpdateLinearVelocity(Nz::Vector2f(0.f, 0.f));
		else if (key.scancode == Nz::Keyboard::Scancode::Down)
			rightPad.UpdateLinearVelocity(Nz::Vector2f(0.f, 0.f));
		
		if (key.virtualKey == Nz::Keyboard::VKey::Z)
			leftPad.UpdateLinearVelocity(Nz::Vector2f(0.f, 0.f));
		else if (key.virtualKey == Nz::Keyboard::VKey::S)
			leftPad.UpdateLinearVelocity(Nz::Vector2f(0.f, 0.f));
	});
}
```

## Score

Il ne manque plus qu'un petit score pour que notre jeu soit complet. Pour cela, nous allons utiliser les même méthodes que dans [(FR) Tutoriel: [01] Hello World](https://github.com/NazaraEngine/NazaraEngine/wiki/(FR)-Tutoriel:-%5B01%5D-Hello-World).

Il ne faut pas oublier de créer un int pour chaque joueur contenant leur score respectif et une entiée pour ce score. Il ne faut pas oublier aussi d'ajouter un point lorsque la balle rencontre un des deux murs verticaux.

```cpp
//Called from ResetBall()
void GameState::UpdateScore() {
	m_score.destroy();
	m_score = m_world.CreateEntity();
	
	Nz::SimpleTextDrawer textDrawer;
	textDrawer.SetText(std::format("{} - {}", PlayerAScore, PlayerBScore));
	textDrawer.SetCharacterSize(72);
	textDrawer.SetOutlineThickness(4.f);

	std::shared_ptr<Nz::TextSprite> textSprite = std::make_shared<Nz::TextSprite>();
	textSprite->Update(textDrawer);

	auto& gfxComponent = m_score.get_or_emplace<Nz::GraphicsComponent>();
	gfxComponent.AttachRenderable(textSprite);

	auto& nodeComponent = m_score.get_or_emplace<Nz::NodeComponent>();
	nodeComponent.SetPosition(Nz::Vector2f(m_windowSize.x / 2 - gfxComponent.GetAABB().width / 2, m_windowSize.y - 10 - gfxComponent.GetAABB().height));
}
```

Voilà, vous devriez être en mesure de jouer à ce magnifique jeu !