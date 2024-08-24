# ⚠️ Cette page wiki concerne une ancienne version du moteur (branche legacy), elles sont gardées à titre informatif mais ne sont pas à jour pour la version actuelle de Nazara  

# Introduction
Dans ce tuto, il sera considéré que le [Tutoriel 01](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel:-%5B01%5D-Hello-World) est lu et compris. La programmation en Lua ne sera pas expliqué, donc considéré aussi comme maîtrisé.

TODO : Expliquer utilisation language scripting dans un jeu (ou même application en général)

Une notion importante à aborder pour comprendre l'interfaçage est la pile d'exécution virtuelle.  
C'est comme cela que l'on va pouvoir indiquer des arguments, récupérer la valeur de retour des fonctions ou tout simplement modifier une variable dans le script.
On peut récupérer les éléments dans la piles avec des indices soit positif, qui permettent d'accéder à la base de la pile, ou soit négatifs, qui permetent d'accéder au sommet de la pile.  
Cependant, il faut bien faire attention à ne pas mettre la pile dans un état incohérent et donc créer des problèmes difficilement identifiable (mais si jamais on soupçonne cette erreur, la merveilleuse fonction [DumpStack](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/include/Nazara/Lua/LuaState.hpp#L82) de l'instance Lua va nous indiquer son état).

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
// Les deux moyens principaux pour charger un script:
if (!lua.ExecuteFromFile("script.lua")) // Depuis un fichier
{
  std::cerr << "Failes to load script \"script.lua\"": << lua.GetLastError() << std::endl;
  return EXIT_FAILURE;
}

if (!lua.Execute("print(\"Hello World!\")")) // Directement depuis le C++
{
  std::cerr << "Failes to load script \"script.lua\"": << lua.GetLastError() << std::endl;
  return EXIT_FAILURE;
}
```
Je pense que le code est assez explicite : l'instance Lua est crée, puis on charge de différentes manières le script. Si jamais il y a un problème, on affiche un message indiquant l'erreur (`GetLastError()`).

## Lire une variable Lua
Il faut tout d'abord savoir que pour accéder à (ou créer) une variable Lua, il faut la "push", c'est-à-dire empiler, pour la mettre au sommet de la pile. Après ça, pout ne pas la mettre dans un état incohérent, il ne faut surtout pas oublier de "pop" la variable hormis dans les cas où une fonction de l'instance appelé le fait pour vous.

La fonction qui permet d'empiler une variable est [`GetGlobal`](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/include/Nazara/Lua/LuaState.hpp#L95-96)
```cpp
lua.GetGlobal("var");
```
Maintenant, la variable Lua `var` est empilée à l'indice -1, donc le premier élément en partant du sommet de la pile, soit la dernière à partir de la base.  
Ensuite, on peut vérifier son type de différents moyens :  
```cpp
if (lua.GetType(-1) != Nz::LuaType_Integer) // Après avoir fait le GetGlobal
  std::cerr << "Invalid type for variable 'var' (Integer expected)" << std::endl;
  return EXIT_FAILURE;
}

// Ou directement à partir du GetGlobal qui retourne un Nz::LuaType :
if (lua.GetGlobal("var") != Nz::LuaType_Integer)
{
  std::cerr << "Invalid type for variable 'var' (Integer expected)" << std::endl;
  return EXIT_FAILURE;
}

lua.Pop(); // pop global var
```
Si le type de la variable `var` n'est pas un entier, on affiche une erreur puis on quitte. 
On peut noter qu'une nouvelle ligne est introduite : `lua.Pop(); // pop global var`. C'est cette fonction qui permet de pop la variable de la pile, et donc de la remettre dans un état cohérent.


#### Récupérer des simples variables
On peut récupèrer la valeur du type voulu avec les fonctions [`ToInteger`](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/include/Nazara/Lua/LuaState.hpp#L168) qui renvoie un long long, [`ToNumber`](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/include/Nazara/Lua/LuaState.hpp#L169) qui renvoie un double, [`ToBoolean`](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/include/Nazara/Lua/LuaState.hpp#L167) un booléen et [`ToString`](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/include/Nazara/Lua/LuaState.hpp#L171) une chaine de caractère.
```cpp
long long ll = lua.ToInteger(-1); // On récupère la valeur
```

Il y a aussi moyen via les fonctions [`CheckXXX`](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/include/Nazara/Lua/LuaState.hpp#L50-72) de récupérer une valeur de n'importe quel type (même de types personnalisés, comme par exemple `Nz::Vector2f`, à partir du moment qu'il est bind en Lua), et de lancer une erreur Lua si la variable n'est pas du bon type, ou renvoie la valeur par défaut pouvant être passé en argument : 
```cpp
lua.GetGlobal("ll"); // Il faut push la variable pour pouvoir utiliser les fonctions Check
long long ll = lua.CheckInteger(-1, 42); // Si la variable Lua 'll' n'existe pas, CheckInteger renverra '42'
lua.Pop(); // pop global ll

lua.GetGlobal("str");
Nz::String str = lua.CheckString(-1); // Conversion implicite de 'const char*' vers 'Nz::String'
lua.Pop(): // pop global str

lua.GetGlobal("vec");
int index = -1;
Nz::Vector2f vec = lua.Check<Nz::Vector2f>(&index);
lua.Pop(); // pop global vec
```
La plupart des lignes sont commentés donc comprehensibles, sauf la ligne 11.
Ici, nous passons un pointeur au lieu d'une simple valeur parce que les types personnalisés peuvent aller chercher plusieurs valeur Lua differentes, donc au final l'indice peut ne pas être la même qu'au début. (TODO: mieux expliquer)

#### Récupérer une table Lua

## Passer une variable à Lua
#### Passer une variable par copie
Il n'y a rien de plus simple :
```cpp
int i = 42;
bool b = true;
float f = 4.2f;
Nz::String str = "La grande question sur la vie, l'univers et le reste";

lua.PushGlobal("i", i);
lua.PushGlobal("b", b);
lua.PushGlobal("f", f);
lua.PushGlobal("str", str);
```
Et voilà ! La valeur de `i`, `b`, `f` et `str` sont accessible depuis Lua, mais attention, si on modifie la valeur en Lua, en C++, la valeur restera inchangée, puisqu'on lui donne une copie de la variable.

Il faut noter que `Nz::LuaInstance::PushGlobal` est juste un raccourci, voilà son contenu :
```cpp
Push(std::forward<T>(arg)); // (arg est de type T&&)
SetGlobal(name);
```


#### Passer un Handle de la variable
Pour éviter cela, Nazara a une classe bien pratique : [`Nz::ObjectHandle`](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/include/Nazara/Core/ObjectHandle.hpp) qui prend un objet qui doit hériter de [`Nz::HandledObject`](https://github.com/DigitalPulseSoftware/NazaraEngine/blob/master/include/Nazara/Core/HandledObject.hpp), mais cela signifie que seul les objets étant enfant de cette classe pourront avoir un `Handle` en Lua et éviter d'avoir une erreur de segmentation à cause de la durée de vie du pointeur/référence donné.

Il suffit de donner cet Handle au Lua pour que la magie opère :
```cpp
lua.PushGlobal("World", world.CreateHandle());
```
À partir de maintenant, on pourra créer une entité en Lua ainsi sans problème :
```lua
local entity = World:CreateEntity()
```
(TODO : Oops, parler du bind des classes de Nazara avant cette partie)

#### Modifier avec l'index lua
TODO: mieux expliquer  
On utilise Nz::LuaState::SetTable (https://www.lua.org/manual/5.3/manual.html#lua_settable) (et GetTable pour y accéder https://www.lua.org/manual/5.3/manual.html#lua_gettable)  
Exemple:
```lua
table_parente =
{
    {
        ...
    }
}
```
Ici la table dans `table_parente` est à l'index `1`. Ça veut dire que dans le code lua, on doit utiliser `table_parente[1]` pour y accéder  
Le code équivalent en C++ est:
```cpp
lua.GetGlobal("table_parente");
lua.PushInteger(1);
lua.GetTable();
```
Il ne faut surtout pas utiliser `lua.GetField("1");`, puisque ce code C++ correspondrait en lua à `table_parente["1"]` et non pas `[1]`  

Du coup, pour modifier la valeur de la table:
```cpp
lua.GetGlobal("table_parente");
lua.PushInteger(1);
lua.PushXXX(...)
lua.SetTable();
```
(SetTable a comme argument par défaut -2)

## Appeler une fonction depuis Lua
... 

## Appeler une fonction Lua
Pour utiliser `Push` (une fonction qui servira juste en dessous)

Il faut:
```cpp
#include <NDK/LuaAPI.hpp>
```
En Lua une fonction est une variable. 

Pour la récupérer il faut donc utiliser `GetGlobal`. 

Pour passer des paramètre à la fonction il faut les ajouter sur la pile dans l'ordre normal et donc utiliser `Push`. 
```cpp
lua.GetGlobal("maFonction");
lua.Push(arg1);
lua.Push(arg2);
```
Attention : il ne faut pas utiliser `PushGlobal` qui crée des variables !! 

Ensuite pour appeler la fonction il faut utiliser `Call` qui prend en paramètres le nombre d'arguments de la fonction et optionnellement le nombre de valeurs de retour. 
```cpp
lua.Call(2);
//ou encore :
lua.Call(2, 1);
```
Attention : la fonction `Call` libère la pile elle même, il ne faut donc surtout pas appeler `Pop` après `Call`!! 

Exemple : 
```cpp
lua.GetGlobal("print");
lua.Push("Hello World");
lua.Call(1, 0);
```
_Ardakaniz_