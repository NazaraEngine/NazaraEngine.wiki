# ⚠️ Cette page wiki concerne une ancienne version du moteur (branche legacy), elles sont gardées à titre informatif mais ne sont pas à jour pour la version actuelle de Nazara  

## Introduction
  Ce tutoriel a pour but de vous apprendre à **transformer** vos entités (changer leur position, leur rotation, leur échelle, etc...) avec Nazara. Pour ce faire, je vous invite à lire au préalable les deux tutoriels ci-dessous :
* [Tutoriel 01 : Hello World !](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel-01---Hello-World)
* [Tutoriel : Les sprites](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel-:-les-Sprites-(d%C3%A9butant)---%5B2D%5D) 

Je ne montrerai que des exemples 2D, mais Nazara étant un moteur 3D, il est tout à fait possible d'utiliser les fonctions de transformations pour de la 3D :)

## Code de base
  Nous allons nous baser sur le code du tutoriel du _Hello World !_, que voici :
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
(Oui, j'ai changé l'indentation et c'est pas tout à fait le même code, m'en voulez pas ! :stuck_out_tongue: )  
Nous écrirons notre code entre les deux grandes lignes de commentaires.  
Tout d'abord, intéressons nous au NodeComponent :
``` cpp 
Ndk::NodeComponent& nodeComponent = text->AddComponent<Ndk::NodeComponent>();
```
Vous l'aurez compris, c'est sur lui que l'on appliquera la grande majorité de (toutes ?) nos transformations.

## La position
  C'est peut-être le changement que vous utiliserez le plus. :stuck_out_tongue:  
Pour ce faire, nous utiliserons la fonction membre SetPosition(). 
Elle est surchargée pour soit prendre directement les positions, soit les obtenir via un Nz::Vector3f.
Par exemple :
``` cpp
nodeComponent.SetPosition(50.f, 80.f);
```
Avec cette fonction, vous changez la position *absolue* de l'entité. Si vous souhaitez juste déplacer l'objet par rapport à sa position actuelle (positionnement *relatif*), utilisez la fonction membre Move() :
``` cpp
nodeComponent.Move(1.f, -0.5f);
```

Ici, l'objet sera déplacé de 1.f sur l'axe X, et -0.5f sur l'axe Y.
En d'autres termes, avec la configuration par défaut, ce sera un déplacement de 1 sur la droite et 0.5 vers le bas :stuck_out_tongue:

## L'échelle
  Vous pouvez changer l'échelle d'une entité, via la fonction membre SetScale(). 1.f représente l'entité en taille réelle.
Par exemple, si je veux la moitié de l'échelle du texte :
``` cpp
nodeComponent.SetScale(0.5f);
``` 
  Cette fonction possède deux autres surcharges, une prenant un paramètre Nz::Vector3f et l'autre qui prend trois float (les deux premiers pour l'échelle X et Y, le dernier pour l'échelle Z qui est à 1.f par défaut). Ces versions sont plus "souple", je veux dire par là que vous avez la possibilité que l’échelle X de l'objet ne soit pas la même que celle de Y ou Z.  
Vous ne me comprenez pas ? :disappointed_relieved: Un exemple sera plus parlant.
``` cpp
nodeComponent.SetScale(0.1f, 2.f);
```
Ici, si vous testez ce bout de code, vous verrez un texte bien compressé sur l'axe des X et écrasé (et même allongé !) sur l'axe des Y (oui, j'aime torturer les objets :smiling_imp: ).

## La rotation
  Pour la rotation, ça se complexifie. SetRotation() prend en paramètre un Nz::Quaternionf. Cette chose un peu étrange représente une rotation, et on peut utiliser les [angles d'Euler](https://fr.wikipedia.org/wiki/Angles_d%27Euler), que Nazara représente via la structure Nz::EulerAngles.  
Dans Nz::EulerAngles, vous avez trois variables (les schémas seront présentés à l'aide d'un avion, solution en principe assez parlante) :
* Pitch : représente l'orientation verticale, soit la rotation autour de l'axe horizontal qui, dans notre cas, traverse les deux ailes.  
Si vous êtes plus à l'aise avec les termes aéronautiques, c'est l'action de "piquer" (pointer le nez de l'avion vers le bas) ou "cabrer" (monter le nez de l'avion) l'appareil.
![pitch rotation](http://image.prntscr.com/image/ee9f9f43d4a7411aba1d7c6b49f7aa6b.png)

* Yaw : représente littéralement le cap, soit l'orientation à partir du "nez", ou encore la rotation sur l'axe vertical.
![yaw rotation](http://image.prntscr.com/image/1cfee48b7fcf4da691a0749afd78ae3d.png)

* Roll : représente le roulis, ou encore le "tonneau" dans le langage aéronautique (pourrait être représenté en anglais, dans le cas de notre avion, par le relativement connu ["barrel roll"](https://www.youtube.com/watch?v=mv5qzMtLE60)). Il s'agit de la rotation autour de l'axe horizontal traversant la face avant et arrière de la forme.
![roll rotation](http://image.prntscr.com/image/8519a0c23c3541ca9d6dc0be09b5a0b0.png)
Vous vous doutez que ce sera très souvent cette rotation que vous utiliserez en 2D :stuck_out_tongue:

Donc, revenons à nos codes. Il faut déjà construire les Euler Angles :
``` cpp
Nz::EulerAnglesf angles{ 0.f, 0.f, 10.f };
```
Ici, nous construisons un objet EulerAngles ayant une rotation "roll" à 10° (le petit "f" sur le type indique qu'il s'agit d'un using/typedef sur la version float de la classe template EulerAngles).
Maintenant, il nous faut le Quaternion.
``` cpp
Nz::Quaternionf rotation{ angles };
```
(Même remarque pour le petit "f", voir au-dessus).
Nous pouvons maintenant (enfin !) le passer à la fonction membre SetRotation().
``` cpp
nodeComponent.SetRotation(rotation);
```
Ce qui nous donne:  
``` cpp
Nz::EulerAnglesf angles{ 0.f, 0.f, 10.f };
Nz::Quaternionf rotation{ angles }; 
nodeComponent.SetRotation(rotation);
```
Notez que pour un usage unique, avec la règle des conversions implicites, vous pouvez raccourcir le code ci-dessus en une ligne :
``` cpp
nodeComponent.SetRotation(Nz::EulerAnglesf { 0.f, 0.f, 10.f });
```

Si vous souhaitez changer la rotation, non pas absolue mais *relative* de l'objet, utilisez plutôt Rotate() :  
``` cpp
nodeComponent.Rotate(Nz::EulerAnglesf { 0.f, 0.f, 1.f });
```
Bref, vous commencez à comprendre :stuck_out_tongue:

## Conclusion
  Vous savez désormais faire des transformations sur les objets (du moins pour la 2D) !
Merci d'avoir lu ce tuto et bonne continuation !

Fait par [Ilearn(32)](https://github.com/Ilearn32)  
Corrigé et complété par [Razakhel](https://github.com/Razakhel)