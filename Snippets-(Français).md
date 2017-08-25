Cette page regroupe un ensemble de [snippets](https://fr.wikipedia.org/wiki/Snippet) (bouts de code limités démontrant une possibilité).

# Module graphique

###  Créer un matériau transparent

```c++
	Nz::MaterialRef mat = Nz::Material::New();
	mat->EnableBlending(true);
	mat->SetDstBlend(Nz::BlendFunc_InvSrcAlpha);
	mat->SetSrcBlend(Nz::BlendFunc_SrcAlpha);
	mat->EnableDepthWrite(false); // Pas obligatoire mais conseillé
```
Un code plus court est
```c++
Nz::MaterialRef mat = Nz::Material::New();
mat->Configure("Transluscent2D");
```
ou encore
```c++
Nz::MaterialRef mat = Nz::Material::New("Transluscent2D");
```
Ces trois codes font la même chose mais les deux derniers utilisent les [Pipelines](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/8ed3f525b40dfd08dd5fc8b20c031336d05b386e/src/Nazara/Graphics/MaterialPipeline.cpp#L148)

Ce paramétrage permet d'activer le Blending (mélange de couleurs), ce mélange est géré par les paramètres SrcBlend et DstBlend du matériau qui contrôlent la "Blend Equation".

La désactivation de l'écriture dans le depth buffer n'est pas obligatoire mais est vivement recommandée.

# Kit de développement (SDK)

### Créer un monde bidimensionnel

Nazara est un moteur agnostique par rapport à la 2D/3D, il considère que tout est 3D et affiche tout selon des calculs tridimensionnels.

Pour afficher de la 2D, il suffit de changer le mode de projection du viewer vers de la projection orthogonale:

```c++
	Ndk::EntityHandle viewEntity = world2D.CreateEntity();
	viewEntity->AddComponent<Ndk::NodeComponent>();

	Ndk::CameraComponent& viewer = viewEntity->AddComponent<Ndk::CameraComponent>();
	viewer.SetProjectionType(Nz::ProjectionType_Orthogonal);
```

Cependant, de cette façon, le repère tridimensionnel est gardé: l'origine est en haut à gauche de la surface de rendu, X pointe vers la droite et Y vers le haut.

Pour basculer vers un repère où Y pointe vers le bas (repère 2D général), il suffit de changer sa direction via le RenderSystem.

```c++
	Ndk::RenderSystem& renderSystem = world.GetSystem<Ndk::RenderSystem>();
	renderSystem.SetGlobalUp(Nz::Vector3f::Down());
```

Une dernière chose: Si vous désirez mélanger un rendu 3D et 2D, vous aurez également envie de désactiver le Background (Fond de scène) pour que votre rendu 3D ne soit pas effacé par celui-ci.

```c++
	renderSystem.SetDefaultBackground(nullptr);
```

### Instancier des widgets

Code de base:
```c++
#include <NDK/World.hpp>
#include <NDK/Components.hpp>
#include <NDK/Systems.hpp>
#include <NDK/Widgets.hpp>
#include <NDK/Canvas.hpp>
#include <Nazara/Renderer/RenderWindow.hpp>
#include <NDK/Application.hpp>
#include <cstdlib>
#include <iostream>

int main(int argc, char* argv[])
{
	Ndk::Application application(argc, argv);

	Nz::RenderWindow& mainWindow = application.AddWindow<Nz::RenderWindow>();
	mainWindow.Create(Nz::VideoMode(800, 600, 32), "Test");
	mainWindow.EnableVerticalSync(true);

	Ndk::World& world = application.AddWorld();
	world.GetSystem<Ndk::RenderSystem>().SetGlobalUp(Nz::Vector3f::Down());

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

Pour ajouter un canvas et le redimensionner à la fenêtre:

```c++
	Ndk::Canvas canvas { world.CreateHandle(), mainWindow.GetEventHandler(), mainWindow.GetCursorController().CreateHandle() };
	canvas.SetSize({ static_cast<float>(mainWindow.GetSize().x), static_cast<float>(mainWindow.GetSize().y) });
```

Pour ajouter un CheckboxWidget:

```c++
	Ndk::CheckboxWidget* c = canvas.Add<Ndk::CheckboxWidget>();
	c->UpdateText(Nz::SimpleTextDrawer::Draw("Checkbox", 25));
	c->Move(0.f, 75.f);
```