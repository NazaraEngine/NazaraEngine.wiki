# ⚠️ Cette page wiki concerne une ancienne version du moteur (branche legacy), elles sont gardées à titre informatif mais ne sont pas à jour pour la version actuelle de Nazara  

Note: Ce tutoriel n'est pas très complet, le [tutoriel 02](https://github.com/DigitalPulseSoftware/NazaraEngine/wiki/(FR)-Tutoriel:-%5B02%5D-Gestion-des-%C3%A9v%C3%A9nements) explique tout en détail

### Pré-requis

- Une version suffisamment récente de Nazara (la 0.3 suffira, mais n'hésitez pas à utiliser la dernière version)  
- De bonnes bases avec (il est préférable de consulter les autres tutoriels avant celui ci)

### C'est parti !
Pour utiliser l'event handler de notre Nz::RenderWindow, il faut d'abord le récupérer...  
```cpp
auto& eventHandler = window.GetEventHandler();
```  
Ensuite, pour le connecter, c'est très simple !  
```cpp
eventHandler.OnKeyPressed.Connect([] (const Nz::EventHandler*, const Nz::WindowEvent::KeyEvent& e)
{
    // Code à exécuter ici
});
```  
Cependant, avec ce code, on n'utilise pas de connexion guard, ce qui veut dire que la connexion ne sera pas détruite si l'un des deux objets est détruit ! Par exemple, en connectant à une fonction d'un objet détruit.  
  
Nous allons donc le déclarer avec la macro NazaraSlot  
```cpp
NazaraSlot(Classe, Signal, NomDuSlot);
```  
Donc, comme ça:  
```cpp
NazaraSlot(Nz::EventHandler, OnKeyPressed, windowKeyPressEvent);
```  
Il ne reste plus qu'à le connecter !  
```cpp
windowKeyPressEvent.Connect(eventHandler.OnKeyPressed,
[] (const Nz::EventHandler*, const Nz::WindowEvent::KeyEvent& event)
{
    // Votre code
});
```  
Pour le connecter à une fonction d'une classe:  
```cpp
windowKeyPressEvent.Connect(eventHandler.OnKeyPressed, pointeurSurObjet, &ClasseDeLObjet::Fonction);
```  
Le prototype de la fonction doit avoir le même format que la lambda précédente.

­- Fait par [S6066](https://github.com/S6066)