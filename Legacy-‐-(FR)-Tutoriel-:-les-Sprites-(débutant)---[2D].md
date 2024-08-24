# ⚠️ Cette page wiki concerne une ancienne version du moteur (branche legacy), elles sont gardées à titre informatif mais ne sont pas à jour pour la version actuelle de Nazara  

## Introduction
Vous avez certainement accompli le tutoriel de base. Vous avez donc... les bases (lol) à l'utilisation de _Nazara_. Seulement, vous souhaiteriez savoir comment **afficher des images** dans votre monde, et ce, sans passer quinze plombes à chercher sur la doc ou à quémander sur des forums. Ce didacticiel est donc fait pour vous(ou pas, si cette description ne vous correspond pas).

## Code de base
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

    ////////////////////////////////////////////////////////////////////////////////////////
    
    ////////////////////////////////////////////////////////////////////////////////////////

    while (application.Run())
    {
        mainWindow.Display();
    }

    return EXIT_SUCCESS;
}
```

Nous écrirons le code entre les 2 grandes lignes de commentaire.

## Création de la texture (material) et du sprite
Tout d'abord, nous allons créer la **texture** de notre sprite, c'est-à-dire charger une image et l'appliquer.
Pour cela, nous allons avoir besoin de créer une référence vers un objet de type `Material`, en indiquant qu'il doit être créé à partir de notre fichier :
``` cpp
Nz::MaterialRef mat = Nz::Material::LoadFromFile("test.png"));
```

> Notez qu'il est possible de charger l'image depuis la mémoire avec `LoadFromMemory()`, mais cela ne sera pas abordé dans ce tutoriel

Notre _material_ étant créé, nous pouvons maintenant nous atteler au _sprite_ : 
Comme pour la texture, nous allons créer une référence vers un objet de type sprite, au moyen d'un `SpriteRef`.
``` cpp
Nz::SpriteRef spr = Nz::Sprite::New(mat);
``` 
Nous indiquons en paramètre le _material_ que nous avons créé précédemment.
> Il est possible d'assigner la texture plus tard, au moyen de la méthode `spr->SetMaterial()` (notez bien la flèche au lieu du point, c'est important !)

## Ajout du sprite au monde
Notre sprite est créé, il faut maintenant le relier au système, afin de l'afficher, etc...
Premièrement, il nous faut ajouter une entité au monde : 
``` cpp
Ndk::EntityHandle sprEntity = world.CreateEntity();
```
Pour pouvoir déplacer, pivoter et mettre à l'échelle notre sprite, il faut un `NodeComponent`. Théoriquement, vous devriez savoir comment le créer : 
``` cpp
Ndk::NodeComponent &nodeComp = sprEntity->AddComponent<Ndk::NodeComponent>();
```
Pour affilier notre sprite à l'entité (et donc l'afficher), nous aurons besoin d'un `GraphicsComponent`, de la même manière qu'avec le `NodeComponent` : 
``` cpp
Ndk::GraphicsComponent &GraphicsComp = sprEntity->AddComponent<Ndk::GraphicsComponent>();
```

Nous pouvons ensuite "rattacher" notre sprite à ce composant à l'aide de la fonction `Attach()`, comme ceci : 
``` cpp
GraphicsComp.Attach(spr);
```

## La transparence
Si vous compilez et lancez votre programme, l'image devrait apparaître. Toutefois, la transparence n'est pas gérée  : si votre image a un canal **aplha**, ce dernier risque de tourner au noir. Pour activer la transparence, faites comme suit : 

* Retournez au niveau de la création du **material**. C'est en effet sur ce dernier qu'il faut agir.
* **Après** le chargement de l'image (via `loadFromFile()`), rajoutez ces lignes : 
``` cpp
mat->EnableBlending(true);
mat->SetDstBlend(Nz::BlendFunc_InvSrcAlpha);
mat->SetSrcBlend(Nz::BlendFunc_SrcAlpha);
mat->EnableDepthWrite(false);
```
Je ne vous expliquerais pas ce à quoi elles correspondent, ce n'est pas l'objet de ce tutoriel, et puis je ne sais pas tout non plus XD ! Sachez seulement que cela active la transparence.
> Il existe une autre méthode, plus simple : après le chargement de l'image, rajouter `mat->Configure("Translucent2D");`
Toutefois, cette méthode semble ne pas fonctionner. Il faudra donc attendre un correctif de _**lynix**_ pour être sûr de son résultat.

## Conclusion
Voilà, notre **sprite** est prêt ! Dans le prochain tutoriel, je vous montrerais comment modifier l'échelle, la position, la rotation... Pour ceux qui voudraient s'y essayer tout seuls, sachez que cela se fait au travers du `NodeComponent`...

En tout cas, nous en avons fini pour ce cours sur les sprites. Voici le résultat chez moi : 
![img1](http://imageshack.com/a/img922/1065/cDo5Ar.png)

Avec un fond cyan, pour voir la transparence en action : 

![img2](http://imageshack.com/a/img923/7286/z9UgfJ.png)

Merci à tous d'avoir suivi ce tutoriel, merci à _**lynix**_ en particulier de m'avoir appris à utiliser Nazara, de m'avoir conseillé et d'avoir accepté que je rédige ce tuto !
Bonne continuation ! :)

Jérémy BOURDILLAT, alias _jejeleterrible_