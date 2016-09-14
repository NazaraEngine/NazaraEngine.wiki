# Introduction
Dans ce tuto, il sera considéré que le [Tutoriel 01](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel-01---Hello-World) est lu et compris et la programmation en Lua ne sera pas expliqué, donc considéré aussi comme maîtrisé.

TODO : Expliquer utilisation language scripting dans un jeu (ou même application en général)

Une notion importante à aborder pour comprendre l'interfaçage est la pile d'exécution virtuelle.  
C'est comme cela que l'on va pouvoir indiquer des arguments, récupérer la valeur de retour des fonctions ou tout simplement modifier une variable dans le script.  
Cependant, il faut bien faire attention à ne pas mettre la pile dans un état incohérent et donc créer des problèmes difficilement identifiable (mais si jamais on soupçonne cette erreur, la merveilleuse fonction [DumpStack](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/include/Nazara/Lua/LuaInstance.hpp#L80) de l'instance Lua va nous indiquer son état).

# Code de base
Comme nous avons seulement besoin du module NazaraLua (qui inclu le module NazaraCore), nous n'allons pas utiliser le Ndk, donc par la même occasion `Ndk::Application`.  
Nous sommes donc contraint d'initialiser le moteur nous même via `Nz::Initializer`:
```cpp
#include <Nazara/Core.hpp>
#include <Nazara/Lua.hpp>
#include <iostream>

int main() // TODO indent. => tabulations
{
  Nz::Initializer<Nz::Lua> nazara;
  if (!nazara)
  {
    std::cerr << "Failes to initialize Nazara, see NazaraLog.log for further informations." << std::endl;
    return EXIT_FAILURE;
  }
  
  // Code ici
  return EXIT_SUCCESS;
}
```

# Codons !
## Création et chargement d'un script Lua
Tout l'environnement Lua est géré par la classe `Nz::LuaInstance`.
```cpp
Nz::LuaInstance lua;
// Différents moyens de charger un script:
if (!lua.LoadFromFile("script.lua")) // Depuis un fichier
{
  std::cerr << "Failes to load script \"script.lua\"": << lua.GetLastError() << std::endl;
  return EXIT_FAILURE;
}

if (!lua.Execute(R"(print("Hello World!"))")) // Directement depuis le C++
{
  std::cerr << "Failes to load script \"script.lua\"": << lua.GetLastError() << std::endl;
  return EXIT_FAILURE;
}

/* Autres façons... */
```
Je pense que le code est assez explicite : l'instance Lua est crée, puis on charge de différentes manières le script. Si jamais il y a un problème, on affocje un message indiquant l'erreur (`GetLastError()`).

## Lire une variable Lua
...

## Passer une variable à Lua
...

## Appeler une fonction depuis Lua
...

## Appeler une fonction Lua
...

_Ardakaniz_