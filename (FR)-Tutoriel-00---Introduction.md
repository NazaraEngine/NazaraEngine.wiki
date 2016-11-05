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

# Compilation

**/!\**  
Attention, il est important que vous compreniez que le moteur de jeu Nazara est en développement continuel, cela ne signifie pas qu'il est instable mais qu'il est incomplet et manque de certaines fonctionnalités plus avancées, si une fonctionnalité vous est nécessaire ou fonctionne mal, n'hésitez pas à [le signaler](https://github.com/DigitalPulseSoftware/NazaraEngine/issues) sur le dépôt GitHub en français ou en anglais.  
**/!\**  

La première étape pour développer le moteur consiste à l'acquérir en le téléchargeant, ceci peut se faire actuellement de deux façons:  

1. En clonant le dépôt à l'aide d'un client Git (Sous Windows/OS X je vous recommande l'excellent [GitHub Desktop](https://desktop.github.com), via [ce guide](https://help.github.com/articles/cloning-a-repository/). Vous pouvez également utiliser la ligne de commande suivante : 
```git clone https://github.com/DigitalPulseSoftware/NazaraEngine.git```.
2. En téléchargeant un [fichier .zip](https://github.com/DigitalPulseSoftware/NazaraEngine/archive/master.zip) contenant l'ensemble du code source du moteur.

Le moteur étant en développement intensif et progressant presque chaque jour, je vous recommanderai la première option pour vous tenir plus facilement à jour.

_Note: Il est prévu par la suite que le moteur sorte par version sous la forme de binaires précompilés pour ceux qui débutent ou trouvent ça plus simple, en attendant ne **vous inquiétez pas** la compilation du moteur est très simple et nous allons la voir étape par étape._

Attendez que le téléchargement du code source du moteur se termine, ouvrez l'archive et rendez-vous dans le dossier **build**.

![](https://i.snag.gy/7eSaRV.jpg)

Le moteur utilise [Premake](https://premake.github.io) comme outil de génération d'IDE, cet outil étant à la fois simple et léger tout en étant très puissant il sert également pour d'autres tâches (par exemple la génération de certains includes, ou l'encodage de fichiers dans l'exécutable directement).  

Remarquez que des fichiers .bat sont disponibles aux personnes sous Windows pour générer directement les projets selon leur IDE préféré, mais n'ayez pas de crainte si vous êtes sur une autre plateforme, nous verrons ça ensemble. :wink: 

Avant de générer votre projet, je voudrais attirer votre attention sur le fichier *config.lua*, utilisé pour paramétrer le générateur de projet, il possède plusieurs options qui peuvent vous être utiles, comme par exemple:

* La compilation des modules utiles à un serveur uniquement.
* Retirer les exemples/bibliothèques externes du générateur.
* Unifier les modules en une seule bibliothèque dynamique
* Copier les bibliothèques générées vers des dossiers de votre choix

Les options par défaut conviennent à la plupart des personnes, mais n'hésitez pas à les modifier si vous le souhaitez.

La suite dépend de votre IDE ainsi que de votre plateforme.

___

## Microsoft Visual Studio 2015 (Windows)

_Note: Les versions antérieures de Visual Studio ne supportent pas suffisamment le C++14 pour être utilisées_

Je vais partir du principe que vous utilisez Windows pour celui-ci :smile: 

Visual Studio 2015 est l'outil majoritairement utilisé pour le développement du moteur, il est donc à peu près certain que vous ne risquez rien en utilisant cet IDE gratuit (version Community) et très complet.  

Vous pouvez double-cliquez sur le fichier "Build_VS2015" afin de lancer la génération des fichiers de Visual Studio 2015.

_Note: Il se peut que Windows vous demande par sécurité si vous voulez vraiment exécuter le fichier de commande, pas d'inquiétude, seul le dossier dans lequel se trouve Nazara sera affecté par Premake et aucune opération dangereuse n'est effectuée._
![](https://i.snag.gy/YkBJHT.jpg)

Une console s'ouvre alors brièvement sous vos yeux et se ferme aussitôt, à la fin un dossier "vs2015" doit avoir fait son apparition (rafraichissez si ce n'est pas le cas).

À l'intérieur de ce dossier, vous trouverez deux solutions, "NazaraEngine.sln" et "NazaraExtlibs.sln".

![](https://i.snag.gy/SJnZPi.jpg)

La première solution, celle qui nous intéresse, permet de compiler le moteur ainsi que ses exemples, la seconde est utile pour compiler certaines bibliothèques externes dont dépend Nazara, dans le cas où les binaires précompilés fournis de base ne seraient pas compatibles (ce n'est pas notre cas sous Visual Studio 2015, nous pouvons donc passer cette étape).

Ouvrez donc "NazaraEngine.sln" dans Visual Studio, voici ce que vous devriez voir:

![](https://i.snag.gy/9BlrLZ.jpg)

Tout en haut, choisissez la configuration qui vous intéresse (Debug/Release, 32/64 bits) en tenant compte de ces points-ci:  

1. En mode Debug, le moteur active de nombreuses vérifications supplémentaires pour vérifier que vous l'utilisez correctement (au détriment des performances), et par extension qu'il fonctionne correctement, ce n'est absolument pas un mécanisme parfait mais je vous recommande fort de l'utiliser pour le développement de votre application, plus particulièrement pour les premiers jours (vous préférez certainement avoir une erreur "L'argument X est invalide" plutôt qu'un crash à l'exécution).  
2. Les applications Windows 32 bits tournent sur les systèmes 64 bits, mais l'inverse n'est pas vrai, cependant les systèmes 32 bits se font rares de nos jours et votre application pourrait être légèrement plus performante en 64 bits.  
Néanmoins si votre objectif est de distribuer votre application, je vous suggère de faire au moins une version 32 bits.

Une fois votre choix effectué, compilez la solution sans autre configuration, attention que cette opération peut durer plusieurs minutes (selon votre ordinateur) et utiliser la totalité de votre processeur durant ce laps de temps.

Une fois l'opération effectuée, et que Visual Studio vous a annoncé que tout a été compilé, les binaires du moteur (sous forme de .dll) sont apparues dans le dossier lib à la racine du dossier de Nazara et les exemples sont compilés sous forme d'exécutables dans le dossier examples/bin.

Vous pouvez maintenant lancer les exemples par le biais de Visual Studio (pour éviter d'avoir à copier les bibliothèques compilées dans le dossier exemple), si vous ignorez comment faire il vous suffit de:

1. Faire un clic droit sur l'exemple qui vous intéresse (par exemple DemoFirstScene)
2. Le définir comme projet de démarrage (Set as StartUp project en anglais)
3. Démarrer avec Ctrl+F5 (Ctrl maintenir Ctrl indique que vous ne voulez pas du débuggeur).
4. ???
5. Profit!

À ce stade, si vous avez bien suivi les instructions et qu'il n'y a pas eu d'erreur, le projet devrait être lancé sans problème !

 ___

## Code::Blocks (Windows)

**En rédaction**

[Guide vidéo un peu dépassé mais valable, en attendant le tutoriel écrit.](https://www.youtube.com/watch?v=WH1Y-Y1j0LU)

 ___

## Code::Blocks (Linux)

**En rédaction**

 ___

## CodeLite (Windows)

**Très similaire à Code::Blocks**

 ___

## Make (Linux)

Comme vous pouviez vous y attendre, ouvrez un shell !

Avant de procéder à la compilation, il va nous falloir nous assurer que quelques paquets dont dépend le moteur sont bien présents, en voici la liste par module:

_Note: Pour l'instant, seuls les listes Debian et Archlinux sont disponibles, n'hésitez pas à me contacter si vous voulez que j'ajoute la liste correspondante à un autre gestionnaire de paquet.
Toutefois, pour ceux qui utilise pacman, si vous souhaitez ajouter les lib en 32bit, vous devrez [ajouter le dépo \[Multilib\]](https://wiki.archlinux.org/index.php/multilib) et ajouter le préfix `lib32-` pour chaque paquet_

#### Module Audio (OpenAL et libsndfile) 
 - avec apt:
```bash
sudo apt-get install libopenal-dev libsndfile1-dev
```
 - avec pacman (nécessite d'être root)
```bash
pacman -S openal libsndfile
```

#### Module Utilitaire (XCB, X11 et Freetype):
 - avec apt
```bash
sudo apt-get install libxcb-cursor-dev libxcb-ewmh-dev libxcb-randr0-dev libxcb-icccm4-dev libxcb-keysyms1-dev libx11-dev libfreetype6-dev
```
 - avec pacman (nécessite d'être root)
```bash
pacman -S libxcb libx11 freetype2
```

#### Module de rendu OpenGL:
 - avec apt
```bash
sudo apt-get install mesa-common-dev libgl1-mesa-dev
```
 - avec pacman (nécessite d'être root)
```bash
pacman -S mesa
```

#### Plugin Assimp:
 - avec apt
```bash
sudo apt-get install libassimp-dev
```
 - avec pacman (nécessite d'être root)
```bash
pacman -S assimp
```

Une fois les bons paquets installés, dirigez-vous vers le dossier build de Nazara (dans la console)
```bash
cd NazaraEngine/build
```

Nous allons maintenant utiliser l'exécutable premake5-linux(32|64) pour générer un Makefile, en lui demandant en plus de cela de nous générer les exemples en même temps.

_Note: Comme Nazara utilise une version avancée de développement de Premake, veillez bien à utiliser les binaires exécutables précompilés du dossier au lieu du paquet premake4._

```bash
./premake5-linux64 gmake
```

_Note: Par défaut, GCC est utilisé pour la génération, vous pouvez spécifier l'utilisation de clang en rajoutant l'option "--cc=clang" avant "gmake"._

Une fois la commande exécutée, un nouveau dossier gmake est apparu, contenant tout ce dont nous avions besoin, il ne nous reste plus qu'à nous rendre dedans et compiler.

```bash
cd gmake
make -f NazaraExtlibs.make -j4
make -f NazaraEngine.make -j4
```

_Note: Par défaut, le moteur est compilé en debug avec l'architecture (32/64 bits) de votre système, vous pouvez sélectionner la configuration en la précisant lors du make, je vous invite à essayer de faire un `make -f NazaraEngine.make help`._

La compilation devrait alors commencer, en compilant les fichiers quatre à quatre (-j4), si tout se passe bien elle devrait se terminer sans encombre.

Les exemples compilés sont situés dans le dossier NazaraEngine/examples/bin.



Attention à une chose, les bibliothèques dynamiques utilisées par le moteur sont situées dans le dossier NazaraEngine/extlib/gmake/x(86|64)/ et NazaraEngine/lib/gmake/x(86|64), il vous faudra sans doute les copier au bon endroit (au choix dans votre dossier /usr/lib ou dans le dossier des exemples).

 ___

# Utilisation du moteur en dehors des exemples

Si vous désirez faire un projet indépendant utilisant Nazara, il vous suffit de compiler le moteur, et de configurer votre projet pour qu'il aille chercher les includes de Nazara au bon endroit (le dossier include du dépôt), ainsi que les bibliothèques (dans le dossier lib/<compilateur>/<configuration>).  
Il vous faudra également copier les fichiers .dll se retrouvant dans les dossiers extlibs/lib/common/<configuration> et lib/<compilateur>/<configuration> à côté de l'exécutable de votre projet afin de le rendre autonome.  
N'oubliez pas de définir la macro NAZARA_DEBUG en debug.

**Rédaction d'un mini-tutoriel pour configurer le projet en fonction de l'IDE à venir**

# Conclusion

Maintenant que le moteur est compilé et que vous avez sous la main un projet fonctionnel, nous pouvons commencer à apprendre la façon dont on se sert du moteur, je vous recommande d'étudier les démos qui contiennent souvent des commentaires (en français) expliquant ce qui est fait, mais l'étape la plus facile est encore de suivre le tutoriel.

[https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel-01---Hello-World]((FR) Tutoriel 01 - Hello World)