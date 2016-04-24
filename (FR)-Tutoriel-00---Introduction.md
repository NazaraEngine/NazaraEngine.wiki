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

-- En cours d'écriture --