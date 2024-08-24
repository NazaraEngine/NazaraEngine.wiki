# ⚠️ Cette page wiki concerne une ancienne version du moteur (branche legacy), elles sont gardées à titre informatif mais ne sont pas à jour pour la version actuelle de Nazara  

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
mat->Configure("Translucent2D");
```
ou encore
```c++
Nz::MaterialRef mat = Nz::Material::New("Translucent2D");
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

### Créer un composant

Il faut évidemment inclure `<NDK/Component.hpp>` et faire hériter le composant de cette classe:

```c++
#include <NDK/Component.hpp>

struct MyComponent : public Ndk::Component<MyComponent>
{
    
};
```

Nazara gère les composants via un index unique:

```c++
#include <NDK/Component.hpp>

struct MyComponent : public Ndk::Component<MyComponent>
{
    static Ndk::ComponentIndex componentIndex;
};
```

Il faut initialiser le componentIndex (sans lui donner une valeur !) dans un fichier .cpp

```c++
Ndk::ComponentIndex MyComponent::componentIndex;
```

Et enfin, il faut initialiser le composant avec `Ndk::InitializeComponent`, mettez un nom unique (de 10 caractères maximum, il y'a un static_assert donc vous le saurez à la compilation si le nom est trop long):

```c++
Ndk::InitializeComponent<MyComponent>("mycomp");
```

### Créer un système

La création de système est similaire la création de composant

```c++
#include <NDK/System.hpp>

class MySystem : public Ndk::System<MySystem>
{
public:
    MySystem();
    ~MySystem() = default;

    static Ndk::SystemIndex systemIndex;

private:
    void OnUpdate(float elapsed) override;
};
```
Dans le constructeur de MySystem on trouve des fonctions comme celles ci:
```c++
MySystem::MySystem()
{
    Requires<PathComponent, PositionComponent, MoveComponent>();
    SetUpdateOrder(5);
    SetUpdateRate(10.f);
}
```
La première fonction, `Requires` va filtrer les entités qui vont être données au système  
La deuxième fonction `SetUpdateOrder` va faire en sorte que la fonction OnUpdate du système soit appelée après celle d'un autre système  
Et la dernière fonction `SetUpdateRate` mets _l'update rate_ du système à 10.f: La fonction OnUpdate sera appelée 10 fois par seconde  
  
Un code de base pour `OnUpdate`:
```c++
void MySystem::OnUpdate(float elapsed)
{
    for (auto& e : GetEntities())
    {
        //...
    }
}
```
Pour initialiser un système, on a cette fois pas besoin de nom:
```c++
Ndk::InitializeSystem<MySystem>();
```