# ⚠️ Cette page wiki concerne une ancienne version du moteur (branche legacy), elles sont gardées à titre informatif mais ne sont pas à jour pour la version actuelle de Nazara  

## Introduction
Vous avez, avec les précédents tutoriels, appris à créer des entités, à les mouvoir dans l'espace, à les modifier, etc ... ce qui est déjà très bien. Dans ce tutoriel, on va aborder une autre facette des jeux vidéo, les states (ou états).   
Pour commencer, je vais tout d’abord vous poser une question :
> Supposons que vous codiez un jeu de casse-brique, vous souhaitez y ajouter un menu en plus de la partie, une fois le menu et le jeu codés, comment feriez-vous pour passer de ce menu de départ à la partie de jeu ?

Si vous n'êtes pas inspirés, voyons avec une vision plus "intéressante" pour les amateurs de RPG :
> Supposons que vous codez un jeu du même style que Zelda : _A Link to the past_, vous vous trouvez dans la ville, et votre personnage emprunte une porte et donc, entre dans une maison, comment feriez-vous pour que d'un coup, on ne voie non plus la ville, mais l’intérieur de la maison ?

Parfois, on a des propositions du style : 
> Faisons des fonctions qui représentent chacun de ces endroits    

Ou encore :
> Débrouillons nous avec des if dans le main et en fonction de ça, on dessine   

(Il y en a d'autres, mais on va se contenter de cela)

Disons le tout de suite, ces solutions sont loin d'être ne serait-ce qu'acceptables : 
* Les `if` dans le main pour décider de changement de states (avec le code du déroulement de la state directement dans le main en plus) est une solution à éviter **absolument**. Point de vue évolutivité et maintenabilité, c'est l'un des pires choix possibles : dès que vous voulez changer le comportement d'une state, vous devez modifier les autres. Vous vous en doutez bien qu'à force, le code deviendra un véritable capharnaüm, cauchemardesque à lire et à maintenir :smile: 
* Fort heureusement, peu de personnes vont penser à utiliser les `if`, et penseront plutôt aux fonctions, du style `Menu()`, `Game()` etc ... et y passer un contexte (une structure `StateInfo` en paramètre de fonction par exemple). Ce n'est pas une très mauvaise solution, en revanche, il n'est pas impossible que d'un state, vous puissiez en rejoindre plusieurs autres et, lorsque cela arrive, si on veut éviter d'appeler directement la fonction représentant le state qui va être appelé dans la fonction de state actuelle (vous savez, problème de pile, tout ça ...), vous auriez assez de mal à implémenter cela de manière simple et efficace (cela dit, rien n'est impossible).

> Mais du coup, quelle autre solution propre utiliser ?  

Ma réponse se trouve ... ici. :smile:
 
J'insiste sur le fait que ce n'est pas forcément la _meilleure_ solution, cependant, elle possède des avantages très utiles : elle a le mérite d'être plutôt facile à maintenir, relativement propre, même si elle est un chouïa plus longue à mettre en place que les autres méthodes (immondes), présentées plus haut (sauf si vous aimez le code sale, mais dans ce cas, je ne peux plus rien pour vous).  

## Définition

Un [**state pattern**](https://en.wikipedia.org/wiki/State_pattern) est un comportement du patron de conception du logiciel qui implémente _un automate fini_  dans un code orienté-objet. Avec le state patern, _un automate fini_ est implémenté en terme de différents états individuels dérivant tous de l'interface **state pattern**, et implémentant chacun des transitions d’états en invoquant des méthodes définis par une classe du patron de conception. 

C'est un **design pattern** apparternant à la catégorie des **behavioural**. Il peut être vu comme une alternative au [**strategy pattern**](https://en.wikipedia.org/wiki/Strategy_pattern) et permet de modifier dynamiquement le comportement de l'objet, offrant différents points de vue, capacitées, comme s'il changeait de classe.

## Code
Heureusement, on n'aura pas besoin d'implémenter tout ceci à la main. En effet, Nazara nous simplifie la vie, les states (enfin, les classes et tout le tralala pour créer nos states) sont déjà implémentés. Tout le mécanisme se cache derrière les classes `Ndk::State` ([abstraite](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/SDK/include/NDK/State.hpp)) et `Ndk::StateMachine` ([machine à état](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/SDK/include/NDK/StateMachine.hpp)). Vous l'aurez deviné, il faut dériver de `Ndk::State` pour construire nos propres états et surcharger les 3 fonctions virtuelles pures que sont :
* `bool Update(Ndk::StateMachine& fsm, float elapsedTime)` qui sera appelée à chaque frame. Elle prend comme paramètres une référence sur la machine à états, et le temps écoulé entre chaque frame (obtenu grâce à `GetUpdateTime()` de `Ndk::Application`). Vous êtes censé retourner `true` afin de signaler que tout s'est bien passé et que l'on peut continuer, ou `false` pour arrêter le programme car une erreur est survenue. Notez que vous pouvez également retourner `false` lorsque c'est la fin de votre jeu. 
* `void Enter(Ndk::StateMachine& fsm)` il n'est pas impossible qu'un state soit appelé plusieurs fois (le "comment ?" sera expliqué plus bas), et cette fonction s'occupe de remettre l'état dans un état cohérent, elle peut aussi être utilisée pour faire des petites initialisations.
NB : N'utilisez pas Enter() pour remplacer le constructeur.
* `void Leave(Ndk::StateMachine& fsm)` cette fonction fera le contraire de Enter(), elle fera ce qui est nécessaire pour que le state finisse son exécution courante dans de bonnes conditions.  
NB : Comme pour Enter(), n'utilisez pas Leave() pour remplacer le destructeur.

Les `Ndk::State` devront être gérés par des machines à états, représentées par la classe `Ndk::StateMachine`. 

Notre premier state, je vais l'appeler ... (je sais, c'est un nom très original !) `FirstState` mais, bien évidemment, vous l'appelez comme vous le voulez, tant que le nom a un sens :stuck_out_tongue:)

``` cpp
#include <NDK/State.hpp>

class FirstState : public State 
{
public:
    void Enter(Ndk::StateMachine& fsm) override;
    void Leave(Ndk::StateMachine& fsm) override;
    bool Update(Ndk::StateMachine& fsm, float elapsedTime) override;
};
```
``` cpp
#include "FirstState.hpp"
#include <NDK/StateMachine.hpp>

void FirstState::Enter(Ndk::StateMachine& fsm) 
{ 
}

void FirstState::Leave(Ndk::StateMachine& fsm) 
{
}

bool FirstState::Update(Ndk::StateMachine& fsm, float elapsedTime) 
{
    return true;
}
```

A priori, rien n'est perturbant dans ce code. Mettez ça dans un dossier State, histoire d'être cohérent avec ce que l'on fait. Donnez leur un nom (dans mon cas, FirstState.hpp et FirstState.cpp, je sais, je suis la personne la plus fantaisiste du monde !).  
Maintenant, place au StateMachine. Dans son constructeur, il prend un `std::shared_ptr<Ndk::State>` en paramètre, ce qui nous oblige à dynamiquement allouer le premier state afin de bénéficier du polymorphisme, et d'en avoir au moins un à disposition.  
Je suis tranquille, j'ai mon FirstState :stuck_out_tongue: .

``` cpp
#include "States/FirstState.hpp"
#include <NDK/Application.hpp>
#include <NDK/StateMachine.hpp>
#include <NDK/State.hpp>

#include <cstdlib>

int main() 
{
    Ndk::Application app;
    
    /* quelques initialisations ... */
    
    // states
    auto firstState{ std::make_shared<FirstState>() };
    Ndk::StateMachine fsm{ firstState };
    while (app.Run()) 
    {
        if (!fsm.Update(app.GetUpdateTime())) 
        {
            /* Gestion d'erreur si besoin */
            return EXIT_FAILURE; /* EXIT_SUCCESS si c'est juste la fin du jeu */
        }
    }
    
    return EXIT_SUCCESS;
}
```
Dans ce code, on créé d'abord le state, puis on la donne à la machine à états. Et dans une boucle, on appelle la fonction membre Run() de `Ndk::Application`, rien de surprenant.  
Ce qui est plus intéressant à observer, c'est le `fsm.Update(app.GetUpdateTime())`. On appelle Update() de la machine à états et en interne, cette fonction appelle Update() de l'état actuel. Quand vous demandez un changement de state via la fonction `ChangeState(std::shared_ptr<State>)`, elle appelle `Leave()` de l'ancien state et appelle `Enter()` du nouveau.
Si vous vous demandez quand le tout premier Enter() (du premier state) est appelé, c'est fait lors de la construction de la machine à états. Pour le Leave() du dernier state, c'est lors de la destruction de la machine.

## Plusieurs states
Dans un jeu un minimum sérieux, vous aurez très rarement (quasiment jamais en fait) qu'un seule state à gérer. A coup sûr, vous aurez 2, 3, 8 ou même 1880 states à gérer (bon, dans ce cas, vous bossez vraiment dans un gros jeu). Il vous faut donc une manière d'en gérer plusieurs. 

En effet, il faut d'abord un contexte, afin que votre jeu (ou pas ?) sache qui il est et où il en est. Ce sera le moyen de faire "communiquer" les différents états (= state) entre eux. L'idée du contexte se résume grosso modo à une structure/classe qui contiendra les données principales du jeu. Si besoin, on peut aussi y mettre les Ndk::State.

Supposons que nous avions créé 3 states (oui, bon, FirstState, SecondState, ThirstState, mais vous savez que mon imagination est des plus développées alors ne vous étonnez pas :-° ) de la même manière que la partie précédente, pour stocker ces states, vous pouvez directement les mettre dans la structure de donnée. Pour des raisons de propreté, j'ai tendance à mettre les états dans une sous-structure, mais vous faite comme vous voulez :

``` cpp
struct StateData 
{
    struct GamesStates
    {
        FirstState state1; // N'hésitez pas à donner des noms plus clairs
        SecondState state2;
        ThirdState state3;
    } states;
    // Il peut être intéressant de rajouter une référence vers la fenêtre ou l'application
};
```
(dans cette structure `StructData`, vous pouvez également stocker d'autres informations qui seront partagées par plusieurs states, comme les données de personnages, ou autre)

Vous n'êtes pas obligé de définir directement les states dans la structure, vous pouvez passer par des références, ou mêmes des pointeurs intelligents si vous trouvez cela plus souple.

Cette structure sera envoyée (par référence bien évidemment) à toutes les classes filles de Ndk::State (via les constructeurs, une fonction membre, ...)

Ainsi, le code de FirstState devient : 
``` cpp
#include "StateData.hpp" 
#include <NDK/State.hpp>
#include <functionnal>

class FirstState : public Ndk::State 
{
public:
    FirstState(StateData& stData);
    
    void Enter(Ndk::StateMachine& fsm) override;
    void Leave(Ndk::StateMachine& fsm) override;
    bool Update(Ndk::StateMachine& fsm, float elapsedTime) override;
private: 
    std::reference_wrapper<StateData> m_stateData; 
};
```
``` cpp
#include "FirstState.hpp"
#include <NDK/StateMachine.hpp>

FirstState::FirstState(StateData& stData) : m_stateData{ stData }
{
}

void FirstState::Enter(Ndk::StateMachine& fsm) 
{ 
}

void FirstState::Leave(Ndk::StateMachine& fsm) 
{
}

bool FirstState::Update(Ndk::StateMachine& fsm, float elapsedTime) 
{
    return true;
}
```

Maintenant, nous sommes en mesure de changer très facilement d'état. Vous aurez un élément déclencheur, un **trigger**, qui sera synonyme d'un changement d'état. Pensez à un timer avant une mort imminente, un changement de carte dans un jeu ou cliquer sur un bouton dans un menu.

``` cpp
bool FirstState::Update(Ndk::StateMachine& fsm, float elapsedTime) 
{
    if (trigger_second_state)
        fsm.ChangeState(m_stateData.secondState);
    else if (trigger_third_state)
        fsm.ChangeState(m_stateData.thirdState);
    return true;
}
```

Ceci devrait convenir à la majorité des usages mais certaines personnes seraient intéressées par une autre propriété de notre StateMachine, il s'agit en réalité d'un [**automate à pile**](https://fr.wikipedia.org/wiki/Automate_%C3%A0_pile). Le principal intérêt d'une telle machine est qu'elle permet d'avoir plusieurs états actifs en même temps et de permettre une certainte flexibilité au niveau du comportement. Je m'explique, imaginez que vous ayez un état qui représente l'état du jeu et un autre qui représente un menu de jeu. Il vous sera possible de faire quelque chose dans ce genre:

``` cpp
bool GameState::Update(Ndk::StateMachine& fsm, float elapsedTime) 
{
    if (fsm.IsTopState(this)) // If you want to make a dark souls-like, remove this condition ;-)
        world.Update(elapsedTime);
    if (menu_should_open) // Press on escape for example
        fsm.PushState(m_stateData.secondState);

    return true;
}

bool MenuState::Update(Ndk::StateMachine& fsm, float elapsedTime) 
{
    menuWorld.Update(elapsedTime);
    if (menu_should_close) // Press on escape for example
        fsm.PopState();

    return true;
}
```

## Conclusion

Voilà, on espère que ce tutoriel vous aura donné des idées afin de mieux structurer votre code. Que vous aurez toutes les clefs en main afin de mieux comprendre les tenants et aboutissants de ces problématiques qui peuvent se révéler cruciales. Bien sûr, il est encore possible d'améliorer le modèle en rajoutant de la communication lors des transitions ou d'avoir des contrôles plus fins sur ceux-ci mais les fonctionnalités existantes devraient couvrir la majorité des cas d'utilisation. N'hésitez pas à contribuer !

Tutoriel réalisé par [Ilearn(32)](https://github.com/Ilearn32) et complété par [Gawaboumga](https://github.com/Gawaboumga)