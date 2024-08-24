# ⚠️ Cette page wiki concerne une ancienne version du moteur (branche legacy), elles sont gardées à titre informatif mais ne sont pas à jour pour la version actuelle de Nazara  

## Introduction
Ce tutoriel à pour but de vous apprendre à gérer les évènements clavier pour déplacer un sprite 2D. Notez que les connaissances du **tutoriel 01 : hello world** ([ici](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel-01---Hello-World)) ainsi que celles du **Tutoriel sur les sprites (débutant)** ([ici](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel-:-les-Sprites-(d%C3%A9butant)---%5B2D%5D)) sont nécessaires à la compréhension et à la mise en place du code au fur-et-à-mesure.

## Code de Base
Pour faire ce test, vous devez avoir ce code-source-ci (il serait dommage de pourrir votre projet avec du code d'expérimentation !) : 
``` cpp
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

	/*Crée le material du sprite*/
	Nz::MaterialRef mat = Nz::Material::New();
	mat->LoadFromFile("test.png");

	/*Applique la transparence*/
	mat->EnableBlending(true);
	mat->SetDstBlend(Nz::BlendFunc_InvSrcAlpha);
	mat->SetSrcBlend(Nz::BlendFunc_SrcAlpha);
	mat->EnableDepthWrite(false);

	/*Crée le sprite et l'ajoute au monde*/
	Nz::SpriteRef spr = Nz::Sprite::New(mat);

	Ndk::EntityHandle sprEntity = world.CreateEntity();

	Ndk::NodeComponent &nodeComp = sprEntity->AddComponent<Ndk::NodeComponent>();
	Ndk::GraphicsComponent &GraphicsComp = sprEntity->AddComponent<Ndk::GraphicsComponent>();
	GraphicsComp.Attach(spr);

	while (application.Run())
	{
		mainWindow.Display();

		///////////////////////////////////////////////////////////////////////////////

		/*Futur code ici*/

		///////////////////////////////////////////////////////////////////////////////

	}

	return EXIT_SUCCESS;
}
```
Le code que nous écrirons se placera entre les 2 grandes lignes de commentaire, là où il y a écrit "_futur code ici_".

## La boucle de jeu
La _**boucle de jeu**_ ou _**boucle principale**_ permet de maintenir l'application ouverte jusqu'à la condition de sortie de la boucle (en interface graphique, c'est souvent la fermeture de la fenêtre principale).
Le code de cette "_loop_", comme disent les anglophones, est celui-ci (du moins pour Nazara) : 
``` cpp
while (application.Run())
{
	mainWindow.Display();
}
```
On pourrait traduire cela par :  
   
`TANT QUE` l'_application_ tourne  
`AFFICHE` (_Display_) la fenêtre principale (_mainWindow_)  
   
Vous l'aurez compris, c'est ici qu'il faudra écrire la plupart des interactions qui pourront avoir lieu entre le joueur et le programme, du moins pour ce qui touche aux déplacements du personnage.

## Détecter l'appui sur une touche du clavier
Pour vérifier si l'on appui, disons, sur la touche `Flèche Droite` du clavier, l'algorithme ressemblera à ça :   
   
`SI` Appuie sur la touche `Droite`   
Bouger _sprite_ de (vitesse * _deltaTime_ ; 0)   
   
Le _deltaTime_ est la différence de temps entre l'image (la _frame_) précédente et l'actuelle. Cette valeur est souvent (et il vaut mieux!) en dessous de 1 car, vous vous en doutez, l'affichage des images est très rapide (30 FPS _frame per second_ correspond à 30 images en 1 seconde). Ainsi, cela permet de réguler la vitesse des déplacements : si le PC est puissant et que vous ne multipliez pas par le _DT_ votre sprite bougera à la vitesse de la lumière !   
   
La fonction permettant de tester si une touche est appuyée s'appelle `Nz::Keyboard::IsKeyPressed()`. Elle prend en paramètre le _keycode_ de la touche, accesible via une _enum_.   
Ainsi, pour notre touche `Droite` il faut faire :   
``` cpp
Nz::Keyboard::IsKeyPressed(Nz::Keyboard::Right);
```
La fonction renvoie un **booléen** indiquant si la touche est pressée.
   
## Récupérer le NodeComponent
Pour pouvoir modifier la position de notre sprite, il nous faut accéder au _NodeComponent_ de l'entité. En effet, la référence créée au début du code source n'est destinée qu'à un usage unique, la réutiliser causerait des erreurs ou des problèmes de fonctionnement.   
Pour accéder à ce composant, il suffit d'utiliser la fonction `GetComponent` de l'entité.  
   
``` cpp
Ndk::NodeComponent &comp = sprEntity->GetComponent<Ndk::NodeComponent>();
```
Nous créons donc une référence sur un _NodeComponent_ via cette fonction en passant le type du composant souhaité dans la **template**. Placez tout ceci dans la boucle, après le _Display_ de préférence.

## Bouger notre sprite
Placez la condition (`if(Nz::Keyboard::IsKeyPressed(Nz::Keyboard::Right)){}`) juste après la création de la référence.   
Nous allons maintenant voir comment déplacer le sprite (via son _NodeComponent_) :  

Cela se fait à l'aide de la fonction `Move`, qui prend en paramètre un _float_ pour l'axe **x** et un autre pour l'axe **y** (ainsi qu'un troisième pour l'axe **z** en 3d, que nous n'utiliserons pas).
``` cpp
comp.Move(100.f * application.GetUpdateTime(), 0.f);
```
N'hésitez pas à modifier la vitesse, voir à créer une **variable** dédiée pour économiser du temps et des caractères !

Nous déplaçons donc notre sprite sur la droite, en ajoutant à sa valeur **x** la vitesse. N'oubliez pas que l'axe **x** va de gauche à droite et l'axe **y** de haut en bas !
```
---------------------> x
|
|
|
|
|
\/ 
y
```
Copiez-collez cette condition 3 fois, pour faire les touches gauche, haut et bas.
Modifiez les arguments de la fonction `Move` pour faire correspondre les directions.

``` cpp
if (Nz::Keyboard::IsKeyPressed(Nz::Keyboard::Left)) {
	comp.Move(-100.f * application.GetUpdateTime(), 0.f);
}
if (Nz::Keyboard::IsKeyPressed(Nz::Keyboard::Up)) {
	comp.Move(0.f, -100.f * application.GetUpdateTime());
}
if (Nz::Keyboard::IsKeyPressed(Nz::Keyboard::Down)) {
	comp.Move(0.f, 100.f * application.GetUpdateTime());
}
```

## Conclusion
Et voilà, votre sprite peut maintenant se mouvoir grâce au clavier ! N'hésitez pas à adapter le code selon vos besoins.
Contrairement à la SFML ou la SDL, Nazara n'utilise plus de boucle d’événement. Ou plutôt, l'utiliser est possible mais déconseillé car peu maintenable et il est plutôt recommandé de passer par les EventHandler (Tutoriel [ici](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Utiliser-l'event-handler)).  
Cette boucle a pour but de gérer des _events_, indépendante donc du nombre de FPS et plutôt destinée à la gestion d'une **interface graphique**.
Néanmoins, si vous voulez vraiment utiliser une boucle d’événement, vous devrez l'activer avec cette ligne:
```cpp
mainWindow.EnableEventPolling(true);
```


## Code final
```cpp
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

	/*Crée le material du sprite*/
	Nz::MaterialRef mat = Nz::Material::New();
	mat->LoadFromFile("test.png");

	/*Applique la transparence*/
	mat->EnableBlending(true);
	mat->SetDstBlend(Nz::BlendFunc_InvSrcAlpha);
	mat->SetSrcBlend(Nz::BlendFunc_SrcAlpha);
	mat->EnableDepthWrite(false);

	/*Crée le sprite et l'ajoute au monde*/
	Nz::SpriteRef spr = Nz::Sprite::New(mat);

	Ndk::EntityHandle sprEntity = world.CreateEntity();

	Ndk::NodeComponent &nodeComp = sprEntity->AddComponent<Ndk::NodeComponent>();
	Ndk::GraphicsComponent &GraphicsComp = sprEntity->AddComponent<Ndk::GraphicsComponent>();
	GraphicsComp.Attach(spr);

	while (application.Run())
	{
		mainWindow.Display();

		///////////////////////////////////////////////////////////////////////////////

		if (Nz::Keyboard::IsKeyPressed(Nz::Keyboard::Right)) {
			nodeComp.Move(100.f * application.GetUpdateTime(), 0.f);
		}
		if (Nz::Keyboard::IsKeyPressed(Nz::Keyboard::Left)) {
			nodeComp.Move(-100.f * application.GetUpdateTime(), 0.f);
		}
		if (Nz::Keyboard::IsKeyPressed(Nz::Keyboard::Up)) {
			nodeComp.Move(0.f, -100.f * application.GetUpdateTime());
		}
		if (Nz::Keyboard::IsKeyPressed(Nz::Keyboard::Down)) {
			nodeComp.Move(0.f, 100.f * application.GetUpdateTime());
		}

		///////////////////////////////////////////////////////////////////////////////

	}

	return EXIT_SUCCESS;
}
```

Merci à vous d'avoir lu ce tutoriel, j'espère qu'il vous a été utile ;) ! Bonne chance pour vos projets !

_jejeleterrible_ et _ilearn_