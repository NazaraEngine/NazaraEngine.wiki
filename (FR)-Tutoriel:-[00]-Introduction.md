Bonjour à tous et bienvenue dans cette série de tutoriels destinés à vous apprendre à vous servir du moteur de jeu Nazara.

Mais pour commencer, autant vous expliquer ce qu'est précisément Nazara.

# Présentation

Nazara Engine (en bon français, le moteur de jeu Nazara) est un ensemble de bibliothèques libres destinées à aider les développeurs dans la conception de jeux vidéos.

Pour ce faire, le moteur fournit un ensemble de fonctionnalités de rendu, réseau, audio, scripting, etc.

Le moteur est programmé et s'utilise avec la dernière norme du C++ (à l'heure où j'écris ces lignes, la norme C++14), mais l'interface est également disponible en Lua (langage de scripting).

Nazara est divisé en différents modules, chacun exposant un ensemble différent de fonctionnalités spécifiques dont voici la liste:
* Noyau (NazaraCore)
* Module audio (NazaraAudio)
* Module de scripting Lua (NazaraLua)
* Module réseau (NazaraNetwork)
* Module de bruits mathématiques (NazaraNoise)
* Module physique 2D (NazaraPhysics2D)
* Module physique 3D (NazaraPhysics3D)
* Module utilitaire (NazaraUtility)
* Module de rendu OpenGL (NazaraRenderer)
* Module graphique (NazaraGraphics)
* Module plateforme (NazaraPlatform)

Ces différents modules sont pour la plupart indépendants à l'exception de certains (liés notamment au rendu) répartis dans une certaine hiérarchie (par exemple le module graphique nécessite le module de rendu).

Une telle architecture permet de séparer les fonctionnalités plus facilement, de laisser les utilisateurs contribuer en créant un module complet organisé à leur façon (par exemple le module de bruits mathématique est une contribution externe), de séparer le code serveur/client sans artifice (un serveur utilisant Nazara n'aura qu'à se passer de quelques modules, le reste du code pouvant être commun avec le client), etc.

Au sommet de tous ces modules se situe le **N**azara **D**evelopment **K**it (NDK), qui est un ensemble d'outils et d'algorithmes dont la fonction est de réunir tous les modules dans un ensemble solide autour d'un ECS (Entity-Component System) et diverses fonctionnalités aidant le développement de jeu vidéo.

_Note: On peut voir le moteur séparé en deux morceaux ici, d'un côté les modules un peu plus génériques pouvant être utilisés dans n'importe quelle application et de l'autre un kit de développement destiné au jeu vidéo, libre à vous d'utiliser ce que bon vous semble._

_Note2: Le NDK est aussi parfois appelé SDK car c'est sa nature, un SDK étant un ensemble d'outils aidant au développement logiciel et NDK étant le nom plus spécifique du SDK de Nazara, mais ce n'est pas une erreur de parler de l'un comme de l'autre._

La séparation entre NDK et le reste du moteur se fait clairement dans le code via l'existence de deux namespaces `Nz` et `Ndk`, bien que l'existence de ces deux espaces de nom peut être troublante au premier abord, il s'agit d'une séparation logique ne dérangeant au final pas plus que ça.

Maintenant que les présentations sont faites, il convient de vous apprendre à utiliser le moteur, mais encore avant ça, de l'installer.

Ici vous avez le choix entre utiliser les binaires déjà compilés du moteur, disponibles sur la page release, ou bien compiler le moteur vous-même. 

Compiler le moteur vous permet de vous assurer de la compatibilité avec votre plate-forme et d'obtenir les dernières mises à jour, mais cela peut prendre du temps et des ressources que n'ont pas tous les ordinateurs. Pour cette raison je vous recommande de télécharger les binaires de la dernière version.

Néanmoins, si vous souhaitez quand même compiler le moteur, je vous invite à regarder l'article dédié: [Guide de compilation du moteur](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Compiler-le-moteur)
Je vous recommande d'utiliser les precompilés.

 ___

# Utilisation du moteur en dehors des exemples

Si vous désirez faire un projet indépendant utilisant Nazara, il vous suffit de compiler le moteur, et de configurer votre projet pour qu'il aille chercher les includes de Nazara au bon endroit (le dossier include du dépôt), ainsi que les bibliothèques (dans le dossier lib/\<compilateur\>/\<configuration\>).  
Il vous faudra également copier les fichiers .dll se retrouvant dans les dossiers extlibs/lib/common/<configuration> et lib/\<compilateur\>/\<configuration\> à côté de l'exécutable de votre projet afin de le rendre autonome.  
N'oubliez pas de définir la macro NAZARA_DEBUG en debug.

**Rédaction d'un mini-tutoriel pour configurer le projet en fonction de l'IDE à venir**

# Conclusion

Maintenant que le moteur est compilé et que vous avez sous la main un projet fonctionnel, nous pouvons commencer à apprendre la façon dont on se sert du moteur, je vous recommande d'étudier les démos qui contiennent souvent des commentaires (en français) expliquant ce qui est fait, mais l'étape la plus facile est encore de suivre le tutoriel.

[(FR) Tutoriel: [01] Hello World](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel:-%5B01%5D-Hello-World)