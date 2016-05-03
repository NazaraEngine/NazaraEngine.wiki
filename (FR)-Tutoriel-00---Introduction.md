Bonjour à tous et bienvenue dans cette série de tutoriels destinés à vous apprendre à vous servir du moteur de jeu Nazara.

Mais pour commencer, autant vous expliquer ce qu'est précisément Nazara.

# Présentation

Nazara Engine (en bon français, le moteur de jeu Nazara) est un ensemble de bibliothèques libres destinées à aider les développeurs dans la conception de jeux vidéos.

Pour ce faire, le moteur fournit un ensemble de fonctionnalités de rendu, réseau, audio, scripting, etc.

Le moteur est programmé et s'utilise avec la dernière norme du C++ (à l'heure où j'écris ces lignes, la norme C++14), mais l'interface est également disponible en Lua (langage de scripting).

Nazara est divisé en différents modules, chacun exposant un set différent de fonctionnalités spécifiques dont voici la liste:  
* Noyau (NazaraCore)
* Module audio (NazaraAudio)
* Module de scripting Lua (NazaraLua)
* Module réseau (NazaraNetwork)
* Module de bruits mathématiques (NazaraNoise)
* Module physique 3D (NazaraPhysics)
* Module utilitaire (NazaraUtility)
* Module de rendu OpenGL (NazaraRenderer)
* Module graphique (NazaraGraphics)

Ces différents modules sont pour la plupart indépendants à l'exception de certains (liés notamment au rendu) répartis dans une certaine hiérarchie (par exemple le module graphique nécessite le module de rendu).

Une telle architecture permet de séparer les fonctionnalités plus facilement, de laisser les utilisateurs contribuer en créant un module complet organisé à leur façon (par exemple le module de bruits mathématique est une contribution externe), de séparer le code serveur/client sans artifice (un serveur utilisant Nazara n'aura qu'à se passer de quelques modules, le reste du code pouvant être commun avec le client), etc.

Au sommet de tous ces modules se situe le **N**azara **D**evelopment **K**it (NDK), qui est un ensemble d'outils et d'algorithmes dont la fonction est de réunir tous les modules dans un ensemble solide autour d'un ECS (Entity-Component System) et divers fonctionnalités aidant le développement de jeu vidéo.

_Note: On peut voir le moteur séparé en deux morceaux ici, d'un côté les modules un peu plus génériques pouvant être utilisés dans n'importe quelle application et de l'autre un kit de développement destiné au jeu vidéo, libre à vous d'utiliser ce que bon vous semble._

_Note2: Le NDK est aussi parfois appelé SDK car c'est sa nature, un SDK étant un ensemble d'outils aidant au développement logiciel et NDK étant le nom plus spécifique du SDK de Nazara, mais ce n'est pas une erreur de parler de l'un comme de l'autre._

La séparation entre NDK et le reste du moteur se fait clairement dans le code via l'existence de deux namespaces `Nz` et `Ndk`, bien que l'existence de ces deux espaces de nom peut être troublante au premier abord, il s'agit d'une séparation logique ne dérangeant au final pas plus que ça.

Maintenant que les présentations sont faites, il convient de vous apprendre à utiliser le moteur, mais encore avant ça, de l'installer.

# Installation

**/!\**  
Attention, il est important que vous compreniez que le moteur de jeu Nazara est en développement continuel, cela ne signifie pas qu'il est instable mais qu'il est incomplet et manque de certaines fonctionnalités plus avancées, si une fonctionnalité vous est nécessaire ou fonctionne mal, n'hésitez pas à [le signaler](https://github.com/DigitalPulseSoftware/NazaraEngine/issues) sur le dépôt GitHub en français ou en anglais.  
**/!\**  

La première étape pour développer le moteur consiste à l'acquérir en le téléchargeant, ceci peut se faire actuellement de deux façons:  

1. En clonant le dépôt à l'aide d'un client Git (Sous Windows/OS X je vous recommande l'excellent [GitHub Desktop](https://desktop.github.com), via [ce guide](https://help.github.com/articles/cloning-a-repository/).  
2. En téléchargeant un [fichier .zip](https://github.com/DigitalPulseSoftware/NazaraEngine/archive/master.zip) contenant l'ensemble du code source du moteur.

Le moteur étant en développement intensif et progressant presque chaque jour, je vous recommanderai la première option pour vous tenir plus facilement à jour.

_Note: Il est prévu par la suite que le moteur sorte par version sous la forme de binaires précompilés pour ceux qui débutent ou trouvent ça plus simple, en attendant ne **vous inquiétez pas** la compilation du moteur est très simple et nous allons la voir étape par étape._

Attendez que le téléchargement du code source du moteur se termine, ouvrez l'archive et rendez-vous dans le dossier **build**.

![](https://i.snag.gy/7eSaRV.jpg)

Le moteur utilise [Premake](https://premake.github.io) comme outil de génération d'IDE, cet outil étant à la fois simple et léger tout en étant très puissant il sert également pour d'autres tâches (par exemple la génération de certains includes, ou l'encodage de fichiers dans l'exécutable directement).  

Remarquez que des fichiers .bat sous disponibles aux personnes sous Windows pour générer directement ce qu'ils souhaitent, mais n'ayez pas de crainte si vous êtes sur une autre plateforme, nous verrons ça ensemble. :wink: 

Je voudrais seulement attirer votre attention sur l'option "OneLibrary" (--united en ligne de commande) qui vous permet de compiler tous les modules de Nazara en une seule bibliothèque dynamique (NazaraEngine.dll) plutôt qu'une par module (NazaraCore.dll, NazaraAudio.dll, etc.), cette différence n'a aucune importante sur le bon fonctionnement de votre application ni sur son développement, c'est plutôt une option "esthétique".

__Note: Cette option n'est pas recommandée sur les systèmes d'exploitations disposant d'un gestionnaire de paquet (Debian, etc.)__

La suite dépend de votre IDE ainsi que de votre plateforme.

___

## Microsoft Visual Studio 2015 (Windows)

_Note: Les versions antérieures de Visual Studio ne supportent pas suffisamment le C++14 pour être utilisées_

Je vais partir du principe que vous utilisez Windows pour celui-ci :smile: 

Visual Studio 2015 est l'outil majoritairement utilisé pour le développement du moteur, il est donc à peu près certain que vous ne risquez rien en utilisant cet IDE gratuit (version Community) et très complet.  

Double-cliquez sur le fichier "Build_VS2015" ou "Build_VS2015_OneLibrary", selon ce que vous préférez.

_Note: Il se peut que Windows vous demande par sécurité si vous voulez vraiment exécuter le fichier de commande, pas d'inquiétude, seul le dossier dans lequel se trouve Nazara sera affecté par Premake et aucune opération dangereuse n'est effectuée._  
![](https://i.snag.gy/YkBJHT.jpg)

Une console s'ouvre alors brièvement sous vos yeux et se ferme aussitôt, à la fin un dossier "vs2015" doit avoir fait son apparition (rafraichissez si ce n'est pas le cas).

**Toujours en cours d'édition**