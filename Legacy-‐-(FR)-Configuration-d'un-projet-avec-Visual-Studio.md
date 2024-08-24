# ⚠️ Cette page wiki concerne une ancienne version du moteur (branche legacy), elles sont gardées à titre informatif mais ne sont pas à jour pour la version actuelle de Nazara  

# Configuration d'un projet Nazara sous Visual Studio

Ce tutoriel vous expliquera comment configurer un nouveau projet avec l'IDE Visual Studio et les binaires déjà compilés téléchargeables [ici](https://github.com/DigitalPulseSoftware/NazaraEngine/releases). J'utiliserai ici VS 2017 et la version x64 de Nazara.

Pour commencer, lancez l'IDE. Rendez-vous dans `Fichier > Nouveau > Projet...` et créez un nouveau projet vide. Allez ensuite dans `Projet > Propriétés de <nom_de_projet>...`.  

Si vous utilisez la version x86 de Nazara, vérifiez que `Plateforme` sois bien configurée sur `Active(Win32)`. Si, comme moi, vous utilisez la version x64, il faut que ce soit `Active(x64)`. Si ce n'est pas le cas, cliquez sur le bouton `Gestionnaire de configurations...` et dans la colonne *Plateforme* sélectionnez la bonne plateforme. Validez avec le bouton `Fermer`.

Réglez `Configuration` sur `Toutes les configurations`.

Allez ensuite dans `C/C++`. Nous allons maintenant ajouter le dossier include de Nazara. Modifiez la ligne `Autres include` en cliquant sur la flèche en bout de ligne puis sur `<Modifier...>` ou en ajoutant directement à la fin de la ligne le répertoire en le séparant avec un `;`. En haut de cette nouvelle fenêtre, vous pouvez voir un bouton pour ajouter un répertoire. Servez-vous en pour ajouter le répertoire `include\` qui se trouve dans le dossier Nazara que vous avez téléchargé.  

Dans `C/C++`, allez dans `Préprocesseur` et modifiez la ligne `Définitions de préprocesseur` pour y ajouter `_SCL_SECURE_NO_WARNINGS`.

Pour finir avec cette fenêtre, rendez-vous dans `Éditeur de liens` puis dans `entrée`. Il va falloir ajouter dans `Dépendances supplémentaires` tous les `.lib` contenu dans le dossier `lib\x64` ou `lib\x86` en fonction que votre configuration soit sur `Debug` ou `Release`. Comme je suis gentil, je vous fourni le tout. 😉 Mettez votre `Configuration` sur `Debug` et modifiez cette ligne pour y ajoutez :
```
NazaraAudio-d.lib
NazaraCore-d.lib
NazaraGraphics-d.lib
NazaraLua-d.lib
NazaraNetwork-d.lib
NazaraNoise-d.lib
NazaraPhysics2D-d.lib
NazaraPhysics3D-d.lib
NazaraRenderer-d.lib
NazaraSDK-d.lib
NazaraSDKServer-d.lib
NazaraUtility-d.lib
NazaraPlatform-d.lib
```
Le texte à ajouter : 
```
NazaraAudio-d.lib;NazaraCore-d.lib;NazaraGraphics-d.lib;NazaraLua-d.lib;NazaraNetwork-d.lib;NazaraNoise-d.lib;NazaraPhysics2D-d.lib;NazaraPhysics3D-d.lib;NazaraRenderer-d.lib;NazaraSDK-d.lib;NazaraSDKServer-d.lib;NazaraUtility-d.lib;NazaraPlatform-d.lib;
```

Faite de même avec la configuration `Release` en rentrant :
```
NazaraAudio.lib
NazaraCore.lib
NazaraGraphics.lib
NazaraLua.lib
NazaraNetwork.lib
NazaraNoise.lib
NazaraPhysics2D.lib
NazaraPhysics3D.lib
NazaraRenderer.lib
NazaraSDK.lib
NazaraSDKServer.lib
NazaraUtility.lib
NazaraPlatform.lib
```
Le texte à ajouter : 
```
NazaraAudio.lib;NazaraCore.lib;NazaraGraphics.lib;NazaraLua.lib;NazaraNetwork.lib;NazaraNoise.lib;NazaraPhysics2D.lib;NazaraPhysics3D.lib;NazaraRenderer.lib;NazaraSDK.lib;NazaraSDKServer.lib;NazaraUtility.lib;NazaraPlatform.lib;
```

Vous pouvez valider le tout et fermer la fenêtre de propriétés. Créez un nouveau fichier, `main.cpp` par exemple, et entrez-y ce code de test :
```cpp
#include <NDK/Application.hpp>
#include <Nazara/Renderer.hpp>
#include <iostream>

int main()
{
	Ndk::Application application;

	Nz::RenderWindow& mainWindow = application.AddWindow<Nz::RenderWindow>();
	mainWindow.Create(Nz::VideoMode(800, 600, 32), "Test");

	while (application.Run())
	{
		mainWindow.Display();
	}

	return EXIT_SUCCESS;
}
```
Lancez le projet grâce au bouton `Débogueur Windows local` en vérifiant que vous êtes bien sur `Debug` et... Mince ça ne fonctionne pas. 😢  
Pas de panique ! Comme on est sous Windows, il faut copier les `.dll`, qui se trouvent dans le dossier `bin\x64` ou `bin\x86` de Nazara, dans le dossier où votre exécutable a été créé (chez moi `D:\Documents\Visual Studio 2017\Projects\Tutoriel\x64\Debug`). Ce dossier est différent en fonction que de la configuration (`Debug` ou `Release`). Une fois que c'est fait, vous pouvez lancer à nouveau le projet et... magie, ça fonctionne ! Enfin... Normalement. 😄

Amusez-vous bien avec Nazara ! 