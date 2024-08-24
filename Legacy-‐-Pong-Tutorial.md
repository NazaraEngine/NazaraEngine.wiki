# ⚠️ This wiki page is about an older version of Nazara (legacy branch), those are kept for informative purpose but are not meaningful for current Nazara version

# Introduction

In this tutorial, we will see how to make a simple pong. We will proceed in stages and try to explain the evolution of this mini-project as well as possible. We will start by defining the project and synthesizing its concept. We will continue to define the common basis for most applications to use the engine. Then, we will add the notion of state and quickly show how to display objects. Naturally, the notions of physics will follow and we will end with a brief discussion of the control part.

## Rationalization
Pong is one of the first arcade video games, it was created by Atari and designed by Nolan Bushnell & Allan Alcorn. It is inspired by table tennis and is governed by very basic rules: two opponents oppose each other by manipulating a racket and trying to keep the ball on the playing area.

What are the crucial elements of this little game? There are many things to think about:

* A window that represents the play area
* A bullet
* Snowshoes
* Controls to move these snowshoes

## Setting up

I invite you to read the tutorial on the introduction to get some basic notions about the engine.

The first step is to put in place the basics. We will start by creating a new folder named, in a very surprising way, "Pong" in the folder "examples" and will make a copy-paste of the "build.lua" of Tut02. Then, we will only have to modify the name of the project and add our possible ".cpp" in this configuration file.

Then, let's create a file "main.cpp" which will contain the minimum necessary for our application. As it stands, we will have an application that proposes a simplification of certain points related to engine management. A window to display our elements. A world that will contain our entities (ball and two rackets,...) and which proposes a paradigm linked to systems with component entities, very useful in the design and production of video games. And a [camera](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/SDK/include/NDK/Components/CameraComponent.hpp) to film our elements.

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

After compiling this code, you should see a very black window that you can just close. Nothing extraordinary at the moment! If this game remains obscure, the Hello World! chapter addresses this section in more detail.

## A Matter of State

It is rare that a game is composed of only one state. We often have a trailer from publishers, menus, cinematics,... All these things represent a state in which our game is situated and which implies intrinsic rules. For more information, see the tutorial on reports.

Here, we're just going to need one state:"GameState" which will represent our pong. So we can replace our main loop with this:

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
Now, let's ask ourselves what will be in that state. The most logical would be this ball and the two snowshoes, but let's plan to keep the size of the window in order to know where to place our elements:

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
The definition of this class is a little more technical, we'll give the code by explaining the passages:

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
```
You should be able to see a black window with a red ball in the middle and both rackets on the sides. Don't forget to update the configuration file "build.lua" to include this part of the code before recompiling!

## Physics

At the moment, nothing is moving, it's a little sad. First, we will modify the creation of our entities to include this notion. It is necessary to have identifiers for each category of entities (ball, racquet and edge) in order to process them from the same batch from a physical point of view, and that will be called "X_COLLISION_ID" and will have the value of an integer (chosen at random). Briefly, it is enough to add two components to our entity to include the notions of physics (CollisionComponent2D for the static part and PhysicsComponent2D for the dynamic part).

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

It will also be useful to define a small function to put the ball back in position when it leaves the field and which will also be called at the beginning, in order to launch the game. It also gives the ball an initial direction when the ball is put back into play.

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
All this is fine, but we should not forget to define the boundaries of our land. To do this, we will define four entities, two defining the walls at the top and bottom and which do nothing in particular, and two for those to the left and right that will signal an exit from the field.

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

Now that we have all our elements in place, simply connect a collision between our ball and the goal line to the function to reset the ball. As well as bouncing the ball when it hits one of the snowshoes.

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
## Controls

It's all working for now, but it's still not a game. Indeed, we simply can't play it because we can't control the snowshoes! To remedy this problem, nothing could be simpler. Simply connect the keystrokes to a move by retrieving them directly from the window via the EventHandler. There are two ways to retrieve user interactions: either directly or more advanced by the EventHandler. Here, we favour the second approach which offers more functionalities.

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

Here, you should be able to play this wonderful game, congratulations !
