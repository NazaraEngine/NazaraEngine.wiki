Bonjour à tous et bienvenue dans cette série de tutoriels destinés à vous apprendre à vous servir du moteur de jeu Nazara.

Mais pour commencer, autant vous expliquer ce qu'est précisément Nazara.

# Présentation

Nazara Engine (en bon français, le moteur de jeu Nazara) est un ensemble de bibliothèques libres destinées à aider les développeurs dans la conception de jeux vidéos.

Pour ce faire, le moteur fournit un ensemble de fonctionnalités de rendu, réseau, audio, scripting, etc.

Le moteur est développé en C++20 et il vous faudra donc au moins cette version pour l'utiliser.

Nazara est divisé en différents modules, chacun exposant un ensemble différent de fonctionnalités spécifiques dont voici la liste:
* Noyau (NazaraCore)
* Module audio (NazaraAudio)
* Module réseau (NazaraNetwork)
* Module physique 2D (NazaraPhysics2D)
* Module physique 3D (NazaraPhysics3D)
* Module utilitaire (NazaraUtility)
* Module de rendu OpenGL (NazaraRenderer)
* Module graphique (NazaraGraphics)
* Module plateforme (NazaraPlatform)
* Module de rendu textuel (NazaraTextRenderer)
* Module de widgets (NazaraWidgets)

Ces différents modules sont pour la plupart indépendants à l'exception de certains (liés notamment au rendu) répartis dans une certaine hiérarchie (par exemple le module graphique nécessite le module de rendu).

Une telle architecture permet de séparer les fonctionnalités plus facilement, de laisser les utilisateurs contribuer en créant un module complet organisé à leur façon (par exemple [une intégration d'imgui](https://github.com/SweetId/NazaraImgui)), de séparer le code serveur/client sans artifice (un serveur utilisant Nazara n'aura qu'à se passer de quelques modules, le reste du code pouvant être commun avec le client), etc.

En plus de ça, de nombreuses classes du moteur sont modulaires et extensibles (et étendues par les modules suivants), comme par exemple la classe `Application`.

Maintenant que les présentations sont faites, il convient de vous apprendre à utiliser le moteur, mais encore avant ça, de l'installer.

Ici vous avez le choix entre utiliser les binaires déjà compilés du moteur, disponibles sur la page release, mais le plus simple reste d'utiliser un build system comme `xmake`.

## Utilisation avec xmake (recommandé)

Avec xmake, utiliser Nazara (ou une autre bibliothèque) se résume simplement à la paire `add_requires` / `add_packages`, avec la subtilité dans le cas de Nazara que les packages les plus à jour sont disponibles sur leur propre repository.  
De plus, il est fortement recommandé, si vous utilisez Visual Studio, d'utiliser un runtime partagé (MD ou MDd).

Un xmake.lua minimal pour utiliser le moteur ressemblerait donc à : 
```lua
add_rules("mode.debug", "mode.release")

add_repositories("nazara-repo https://github.com/NazaraEngine/xmake-repo.git")
add_requires("nazaraengine", { debug = is_mode("debug") })

set_runtimes(is_mode("debug") and "MDd" or "MD")
set_languages("c++20")

target("NazaraProject")
    add_files("src/main.cpp")
    add_packages("nazaraengine")
```

À noter que vous pouvez sélectionner les modules que vous souhaitez utiliser avec `add_packages` (exemple: `add_packages("nazaraengine", { components = "graphics"})`), ou même restreindre les modules à compiler (pour un serveur par exemple) en options du `add_requires`.

## Utilisation avec CMake

La façon la plus simple que je connaisse d'utiliser Nazara avec cmake est de passer par [xrepo-cmake](https://github.com/xmake-io/xrepo-cmake):

```cmake
cmake_minimum_required(VERSION 3.15.0)

project(foo)

# Download xrepo.cmake if not exists in build directory.
if(NOT EXISTS "${CMAKE_BINARY_DIR}/xrepo.cmake")
    message(STATUS "Downloading xrepo.cmake from https://github.com/xmake-io/xrepo-cmake/")
    # mirror https://cdn.jsdelivr.net/gh/xmake-io/xrepo-cmake@main/xrepo.cmake
    file(DOWNLOAD "https://raw.githubusercontent.com/xmake-io/xrepo-cmake/main/xrepo.cmake"
                  "${CMAKE_BINARY_DIR}/xrepo.cmake"
                  TLS_VERIFY ON)
endif()

# Include xrepo.cmake so we can use xrepo_package function.
include(${CMAKE_BINARY_DIR}/xrepo.cmake)

xrepo_package("nazaraengine")

set_property(TARGET NazaraProject PROPERTY MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>DLL")
set_property(TARGET NazaraProject PROPERTY CXX_STANDARD 20)

add_executable(NazaraProject "")
target_sources(NazaraProject PRIVATE
    src/main.cpp
)
xrepo_target_packages(example-bin nazaraengine)
```

# Conclusion

Maintenant que le moteur est compilé et que vous avez sous la main un projet fonctionnel, nous pouvons commencer à apprendre la façon dont on se sert du moteur, je vous recommande d'étudier les démos qui contiennent souvent des commentaires expliquant ce qui est fait, mais l'étape la plus facile est encore de suivre le tutoriel.

[(FR) Tutoriel: [01] Hello World](https://github.com/NazaraEngine/NazaraEngine/wiki/(FR)-Tutoriel:-%5B01%5D-Hello-World)