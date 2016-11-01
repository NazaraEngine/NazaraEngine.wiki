## Introduction
Vous avez, avec les précédents tutoriels, appris à créer des objets, à les bouger dans l'espace, à les modifier, etc ... c'est génial. Cependant, ce n'est pas suffisant pour créer un jeu. Et si je vous demandais, par exemple, comment feriez-vous pour passez d'un menu de casse-brique au jeu ? De la ville à la forêt (comme dans Zelda) ?   
En faisant des fonctions qui représente chacune de ces states ? En vous débrouillant avec des if ?

Faut avouer que ces techniques ne sont pas géniale : les if feront de votre code une véritable pagaille pas maintenable, les fonctions du code non pas horrible mais difficile à maintenir, surtout quand une state peut déboucher sur plusieurs autres states, à force, ça devient du code peu propre. 

Mais du coup, quelle autre solution propre utiliser ?  
La réponse se trouve ... ici :smile: .  
Ce n'est pas forcément la _meilleure_ solution, elle a ses avantages et ses inconvénients. En revanche, elle a le mérite d'être plutôt facile à maintenir, certes un peu plus longue à mettre en place, mais bon, ce n'est pas avec quelques fichiers en plus que vous allez mourir de toute façon. :stuck_out_tongue: 

## Définition
J'ai parlé (et j'en parlerai durant tout le tuto) de state. Si vous ne savez pas ce que c'est, et bien ça tombe bien, je vais l'expliquer :stuck_out_tongue: .  
Par state, j'entends "un espace ou un état" du jeu. Si vous ne me comprenez pas, j'entends par "espace" que un bar est une state, une forêt est une state, etc ...  et "état" par un menu, et tout le tralala ...  
Et puis au pire, si encore, vous ne me comprenez pas, faites une recherche internet. :trollface:  

## Code
Assez de blabla, place au code :smile: !  
On a de la chance, Nazara représente les states via la classe abstraite `Ndk::State`. Vous l'avez deviné, il faut dériver de cette classe pour construire nos propres states, et redéfinir 3 fonctions virtuelles pures qui sont :
* `bool Update(Ndk::StateMachine &fsm, float elapsedTime)` qui sera appelée à chaque frame. Elle prend comme paramètre une référence sur la machine d'état, et le temps écoulé entre chaque frame (obtenue grâce à `GetUpdateTime()` de `Ndk::Application`. Vous êtes censé en retourner true pour dire que tout s'est bien passé et on continue, false pour arrêter le programme car il y a une erreur ou que le jeu s'est terminé. 
* `void Enter(Ndk::StateMachine &fsm)` comme une state peut-être appelée plusieurs fois, cette fonction fera ce qui est nécessaire à la state.  
NB: N'utilisez pas Enter() pour remplacer le constructeur.
* `void Leave(Ndk::StateMachine &fsm)` cette fonction fera le contraire de Enter(), elle fera ce qui est nécessaire pour que la state finisse son exécution dans de bonnes conditions.  
NB: Prévoyez le fait que une state puisse être appelée plusieurs fois et n'utilisez pas Leave() pour remplacer le destructeur. 

Les `Ndk::State` devrons être gérés par des machines d'états, représentés par la classe `Ndk::StateMachine`. 

Pour notre première state, je vais l'appeler ... (oups, je manque d'inspiration, on va dire `FirstState`, mais bien évidemment, vous l'appelez comme vous le voulez, tant que le nom a un sens :slightly_smiling_face:)

``` cpp
#include <NDK/State.hpp>

class FirstState : public State {
public:
    void Enter(Ndk::StateMachine &fsm) override;
    void Leave(Ndk::StateMachine &fsm) override;
    bool Update(Ndk::StateMachine &fsm, float elapsedTime) override;
};
```
``` cpp
#include "FirstState.hpp"
#include <NDK/StateMachine.hpp>

void FirstState::Enter(Ndk::StateMachine &fsm) {
}
void FirstState::Leave(Ndk::StateMachine &fsm) {
}
bool FirstState::Update(Ndk::StateMachine &fsm, float elapsedTime) {
    return true;
}
```

A priori, rien n'est perturbant dans ce code. Mettez ça dans un fichier .hpp et la définition dans un .cpp et nommez les (dans mon cas, FirstState.hpp et FirstState.cpp).  
Maintenant, place au StateMachine. Dans son constructeur, il prend un `shared_ptr<Ndk::State>` en paramètre, ce qui nous oblige à dynamiquement allouer la State, et d'avoir au moins une state à disposition.  
Je suis tranquille, j'ai ma FirstState :stuck_out_tongue: .

``` cpp
#include "States/FirstState.hpp"
#include <NDK/Application.hpp>
#include <NDK/StateMachine.hpp>
#include <NDK/State.hpp>

int main() {
    Ndk::Application app;
    
    /* quelques initialisations ... */
    
    // states
    auto firstState{ std::make_shared<FirstState>() };
    Ndk::StateMachine fsm{ firstState };
    while (app.Run()) {
        if (!fsm.Update(app.GetUpdateTime())) {
            /* Gestion d'erreur */
            return EXIT_SUCCESS;
        }
    }
    
    return EXIT_SUCCESS;
}
```
Dans ce code, on créé d'abords la state, puis on la donne à la machine d'état. Et dans une boucle, on appelle la fonction membre Run() de `Ndk::Application`, rien de surprenant.  
Ce qui  est plus intéressant de regarder, c'est le `fsm.Update(app.GetUpdateTime())`. On appelle Update() de la machine d'état et en interne, cette fonction, au départ, la première fois, appelle Enter() de la state, puis Update(). Quand vous demandez un changement de state via la fonction `ChangeState(std::shared_ptr<State>)`, elle appelle `Leave()` de l'ancienne state et appelle `Enter()` de la nouvelle.

Et le if, c'est au cas où la state à une erreur, on renvoie false et ça arrête tout, ou juste pour dire que c'est la fin du jeu :slightly_smiling_face: .
TODO: terminer

## Plusieurs states
TODO: S'y prendre avec plusieurs states

## Ressources partagées entre les states
TODO: Structure contenant les données de states partagées et mis en commun par les states

## Conclusion
TODO: Faire la conclusion

Fait par [Ilearn(32)](https://github.com/Ilearn32)