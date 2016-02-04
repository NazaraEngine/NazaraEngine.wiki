Cette page regroupe un ensemble de [snippets](https://fr.wikipedia.org/wiki/Snippet) (bouts de code limités démontrant une possibilité).

# Module graphique

###  Créer un matériau transparent

```c++
	Nz::MaterialRef mat = Nz::Material::New();
	mat->Enable(Nz::RendererParameter_Blend, true);
	mat->SetDstBlend(Nz::BlendFunc_InvSrcAlpha);
	mat->SetSrcBlend(Nz::BlendFunc_SrcAlpha);
	mat->Enable(Nz::RendererParameter_DepthWrite, false); // Pas obligatoire mais conseillé
```

Ce paramétrage permet d'activer le Blending (mélange de couleurs), ce mélange est géré par les paramètres SrcBlend et DstBlend du matériau qui contrôlent la "Blend Equation".

La désactivation de l'écriture dans le depth buffer n'est pas obligatoire mais est vivement recommandée.

# Kit de développement (SDK)

### Créer un monde deux-dimensionnel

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