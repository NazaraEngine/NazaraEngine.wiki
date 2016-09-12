## Introduction
  Ce tutoriel a pour but de vous apprendre à **transformer** vos entités (changer leur position, leur rotation, leur échelle, etc...) avec Nazara. Pour ce faire, je vous invite à lire au préalable les deux tutoriels ci-dessous:
* [Tutoriel 01 : Hello World !](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel-01---Hello-World)
* [Tutoriel : Les sprites](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel-:-les-Sprites-(d%C3%A9butant)---%5B2D%5D) 

Je ne montrerais que des exemples 2D, mais Nazara étant un moteur 3D, il est tout à fait possible d'utiliser les fonctions de transformations pour de la 3D :) .

## Code de base
  Nous allons nous baser sur le code du tutoriel du Hello World !, que voici:
``` cpp
#include <Nazara/Graphics.hpp>
#include <Nazara/Renderer.hpp>
#include <Nazara/Utility.hpp>
#include <NDK/Application.hpp>
#include <NDK/Components.hpp>
#include <NDK/Systems.hpp>
#include <NDK/World.hpp>
#include <iostream>

int main() {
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

    /////////////////////////////////////////////////////////
    
    /////////////////////////////////////////////////////////

    while (application.Run()) {
        mainWindow.Display();
    }

    return EXIT_SUCCESS;
}
```
(Oui, j'ai changé l'indentation et c'est pas tout à fait le même code, m'en voulez pas :p !)
Nous écrirons notre code entre les deux grandes lignes de commentaire.
Tout d'abords, intéressons nous au NodeComponent:
``` cpp 
Ndk::NodeComponent& nodeComponent = text->AddComponent<Ndk::NodeComponent>();
```
vous l'aurez compris, c'est sur lui où on appliquera la grande majorité de (toutes ?) nos transformations ^^ .

## La position
  C'est peut-être le changement dont vous utiliserez le plus :p .  
Pour ce faire, nous utiliserons la fonction membre (certains disent méthode, peu importe) SetPosition(). 
Elle est surchargée pour prendre ou directement les positions, ou les obtenir via un Nz::Vector3f.  
Par exemple:
``` cpp
nodeComponent.SetPosition(50.f, 80.f);
```
Avec cette fonction, vous changez la position *absolue* de l'entité. Si vous souhaitez juste déplacer l'objet par rapport à sa position actuelle (positionnement *relatif*), utilisez la fonction membre Move():
``` cpp
nodeComponent.Move(1.f, -0.5f);
```

Ici, l'objet sera déplacé de 1 sur l'axe X, et -0.5 sur l'axe Y.
En d'autre termes, avec la configuration par défaut, ce sera un déplacement de 1 sur la droite et -0.5 vers le bas :p 

## L'échelle
  Vous pouvez changer l'échelle d'une entité, via la fonction membre SetScale(). 1.0 représente l'entité en taille réelle.
Par exemple, si je veux la moitié de l'échelle du texte:
``` cpp
nodeComponent.SetScale(0.5f);
``` 

## La rotation
  Pour la rotation, ça se complexifie. SetRotation() prend en paramètre un Nz::Quaternionf. Cette chose un peu étrange représente une rotation, et on peut utiliser les [angles d'Euler](https://fr.wikipedia.org/wiki/Angles_d%27Euler), que Nazara représente via la structure Nz::EulerAngles.  
Dans Nz::EulerAngles, vous avez trois variables:  
* pitch, qui représente (j'explique de manière très simplifié, et donc sûrement moins vrai) un degré de rotation "roulé par la tranche", j'entend par ce terme un peu bizarre un rouler schématisé ainsi:  
![pitch rotation](http://image.prntscr.com/image/bd44bc7f60e0467ca8b9eea5c7c1bb3c.png)  
(Je sais, je dessine trop bien :-° )  

* yaw, qui représente plus un degré de rotation "tourner".  
![yaw rotation](http://image.prntscr.com/image/5d648145a1c44945827d078254f733d7.png)
 
* roll, qui représente plutôt un degré de rotation "rouler" comme vous verrez les aiguilles d'une montre.  
![roll rotation](http://image.prntscr.com/image/3323eb1a68e54311a95d74efc7baffcb.png)  
Vous vous en doutez que ce sera très souvent cette rotation que vous utiliserez :p 

Le degré 360 représente une rotation entière.  
Donc, revenons à nos code, il faut déjà construire les Euler Angles : 
``` cpp
Nz::EulerAnglesf angles{ 0.f, 0.f, 10.f };
```
Ici, nous construisons un Euler angles ayant un rotation "roll" à 10°.  
(le petit "f" sur le type indique qu'il s'agit d'un using/typedef sur la version float de la classe template EulerAngles)  
Maintenant, il nous faut le Quaternion.
``` cpp
Nz::Quaternionf rotation{ angles }; 
```
(même remarque pour le petit "f", cf au dessus)
nous pouvons maintenant (enfin !) le passer à la fonction membre SetRotation().
``` cpp
nodeComponent.SetRotation(rotation);
```
Ce qui nous donne:  
``` cpp
Nz::EulerAnglesf angles{ 0.f, 0.f, 10.f };
Nz::Quaternionf rotation{ angles }; 
nodeComponent.SetRotation(rotation);
```
Notez que pour un usage unique, avec la règle des conversions implicite, vous pouvez raccourcir le code ci-dessus en une ligne:
``` cpp
nodeComponent.SetRotation(Nz::EulerAnglesf { 0.f, 0.f, 10.f });
```

Si vous souhaitez changer la rotation non pas absolue mais *relative* de l'objet, utilisez plutôt Rotate() :  
``` cpp
nodeComponent.Rotate(Nz::EulerAnglesf { 0.f, 0.f, 1.f });
```
Bref, vous commencez à comprendre :p .

## Conclusion
  Vous savez désormais faire des transformations sur les objets (du moins pour la 2D) !  
Merci d'avoir lu ce tuto et bonne continuation !

Fait par [Ilearn(32)](https://github.com/Ilearn32)