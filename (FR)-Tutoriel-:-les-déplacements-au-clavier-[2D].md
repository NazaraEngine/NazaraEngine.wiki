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

## La boucle d'évènements
La _**boucle évènementielle**_ ou _**boucle principale**_ permet de maintenir l'application ouverte jusqu'à la condition de sortie de la boucle (en interface graphique, c'est souvent la fermeture de la fenêtre principale).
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
   
Le _deltaTime_ est la différence de temps entre l'image (la _frame_) précédente et l'actuelle. Cette valeur est souvent (et il vaut mieux!) en dessous de zéro car, vous vous en doutez, l'affichage des images est très rapide (30 FPS _frame per second_ correspond à 30 images en 1 seconde). Ainsi, cela permet de réguler la vitesse des déplacements : si le PC est puissant et que vous ne multipliez pas par le _DT_ votre sprite bougera à la vitesse de la lumière !