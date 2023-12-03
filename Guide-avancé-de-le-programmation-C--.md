# Guide Avancé de la programmation C++ Orientée Objet

Bienvenue dans ce guide avancé qui couvre en détail les aspects de la programmation orientée objet (POO) en C++. Ce guide s'adresse à des gens qui ont déjà une connaissance de la programmation en C et qui souhaitent apprendre la POO en C++.

C++ possède plusieurs fonctionnalités qui permettent de créer des composants réutilisables et flexibles autres que simplement les classes et les objets. Ce guide couvre ces fonctionnalités avancées, telles que la gestion de la mémoire, la programmation générique, la métaprogrammation, la surcharge d'opérateurs en passent les tests unitaires et le mocking.

## Table des matières

1. [Gestion de la Mémoire et Pointeurs Intelligents](#gestion-de-la-mémoire-et-pointeurs-intelligents)
2. [Programmation Générique](#programmation-générique)
3. [Métaprogrammation](#métaprogrammation)
4. [Opérateurs de Conversion et Surcharge](#opérateurs-de-conversion-et-surcharge)
5. [Classes, Objets et Héritage](#classes-objets-et-héritage)
6. [Classes Abstraites et Interfaces](#classes-abstraites-et-interfaces)
7. [Tests Unitaires et Mocking](#tests-unitaires-et-mocking)


## Gestion de la Mémoire et Pointeurs Intelligents

La gestion de la mémoire est cruciale en C++. Utilisez des pointeurs intelligents pour éviter les fuites mémoire.

### 1. `std::unique_ptr`

`std::unique_ptr` représente la propriété unique d'un pointeur.

```cpp
std::unique_ptr<MaClasse> monObjet = std::make_unique<MaClasse>();
```

Comparé à un pointeur brut, `std::unique_ptr` est plus sûr car il est impossible de copier un `std::unique_ptr`. Cependant, il est possible de le déplacer.

```cpp
std::unique_ptr<MaClasse> monObjet = std::make_unique<MaClasse>();
std::unique_ptr<MaClasse> monAutreObjet = std::move(monObjet);
```

Le fait de déplacer un `std::unique_ptr` transfère la propriété du pointeur. Cela signifie que `monObjet` ne pointe plus vers l'objet, mais `monAutreObjet` le fait.

C'est un inconvénient si vous souhaitez partager la propriété d'un pointeur. Dans ce cas, vous pouvez utiliser `std::shared_ptr`.

### 2. `std::shared_ptr`

`std::shared_ptr` permet à plusieurs pointeurs de partager la même ressource.

```cpp
std::shared_ptr<MaClasse> monObjet = std::make_shared<MaClasse>();
```

Chaque fois qu'un `std::shared_ptr` est créé, un compteur de référence est incrémenté. Lorsque le compteur de référence atteint zéro, la ressource est libérée.

```cpp
std::shared_ptr<MaClasse> monObjet = std::make_shared<MaClasse>();
std::shared_ptr<MaClasse> monAutreObjet = monObjet;
```

Dans l'exemple ci-dessus, `monObjet` et `monAutreObjet` partagent la même ressource. Lorsque `monObjet` est détruit, la ressource n'est pas libérée car `monAutreObjet` la détient toujours.

### 3. `std::weak_ptr`

`std::weak_ptr` est utilisé en conjonction avec `std::shared_ptr` pour éviter les références circulaires.

C'est la même chose qu'un `std::shared_ptr`, mais il ne maintient pas le compteur de référence. Cela signifie que la ressource peut être libérée même si un `std::weak_ptr` la détient.

```cpp
std::shared_ptr<MaClasse> monObjet = std::make_shared<MaClasse>();
std::weak_ptr<MaClasse> monAutreObjet = monObjet;
```

Dans l'exemple ci-dessus, `monObjet` et `monAutreObjet` partagent la même ressource. Lorsque `monObjet` est détruit, la ressource est libérée car `monAutreObjet` ne la détient pas.

### 4. std::move (C++11+)

`std::move` permet de déplacer la propriété d'un objet.

```cpp
MaClasse mc;
MaClasse mc2 = std::move(mc);
```

Cela permet de déplacer la propriété de `mc` vers `mc2`. Cela signifie que `mc` ne possède plus la propriété de l'objet.

### 5. std::forward (C++11+)

`std::forward` permet de transférer la propriété d'un objet.

```cpp
template <typename T>
void Methode(T&& param) {
    MaClasse mc = std::forward<T>(param);
}
```

Cela permet de transférer la propriété de `param` vers `mc`. Cela signifie que `param` ne possède plus la propriété de l'objet.

La différence entre `std::move` et `std::forward` est que `std::move` transfère toujours la propriété, tandis que `std::forward` transfère la propriété si l'objet est déplacé.

Par exemple, une expression E(a, b, ...), nous voulons que l'expression F(a, b, ...) soit équivalente. Cependant, si a, b, ... sont des objets déplaçables, nous voulons que l'expression F(a, b, ...) transfère la propriété des objets déplaçables.

```cpp
template <typename ... Args>
void F(Args&& ... args) {
    E(std::forward<Args>(args)...);
}
```

Maintenant, si a, b, ... sont des objets constants et non déplaçables. Nous voulons que l'expression F(a, b, ...) soit équivalente à l'expression E(a, b, ...).

```cpp
template <typename ... Args>
void F(const Args& ... args) {
    E(const_cast<Args&>(args)...);
}
```

Implémentation conceptuelle de `std::forward` :

```cpp
template <typename T>
T&& forward(typename std::remove_reference<T>::type& param) noexcept {
    return static_cast<T&&>(param);
}
```

Implémentation conceptuelle de `std::move` :

```cpp
template <typename T>
typename std::remove_reference<T>::type&& move(T&& param) noexcept {
    return static_cast<typename std::remove_reference<T>::type&&>(param);
}
```

La différence entre `std::move` et `std::forward` est que `std::move` transfère toujours la propriété, tandis que `std::forward` transfère la propriété si l'objet est déplacé.

## Programmation Générique

La programmation générique en C++ permet de créer des composants réutilisables et flexibles.

### 1. Modèles de Classe

Utilisez des modèles de classe pour créer des classes génériques.

```cpp
template <typename T>
class Conteneur {
    // ...
};
```

Cela permet de créer des classes qui peuvent être utilisées avec différents types.

```cpp
Conteneur<int> monConteneur;
Conteneur<std::string> monAutreConteneur;
```

### 2. Fonctions Modèles

Les fonctions modèles permettent d'écrire des fonctions génériques.

```cpp
template <typename T>
T addition(T a, T b) {
    return a + b;
}
```

Cela permet d'écrire des fonctions qui peuvent être utilisées avec différents types.

```cpp
int a = addition(1, 2);
double b = addition(1.5, 2.5);
```

### 3. Concepts (C++20+)

Les concepts permettent de définir des exigences sur les types génériques.

```cpp
template <typename T>
concept Entier = std::is_integral_v<T>;

template <Entier T>
T multiplication(T a, T b) {
    return a * b;
}
```

Cela permet d'écrire des fonctions qui peuvent être utilisées avec différents types qui satisfont les exigences.

```cpp
int a = multiplication(1, 2);
// double b = multiplication(1.5, 2.5); // Erreur de compilation
```

## Métaprogrammation

La métaprogrammation en C++ consiste à écrire du code qui manipule du code.

### 1. Templates de Fonctions

Utilisez des templates de fonctions pour effectuer des calculs à la compilation.

```cpp
template <int N>
int factorielle() {
    return N * factorielle<N - 1>();
}

template <>
int factorielle<0>() {
    return 1;
}
```

Cela permet d'écrire des fonctions qui sont évaluées à la compilation.

```cpp
int a = factorielle<5>(); // 120
``` 

L'avantage de la métaprogrammation est que le calcul est effectué à la compilation, ce qui permet d'obtenir des performances optimales.


### 2. `constexpr` (C++11+)

`constexpr` permet d'évaluer certaines expressions à la compilation.

```cpp
constexpr int carre(int x) {
    return x * x;
}
```

Cela permet d'écrire des fonctions qui peuvent être évaluées à la compilation.

```cpp
int a = carre(5); // 25
constexpr int b = carre(5); // 25
```

Comme pour les templates de fonctions, l'avantage de la métaprogrammation est que le calcul est effectué à la compilation, ce qui permet d'obtenir des performances optimales.

## Opérateurs de Conversion et Surcharge

La surcharge d'opérateurs permet de redéfinir le comportement des opérations pour les types personnalisés.

### 1. Surcharge d'Opérateurs Unaires

La surcharge d'opérateurs unaires permet de redéfinir le comportement des opérations unaires.

Donc avec une seule opérande.

```cpp
MaClasse operator-() const {
    // ...
}

MaClasse operator++() {
    // ...
}

MaClass mc;
mc++; // mc.operator++();
mc = -mc; // mc.operator-();
```

### 2. Surcharge d'Opérateurs Binaires

La surcharge d'opérateurs binaires permet de redéfinir le comportement des opérations binaires.

Donc avec deux opérandes.

```cpp
MaClasse operator+(const MaClasse& autre) const {
    // ...
}

MaClasse operator-(const MaClasse& autre) const {
    // ...
}

MaClass mc1;
MaClass mc2;
mc1 = mc1 + mc2; // mc1.operator+(mc2);
mc1 = mc1 - mc2; // mc1.operator-(mc2);
```

### 3. Opérateurs de Conversion

Utilisez les opérateurs de conversion pour convertir votre type vers un autre.

```cpp
operator int() const {
    // ...
}

MaClass mc;
int a = mc; // mc.operator int();
```
## Classes, Objets et Héritage

Les classes et les objets sont les éléments de base de la POO en C++. L'héritage permet de créer des classes qui héritent des propriétés d'autres classes.

### 1. Classes et Objets

Utilisez des classes et des objets pour créer des composants réutilisables et flexibles.

```cpp
class MaClasse {
public:
    int GetValeur() const {
        return valeur;
    }

    void SetValeur(int valeur) {
        this->valeur = valeur;
    }

private:
    int valeur;
};

MaClasse mc;
mc.SetValeur(5);
int a = mc.GetValeur(); // 5
```

Veuillez noter que les membres privés ne sont pas accessibles en dehors de la classe.

Mais éviter de faire de l'over-engineering. Si vous n'avez pas besoin de méthodes d'accès, ne les créez pas.

```cpp
class MaClasse {
public:
    int valeur;
};
```

#### 1.1. Constructeurs

Utilisez des constructeurs pour initialiser les membres d'une classe.

```cpp
class MaClasse {
public:
    MaClasse(int valeur) : valeur(valeur) {
        // ...
    }
private:
    int valeur;
};
```

Cela permet d'initialiser les membres d'une classe lors de sa création.

```cpp
MaClasse mc(5);
```

#### 1.2. Destructeurs

Utilisez des destructeurs pour libérer les ressources lorsqu'un objet est détruit.

```cpp
class MaClasse {
public:
    ~MaClasse() {
        free(valeur);
    }
private:
    int valeur;
};
```

Cela permet de libérer les ressources lorsqu'un objet est détruit.

```cpp
int main() {
    MaClasse mc; // mc est créé
    // ...
} // mc est détruit
```

### 2. Héritage

Utilisez l'héritage pour créer des classes qui héritent des propriétés d'autres classes.

```cpp
class A {
public:
    int valeurA;
};

class B : public A {
public:
    int valeurB;
};

B b;
b.valeurA = 5;
b.valeurB = 10;
```

Cela permet de créer des classes qui héritent des propriétés d'autres classes.

Le mot-clé `virtual` permet de créer des classes polymorphiques. Cela permet d'appeler les méthodes redéfinies des classes filles.

```cpp
class A {
public:
    virtual void MethodeA() {
        // ...
    }
};

class B : public A {
public:
    void MethodeA() override {
        // ...
    }
};
```

Le mot-clé `override` permet de redéfinir le comportement des méthodes d'une classe parente.

```cpp
class A {
public:
    virtual void MethodeA() {
        // ...
    }
};

class B : public A {
public:
    void MethodeA() override {
        // ...
    }
};

std::unique_ptr<A> a = std::make_unique<B>();   //Équivalent à A* a = new B(); mais avec pointeur intelligent
a->MethodeA(); // B::MethodeA()
```

#### 2.1. Héritage Multiple

Le C++ possède plusiers niveaux de protextion pour l'héritage multiple.

1. `public` : Les membres publics de la classe parente sont publics et disponibles dans n'importe quel scope. Les membres publics de la classe parente sont également publics dans les classes dérivées.
2. `protected` : Les membres publics et protégés de la classe parente sont protégés et disponibles seulement dans les classes dérivées. Les membres protégés de la classe parente sont également protégés dans les classes dérivées.
3. `private` : Les membres privés de la classe parente sont privés et disponibles seulement dans la classe parente.

```cpp
class A {
public:
    int valeurA;
protected:
    int valeurB;
private:
    int valeurC;
};

class B : public A {
public:
    void MethodeB() {
        valeurA = 5; // OK
        valeurB = 10; // OK
        valeurC = 15; // Erreur de compilation
    }
};

class C : protected A {
public:
    void MethodeC() {
        valeurA = 5; // OK
        valeurB = 10; // OK
        valeurC = 15; // Erreur de compilation
    }
};
```

#### 2.2. Héritage Virtuel

L'héritage virtuel permet d'éviter les ambiguités lors de l'héritage multiple.

```cpp
class A {
public:
    int valeurA;
};

class B : public virtual A {
public:
    int valeurB;
};

class C : public virtual A {
public:
    int valeurC;
};

class D : public B, public C {
public:
    void MethodeD() {
        valeurA = 5; // OK
        valeurB = 10; // OK
        valeurC = 15; // OK
    }
};
```

Le principes de l'héritage virtuel est que les classes filles partagent la même instance de la classe parente.

## Classes Abstraites et Interfaces

Les classes abstraites et les interfaces permettent de créer des classes qui ne peuvent pas être instanciées.

### 1. Classes Abstraites

Utilisez des classes abstraites pour créer des classes qui ne peuvent pas être instanciées.

```cpp
class A {
public:
    virtual void MethodeA() = 0;
    void MethodeB() {
        // ...
    }
private:
    int valeur;
};

class B : public A {
public:
    void MethodeA() override {
        // ...
    }
};
```

### 2. Interfaces

Utilisez des interfaces pour créer des classes qui ne peuvent pas être instanciées et qui ne possèdent pas de membres de données.

```cpp
class A {
public:
    virtual void MethodeA() = 0;
};

class B : public A {
public:
    void MethodeA() override {
        // ...
    }
};
```

La différence entre une classe abstraite et une interface est que la classe abstraite peut posséder des membres de données.

Une interface ne doit contenir que des méthodes virtuelles pures définissant un comportement.

## Tests Unitaires et Mocking

Assurez-vous que votre code est robuste en écrivant des tests unitaires et en utilisant le mocking.

### 1. Frameworks de Tests

Utilisez des frameworks tels que Google Test ou Catch pour écrire des tests unitaires.

### 2. Mocking avec Google Mock

Mockez des objets pour isoler le code sous test.

```cpp
class MaClasse {
public:
    virtual int GetValeur() const {
        // ...
    }
};

class MockMaClasse : public MaClasse {
public:
    MOCK_CONST_METHOD0(GetValeur, int());
};
```

Cela permet d'isoler le code sous test.

```cpp
TEST(MaClasseTest, TestGetValeur) {
    MockMaClasse mc;
    EXPECT_CALL(mc, GetValeur()).WillOnce(Return(5));
    int a = mc.GetValeur();
    ASSERT_EQ(a, 5);
}
```

Cela permet d'écrire des tests unitaires pour le code sous test.