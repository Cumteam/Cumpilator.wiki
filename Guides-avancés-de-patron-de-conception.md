# Guide avancé des patrons de conception C++

Bienvenue sur le guide avancé des patrons de conception C++.

Nous allons traiter ici de ce que sont les patrons de conceptions, de leur utilité, de leur mise en oeuvre et de leur utilisation.

Attention, ce guide est destiné à des personnes ayant déjà une bonne connaissance de la programmation orientée objet et du langage C++. Si vous n'avez pas ces connaissances, je vous invite à consulter le [guide de programmation orientée objet C++](https://github.com/Cumteam/Cumpilator/wiki/Guide-avanc%C3%A9-de-le-programmation-CPP).

## Table des matières

0. [Lexique](#lexique)
1. [Introduction](#introduction)
3. [Patrons de conception de création](#patrons-de-conception-de-création)
4. [Patrons de conception structurels](#patrons-de-conception-structurels)
5. [Patrons de conception comportementaux](#patrons-de-conception-comportementaux)

## Lexique

Un petit lexique des termes utilisés dans ce guide.

Orienté objet:
- **Classe**: Une classe est un modèle qui permet de créer des objets. Elle permet de définir les attributs et les méthodes d'un objet.
- **Objet**: Un objet est une instance d'une classe. Il est composé d'attributs et de méthodes.
- **Attribut**: Un attribut est une variable qui représente une caractéristique d'un objet.
- **Méthode**: Une méthode est une fonction qui représente un comportement d'un objet.

Ingénierie logicielle (plus d'infos [ici](https://github.com/Cumteam/Cumpilator/wiki/Guide-avanc%C3%A9-des-m%C3%A9thode-de-conception-propres)):
- **Principe de responsabilité unique**: Le principe de responsabilité unique dit qu'une classe ne doit avoir qu'une seule responsabilité.
- **Principe ouvert/fermé**: Le principe ouvert/fermé dit qu'une classe doit être ouverte à l'extension mais fermée à la modification.
- **Principe de substitution de Liskov**: Le principe de substitution de Liskov dit qu'une classe doit pouvoir être remplacée par ses sous-classes sans que cela ne change le comportement du programme.
- **Principe de ségrégation d'interface**: Le principe de ségrégation d'interface dit qu'une classe ne doit pas dépendre de méthodes dont elle n'a pas besoin.
- **Principe d'inversion de dépendance**: Le principe d'inversion de dépendance dit qu'une classe doit dépendre d'une abstraction et non d'une implémentation.

## Introduction

### Qu'est-ce qu'un patron de conception ?

Un patron de conception est une solution à un problème de conception récurrent. Il s'agit d'une description ou d'un modèle de solution à un problème qui peut être utilisé dans différentes situations.

### Pourquoi utiliser des patrons de conception ?

Les patrons de conception permettent de résoudre des problèmes de conception récurrents. Ils permettent de gagner du temps et de l'argent en évitant de réinventer la roue à chaque fois qu'un problème se pose.

### Quels sont les différents types de patrons de conception ?

1. **Patrons de conception de création.**
    Les patrons de conception de création permettent de créer des objets de différentes manières.
2. **Patrons de conception structurels.**
    Les patrons de conception structurels permettent de définir des relations entre les objets.
3. **Patrons de conception comportementaux.**
    Les patrons de conception comportementaux permettent de définir des comportements entre les objets.

### Lesquels utiliser pour un compilateur ?

1. **Patrons de conception de création**: Singleton, Factory et Abstract Factory, Builder, Prototype
2. **Patrons de conception structurels**: Adapter, Bridge, Composite
3. **Patrons de conception comportementaux**: Command, Iterator, Observer, Visitor

## Patrons de conception de création

Les patrons de conception de création permettent de créer des objets de différentes manières.

### Patron de conception de création : Singleton

![Alt text](https://refactoring.guru/images/patterns/content/singleton/singleton.png)

#### Problème initial

Le patron Singleton permet de répondre à 2 problèmes :

1. **Il permet de s'assurer qu'une classe n'a qu'une seule instance.**
    Cela peut être utile dans le cas où l'on souhaite que l'on ne puisse pas créer plusieurs instances d'une classe. Par exemple, si l'on souhaite créer une classe qui permet de gérer les logs, on ne souhaite pas pouvoir créer plusieurs instances de cette classe car cela n'aurait pas de sens.
2. **Il permet de fournir un point d'accès global à cette instance.**
    Cela peut être utile dans le cas où l'on souhaite pouvoir accéder à une instance de classe depuis n'importe où dans le code. Par exemple, si l'on souhaite créer une classe qui permet de gérer les logs, on souhaite pouvoir accéder à cette instance depuis n'importe où dans le code pour pouvoir logger des informations.

![Alt text](https://refactoring.guru/images/patterns/content/singleton/singleton-comic-1-fr.png)
Le client ne sait pas qu'il travaille toujours avec la même instance de classe. Il pense qu'il travaille avec plusieurs instances de classe.

#### Problème de responsabilité unique

Initialement, le patron de conception Singleton ne respecte pas le principe de responsabilité unique. En effet, il permet de créer une instance de classe et de fournir un point d'accès global à cette instance. Il ne respecte donc pas le principe de responsabilité unique qui dit qu'une classe ne doit avoir qu'une seule responsabilité.

#### Exemple d'utilisation
    
```cpp
#include <iostream>

class Singleton
{
public:
    static Singleton& getInstance()
    {
        static Singleton instance;
        return instance;
    }

    void doSomething()
    {
        std::cout << "Scoobydoo-bi-dOo" << std::endl;
    }

private:
    Singleton() {}
    Singleton(const Singleton&) = delete;
    Singleton& operator=(const Singleton&) = delete;
};

int main()
{
    Singleton::getInstance().doSomething();
    return 0;
}
```

#### Mise en oeuvre

- **Ajoutez un attribut statique pour stocker l'instance unique de Singleton.**
- **Déclarez une méthode de création publique statique pour obtenir l'instance unique de Singleton.**
- **Implémentez une "instanciation paresseuse" à l'intérieur de la méthode de création statique**. Elle permet de créer l'instance unique de Singleton uniquement si elle n'existe pas déjà.
- **Rendez le constructeur privé pour empêcher la création d'instances de Singleton.**
- **Parcourez le code pour trouver les points d'accès à l'instance unique de Singleton et remplacez-les par des appels à la méthode de création statique.**

#### Inconvénients

1. **Il est difficile de tester une classe qui utilise le patron Singleton.**
    En effet, il est difficile de tester une classe qui utilise le patron Singleton car il est difficile de mocker la classe Singleton.
2. **N'est pas propice au multithreading.**
    En effet, le patron Singleton n'est pas propice au multithreading car il n'est pas thread-safe. Il est possible d'implémenter le patron Singleton de manière thread-safe mais cela peut avoir un impact sur les performances.
3. **Ne respecte pas le principe de responsabilité unique.**
    En effet, le patron Singleton permet de créer une instance de classe et de fournir un point d'accès global à cette instance. Il ne respecte donc pas le principe de responsabilité unique qui dit qu'une classe ne doit avoir qu'une seule responsabilité.
4. **Masque souvent une mauvaise conception.**
    En effet, le patron Singleton est souvent utilisé pour masquer une mauvaise conception. Il est souvent utilisé pour créer une instance de classe et fournir un point d'accès global à cette instance alors qu'il serait plus judicieux de passer cette instance en paramètre de la classe qui en a besoin.
5. **Difficile à débugger.**
    En effet, le patron Singleton est difficile à débugger car il est difficile de savoir où est créée l'instance de classe et où est utilisée cette instance.

### Patron de conception de création : Factory

#### Problème initial

![Alt text](https://refactoring.guru/images/patterns/diagrams/factory-method/problem1-fr.png)
Imaginez nous avons un système logistique qui permet de gérer et que nous supposons initialement qu'un système de livraison par camion, par la suite quand nous voudrons ajouter un système de livraison par bateau, nous devrons modifier le code de notre système logistique. Cela passe par une refonte entière de toute la base de code. Cela peut être évité en utilisant le patron Factory.

Le patron Factory permet de répondre à 2 problèmes :

1. **Il permet de créer des objets sans avoir à connaître leur type.**
    Cela peut être utile dans le cas où l'on souhaite créer des objets sans avoir à connaître leur type. Par exemple, si l'on souhaite créer des objets de type `Transport` sans avoir à connaître leur type concret (`Plane`, `Boat`, `Truck`, etc.).

    ![Alt text](https://refactoring.guru/images/patterns/diagrams/factory-method/solution1.png)

2. **Il permet de créer des objets sans avoir à connaître leur implémentation.**
    Cela peut être utile dans le cas où l'on souhaite créer des objets sans avoir à connaître leur implémentation. Par exemple, si l'on souhaite créer des objets de type `Transport` et que l'on souhaite pouvoir changer l'implémentation de ces objets sans avoir à modifier le code qui les utilise.

    ![Alt text](https://refactoring.guru/images/patterns/diagrams/factory-method/solution2-fr.png)

#### Exemple d'utilisation

![Alt text](https://refactoring.guru/images/patterns/diagrams/factory-method/solution3-fr.png)

```cpp
#include <iostream>
#include <memory>

class Transport
{
public:
    virtual void deliver() = 0;
};

class Truck : public Transport
{
public:
    void deliver() override
    {
        std::cout << "Deliver by truck" << std::endl;
    }
};

class Boat : public Transport
{
public:
    void deliver() override
    {
        std::cout << "Deliver by boat" << std::endl;
    }
};

class Plane : public Transport
{
public:
    void deliver() override
    {
        std::cout << "Deliver by plane" << std::endl;
    }
};

class Logistic
{
public:
    virtual std::unique_ptr<Transport> createTransport() = 0;
};

class RoadLogistic : public Logistic
{
public:
    std::unique_ptr<Transport> createTransport() override
    {
        return std::make_unique<Truck>();
    }
};

class SeaLogistic : public Logistic
{
public:
    std::unique_ptr<Transport> createTransport() override
    {
        return std::make_unique<Boat>();
    }
};

class AirLogistic : public Logistic
{
public:
    std::unique_ptr<Transport> createTransport() override
    {
        return std::make_unique<Plane>();
    }
};

class Factory
{
public:
    static std::unique_ptr<Logistic> createLogistic(const std::string& type)
    {
        if (type == "road")
        {
            return std::make_unique<RoadLogistic>();
        }
        else if (type == "sea")
        {
            return std::make_unique<SeaLogistic>();
        }
        else if (type == "air")
        {
            return std::make_unique<AirLogistic>();
        }
        else
        {
            throw std::runtime_error("Unknown logistic type");
        }
    }
};

int main()
{
    try{
        auto logistic = Factory::createLogistic("road");
        auto transport = logistic->createTransport();
        transport->deliver();
    } catch (const std::runtime_error& e) {
        std::cout << "runtime error : " << e.what() << std::endl;
    } catch (const std::exception& e) {
        std::cout << "exception : " << e.what() << std::endl;
    } catch (...){
        std::cout << "Unknown error" << std::endl;
    }

    return 0;
}
```

#### Mise en oeuvre

- **Déclarez une interface commune pour tous les produits.**
- **Déclarez des classes concrètes pour chaque type de produit.**
- **Déclarez une classe Factory qui implémente une méthode de création pour chaque type de produit.**
- **Parcourez le code pour trouver les points d'accès à la classe Factory et remplacez-les par des appels à la méthode de création de la classe Factory.**

#### Avantages 

1. **Vous désolidarisez le créateur des produits concrets.**
    En effet, le créateur n'a pas besoin de connaître les produits concrets pour les créer.
2. **Respect du principe de responsabilité unique.**
    En effet, le créateur a pour responsabilité de créer des produits et les produits ont pour responsabilité de faire ce qu'ils sont censés faire.
3. **Respect du principe ouvert/fermé.**
    En effet, il est possible d'ajouter de nouveaux produits sans avoir à modifier le code du créateur.
4. **Respect du principe de substitution de Liskov.**
    En effet, les produits peuvent être remplacés par leurs sous-classes sans que cela ne change le comportement du créateur.
5. **Respect du principe d'inversion de dépendance.**
    En effet, le créateur dépend d'une abstraction et non d'une implémentation.

#### Inconvénients

1. **Le code peut devenir plus compliqué.**
    En effet, le code peut devenir plus compliqué car il faut créer des classes pour chaque type de produit.

## Patron de conception structurel

Les patrons de conception structurels permettent de définir des relations entre les objets.

### Patron de conception structurel : Adapter

![Alt text](https://refactoring.guru/images/patterns/content/adapter/adapter-fr.png)

#### Problème initial


Le patron Adapter permet de répondre à 2 problèmes :

1. **Il permet d'adapter une interface à une autre interface.**
    Cela peut être utile dans le cas où l'on souhaite adapter une interface à une autre interface. Par exemple, si l'on souhaite adapter une interface `Transport` à une interface `Vehicle`.

![Alt text](https://refactoring.guru/images/patterns/diagrams/adapter/problem-fr.png)

2. **Il permet d'adapter une implémentation à une autre implémentation.**
    Cela peut être utile dans le cas où l'on souhaite adapter une implémentation à une autre implémentation. Par exemple, si l'on souhaite adapter une implémentation `Truck` à une implémentation `Boat`.

#### Exemple d'utilisation
![Alt text](https://refactoring.guru/images/patterns/diagrams/adapter/solution-fr.png)

```cpp
#include <iostream>
#include <memory>

class Banque{
public:
    virtual void transfert_données_boursières_xml() = 0;
};

class BanqueA : public Banque{
public:
    void transfert_données_boursières_xml() override {
        std::cout << "Transfert de données boursières en XML" << std::endl;
    }
};

class BanqueB : public Banque{
public:
    void transfert_données_boursières_xml() override {
        std::cout << "Transfert de données boursières en XML" << std::endl;
    }
};

class Analyseur{
public:
    virtual void analyse_données_boursières_json() = 0;
};

class AnalyseurDeDonnéesBoursières : public Analyseur{
public:
    void analyse_données_boursières_json() override {
        std::cout << "Analyse de données boursières en JSON" << std::endl;
    }
};

class Adaptateur : public Banque{
public:
    Adaptateur(std::unique_ptr<Analyseur> analyseur) : analyseur(std::move(analyseur)) {}

    void transfert_données_boursières_xml() override {
        // Convertir les données XML en JSON
        analyseur->analyse_données_boursières_json();
    }

private:
    std::unique_ptr<Analyseur> analyseur;
};
```

#### Mise en oeuvre

- **Déclarez une interface cible.**
- **Déclarez une classe adaptee qui implémente l'interface cible.**
- **Déclarez une classe adapteur qui hérite de l'interface cible et qui contient une instance de l'interface adaptee.**
- **Implémentez les méthodes de l'interface cible en appelant les méthodes de l'interface adaptee.**

#### Avantages

1. **Respect du principe de responsabilité unique.**
    En effet, l'interface adapteur a pour responsabilité de convertir les données XML en JSON et l'interface adaptee a pour responsabilité de transférer les données JSON.
2. **Respect du principe ouvert/fermé.**
    En effet, il est possible d'ajouter de nouvelles implémentations de l'interface adaptee sans avoir à modifier le code de l'interface adapteur.
3. **Respect du principe de substitution de Liskov.**
    En effet, les implémentations de l'interface adaptee peuvent être remplacées par leurs sous-classes sans que cela ne change le comportement de l'interface adapteur.
4. **Respect du principe d'inversion de dépendance.**
    En effet, l'interface adapteur dépend d'une abstraction et non d'une implémentation.

#### Inconvénients

1. **Le code peut devenir plus compliqué.**
    La complexité générale du code augmente, car vous devez créer un ensemble de nouvelles classes et interfaces. Parfois, il est plus simple de modifier la classe du service afin de la faire correspondre avec votre code.

### Patron de conception structurel : Bridge

![alt_text](https://refactoring.guru/images/patterns/content/bridge/bridge.png)

#### Problème initial

1. **Il permet de séparer une abstraction de son implémentation.**
    Cela peut être utile dans le cas où l'on souhaite séparer une abstraction de son implémentation. Par exemple, si l'on souhaite séparer une classe `Shape` de ses implémentations `Circle` et `Square`.

#### Exemple d'utilisation

En partant du principe que vous avez une classe Shape

```cpp
class Shape
{
public:
    virtual void draw() = 0;
};
```

Et des classes Circle et Square qui héritent de Shape

```cpp
class Circle : public Shape
{
public:
    void draw() override
    {
        std::cout << "Draw circle" << std::endl;
    }
};

class Square : public Shape
{
public:
    void draw() override
    {
        std::cout << "Draw square" << std::endl;
    }
};
```

Maintenant, vous souhaitez ajouter des couleurs à vos formes. Vous allez devoir créer deux nouvelles classes

```cpp
class RedCircle : public Shape
{
public:
    void draw() override
    {
        std::cout << "Draw red circle" << std::endl;
    }
};

class RedSquare : public Shape
{
public:
    void draw() override
    {
        std::cout << "Draw red square" << std::endl;
    }
};
```

Dans le cas où nous avons plusieurs couleurs, nous allons devoir créer une classe pour chaque forme et chaque couleur. Cela peut vite devenir compliqué à maintenir.

![alt_text](https://refactoring.guru/images/patterns/diagrams/bridge/problem-fr.png?id=d2e672a9422dedeb1a3f9de811ec60db)

Nous créons alors une classe Color qui fera office de pont entre les formes et les couleurs.

![alt_text](https://refactoring.guru/images/patterns/diagrams/bridge/solution-fr.png?id=87f747bd967a5d5c03de44a57539e262)

```cpp
enum class ColorType
{
    RED,
    GREEN,
    BLUE
};

class Circle : public Shape
{
public:
    Circle(ColorType colorType) : colorType(colorType) {}

    void draw() override
    {
        std::cout << "Draw " << getColorName() << " circle" << std::endl;
    }
};

class Square : public Shape
{
public:
    Square(ColorType colorType) : colorType(colorType) {}

    void draw() override
    {
        std::cout << "Draw " << getColorName() << " square" << std::endl;
    }
};
```

#### Mise en oeuvre

- **Déclarez une interface pour l'abstraction.**
- **Déclarez une interface pour l'implémentation.**
- **Déclarez des classes concrètes qui implémentent l'interface d'implémentation.**
- **Déclarez des classes concrètes qui héritent de l'interface d'abstraction et qui contiennent une instance de l'interface d'implémentation.**
- **Implémentez les méthodes de l'interface d'abstraction en appelant les méthodes de l'interface d'implémentation.**

#### Avantages

- **Classes et application multiplateformes.**
    En effet, le patron Bridge permet de créer des classes et des applications multiplateformes.
- **Respect du principe de responsabilité unique.**
    En effet, l'interface d'abstraction a pour responsabilité de dessiner une forme et l'interface d'implémentation a pour responsabilité de dessiner une forme d'une certaine couleur.
- **Respect du principe ouvert/fermé.**
    En effet, il est possible d'ajouter de nouvelles implémentations de l'interface d'implémentation sans avoir à modifier le code de l'interface d'abstraction.
- **Respect du principe d'inversion de dépendance.**
    En effet, l'interface d'abstraction dépend d'une abstraction et non d'une implémentation.

#### Inconvénients

- **Le code peut devenir plus compliqué.**
    Dans le cas d'une classe très cohésive. En effet, le patron Bridge peut être trop complexe pour une classe très cohésive.

## Patron de conception comportemental

Les patrons de conception comportementaux permettent de définir des comportements entre les objets.

### Patron de conception comportemental : Command

![alt_text](https://refactoring.guru/images/patterns/content/command/command-fr.png)

#### Problème initial

Le patron Command permet de répondre à 2 problèmes :

1. **Il permet de séparer la logique métier de l'invocation.**
    Cela peut être utile dans le cas où l'on souhaite séparer la logique métier de l'invocation. Par exemple, si l'on souhaite séparer la logique métier de l'invocation d'une commande.

    ![alt_text](https://refactoring.guru/images/patterns/diagrams/command/problem1.png)

2. **Il permet de créer des commandes complexes à partir de commandes simples.**
    Cela peut être utile dans le cas où l'on souhaite créer des commandes complexes à partir de commandes simples. Par exemple, si l'on souhaite créer une commande complexe à partir de plusieurs commandes simples.

    ![alt_text](https://refactoring.guru/images/patterns/diagrams/command/problem2.png)

#### Exemple d'utilisation

```cpp
#include <iostream>
#include <memory>
#include <vector>

class Command
{
public:
    virtual void execute() = 0;
};

class Light
{
public:
    void on()
    {
        std::cout << "Light on" << std::endl;
    }

    void off()
    {
        std::cout << "Light off" << std::endl;
    }
};

class LightOnCommand : public Command
{
public:
    LightOnCommand(std::unique_ptr<Light> light) : light(std::move(light)) {}

    void execute() override
    {
        light->on();
    }

private:
    std::unique_ptr<Light> light;
};

class LightOffCommand : public Command
{
public:
    LightOffCommand(std::unique_ptr<Light> light) : light(std::move(light)) {}

    void execute() override
    {
        light->off();
    }

private:
    std::unique_ptr<Light> light;
};

class RemoteControl
{
public:
    void setCommand(std::unique_ptr<Command> command)
    {
        this->command = std::move(command);
    }

    void pressButton()
    {
        command->execute();
    }

private:
    std::unique_ptr<Command> command;
};
```

Ici nous avons une classe RemoteControl qui permet d'allumer et d'éteindre une lumière. Nous avons une classe Light qui permet d'allumer et d'éteindre une lumière. Nous avons une classe LightOnCommand qui permet d'allumer une lumière et une classe LightOffCommand qui permet d'éteindre une lumière.

#### Mise en oeuvre

- **Déclarez une interface pour les commandes.**
- **Déclarez des classes concrètes qui implémentent l'interface pour les commandes.**
- **Déclarez une classe qui contient une instance de l'interface pour les commandes.**
- **Implémentez les méthodes de l'interface pour les commandes en appelant les méthodes de l'instance de l'interface pour les commandes.**

#### Avantages

1. **Respect du principe de responsabilité unique.**
    En effet, l'interface pour les commandes a pour responsabilité d'exécuter une commande et les classes concrètes qui implémentent l'interface pour les commandes ont pour responsabilité d'exécuter une commande spécifique.
2. **Respect du principe ouvert/fermé.**
    En effet, il est possible d'ajouter de nouvelles implémentations de l'interface pour les commandes sans avoir à modifier le code de la classe qui contient une instance de l'interface pour les commandes.
3. **Respect du principe de substitution de Liskov.**
    En effet, les implémentations de l'interface pour les commandes peuvent être remplacées par leurs sous-classes sans que cela ne change le comportement de la classe qui contient une instance de l'interface pour les commandes.
4. **Respect du principe d'inversion de dépendance.**
    En effet, la classe qui contient une instance de l'interface pour les commandes dépend d'une abstraction et non d'une implémentation.
5. **Différé l'exécution d'une commande.**
    En effet, le patron Command permet de différer l'exécution d'une commande.
6. **Vous pouvez assembler plusieurs commande simples pour créer une commande complexe.**
    En effet, le patron Command permet de créer des commandes complexes à partir de commandes simples.

#### Inconvénients

1. **Le code sera plus long.**
    En effet, le code sera plus long car il faut créer une classe pour chaque commande.
2. **On peut vite tomber dans l'over-engineering.**
    En effet, on peut vite tomber dans l'over-engineering car il faut créer une classe pour chaque commande.

### Patron de conception comportemental : Iterator

![alt_text](https://refactoring.guru/images/patterns/content/iterator/iterator-en.png)

#### Problème initial

Le patron Iterator permet de répondre à 2 problèmes :
- **Masquer la structure interne d'une collection.**
    Cela peut être utile dans le cas où l'on souhaite masquer la structure interne d'une collection. Par exemple, si l'on souhaite masquer la structure interne d'un tableau.
    ![alt_text](https://refactoring.guru/images/patterns/diagrams/iterator/problem1.png)

- **Garantir un accès séquentiel aux éléments d'une collection.**
    Cela peut être utile dans le cas où l'on souhaite garantir un accès séquentiel aux éléments d'une collection. Par exemple, si l'on souhaite garantir un accès séquentiel aux éléments d'un tableau.
    ![alt_text](https://refactoring.guru/images/patterns/diagrams/iterator/problem2.png)

#### Exemple d'utilisation
    
```cpp
#include <iostream>

template <typename T>
class Iterator
{
public:
    virtual bool hasNext() = 0;
    virtual T next() = 0;
};

template <typename T>
class ArrayIterator : public Iterator<T>
{
public:
    ArrayIterator(T* array, int size) : array(array), size(size) {}

    bool hasNext() override
    {
        return index < size;
    }

    T next() override
    {
        return array[index++];
    }

private:
    T* array;
    int size;
    int index = 0;
};

template <typename T>
class Array
{
public:
    Array(T* array, int size) : array(array), size(size) {}

    Iterator<T>* createIterator()
    {
        return new ArrayIterator<T>(array, size);
    }
    
private:
    T* array;
    int size;
};

int main()
{
    int array[] = {1, 2, 3, 4, 5};
    Array<int> arrayWrapper(array, 5);
    Iterator<int>* iterator = arrayWrapper.createIterator();
    while (iterator->hasNext())
    {
        std::cout << iterator->next() << std::endl;
    }
    return 0;
}
```

#### Mise en oeuvre

- **Déclarez une interface pour les itérateurs.**
- **Déclarez des classes concrètes qui implémentent l'interface pour les itérateurs.**
- **Déclarez une interface pour les collections.**
- **Déclarez des classes concrètes qui implémentent l'interface pour les collections.**
- **Implémentez les méthodes de l'interface pour les collections en appelant les méthodes de l'interface pour les itérateurs.**

#### Avantages

1. **Respect du principe de responsabilité unique.**
    En effet, l'interface pour les itérateurs a pour responsabilité de parcourir une collection et les classes concrètes qui implémentent l'interface pour les itérateurs ont pour responsabilité de parcourir une collection spécifique.
2. **Respect du principe ouvert/fermé.**
    En effet, il est possible d'ajouter de nouvelles implémentations de l'interface pour les itérateurs sans avoir à modifier le code de la classe qui implémente l'interface pour les collections.
3. **Utilisation simultanée de plusieurs itérateurs.**
    En effet, il est possible d'utiliser simultanément plusieurs itérateurs.
4. **Vous pouvez arrêter et reprendre le parcours d'une collection.**
    En effet, il est possible d'arrêter et de reprendre le parcours d'une collection.

#### Inconvénients

1. **Utilisation exagérée si structure de données simple.**
    En effet, le patron Iterator est une solution exagérée si la structure de données est simple.
2. **Les itérateurs sont parfois moins efficaces que certines collections spécialisées.**
    En effet, les itérateurs sont parfois moins efficaces que certaines collections spécialisées.

## Comment savoir quel patron de conception utiliser ?

Posez-vous ces questions pour savoir si tel patron est adapté à tel situation :

### Patron de conception de création

- **Est-ce que je veux que ma classe n'ait qu'une seule instance ?**
    Si oui, utilisez le patron Singleton.
- **Est-ce que je veux pouvoir créer des objets sans avoir à connaître leur type ?**
    Si oui, utilisez le patron Factory.

### Patron de conception structurel

- **Est-ce que je veux pouvoir adapter une interface à une autre interface ?**
    Si oui, utilisez le patron Adapter.
- **Est-ce que je veux pouvoir adapter une implémentation à une autre implémentation ?**
    Si oui, utilisez le patron Bridge.

### Patron de conception comportemental

- **Est-ce que je veux pouvoir séparer la logique métier de l'invocation ?**
    Si oui, utilisez le patron Command.
- **Est-ce que je veux pouvoir garantir un accès séquentiel aux éléments d'une collection ?**
    Si oui, utilisez le patron Iterator.
