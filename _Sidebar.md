# Cumpilator - Le meilleur compilateur de C du monde

## Comment fonctionne un compilateur ?

Un compilateur est un programme qui prend en entrée un fichier source et qui produit en sortie un fichier exécutable. Pour cela, il effectue plusieurs étapes :

1. **Analyse lexicale** : le compilateur découpe le fichier source en une suite de lexèmes (ou tokens). Par exemple, le code `int a = 42;` sera découpé en 5 lexèmes : `int`, `a`, `=`, `42` et `;`.
2. **Analyse synthaxique** : Le compilateur analyse la structure du code source et construit un arbre de syntaxe abstraite (AST). Par exemple, le code `int a = 42;` sera transformé en un arbre de syntaxe abstraite qui contient un noeud `int` qui a pour fils un noeud `a` et un noeud `42` qui a pour fils un noeud `=`. Le noeud `=` a pour fils un noeud `int` et un noeud `;`.
3. **Analyse sémantique** : Le compilateur vérifie que le code source est valide. Par exemple, le code `int a = 42;` est valide, mais le code `int a = a	;` ne l'est pas.
4. **Génération de code** : Le compilateur génère le code assembleur correspondant au code source. Par exemple, le code `int a = 42;` sera transformé en `mov eax, 42`.
5. **Optimisation** : Le compilateur optimise le code assembleur généré. Par exemple, le code `mov eax, 42` sera transformé en `mov eax, 2Ah`.
6. **Génération de l'exécutable** : Le compilateur génère l'exécutable à partir du code assembleur optimisé.
