Ce tutoriel vous expliquera comment concevoir en quelques lignes à peine une application fenêtrée avec Nazara, disposant d'un monde régit par un ECS ainsi qu'un élément graphique.

Nous allons utiliser ici deux bibliothèques distinctes : Nazara Engine (Représenté par le namespace Nz) et Nazara Development Kit (NDK, représenté par le namespace Ndk).

Nous partirons de ce code de base, courant en C++:

```c++
    #include <iostream>
    
    int main()
    {
    	return EXIT_SUCCESS;
    }
```
Pour commencer, nous allons instancier un objet de type `Ndk::Application`, l'application représente la classe centrale du design de conception du NDK, et permet de gérer les fenêtres et _mondes_ de notre projet.

```c++
    #include <NDK/Application.hpp>
    #include <iostream>
    
    int main()
    {
    	Ndk::Application application;
    	return EXIT_SUCCESS;
    }
```

**Attention:** Cette classe, bien qu'instanciée par l'utilisateur, ne peut exister qu'en un seul et unique exemplaire à un moment donné du programe.

_Note: Il vous est également possible d'hériter de la classe Ndk::Application pour concevoir votre propre classe personnalisée._

L'application est également la classe qui va initialiser et libérer le moteur, implicitement, lors de sa création et destruction.