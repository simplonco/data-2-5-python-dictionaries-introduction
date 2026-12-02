---
title: "2.5 Python - Dictionaries Introduction - Solution"
description: "Familiarise-toi avec les dictionnaires en Python et leurs méthodes keys(), values() et items(), à travers des exercices d'introduction."
show_toc: true
parent: "2.5 Python - Dictionaries Introduction"
---

Voici une proposition de réponse pour chaque question du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-2-5-python-dictionaries-introduction/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton explication est juste, elle est tout aussi valable !

## Mission 1

### Question 1.1

> À quoi correspond `i` ? Pour répondre, tu dois utiliser les termes « clés » et « valeurs ».

Quand on parcourt directement un dictionnaire avec `for i in people`, `i` prend successivement chaque **clé** du dictionnaire : `"Gontran"`, `"Jason"` puis `"Ayoub"`. Les **valeurs** ne sont pas affichées, mais on peut les retrouver à partir de la clé :

```python
people = {"Gontran": 23,
          "Jason": 42,
          "Ayoub": 27}

for i in people:
  print(i, "->", people[i])   # people[i] : la valeur associée à la clé i
```

### Question 1.2

> À quoi correspond `i` dans la boucle avec `.keys()` (avant-dernière cellule) ?  
> À quoi correspond `i` dans la boucle avec `.values()` (dernière cellule) ?

- Avec `.keys()`, `i` correspond aux **clés** du dictionnaire (les prénoms). C'est le même résultat que de parcourir directement le dictionnaire.
- Avec `.values()`, `i` correspond aux **valeurs** du dictionnaire (les âges).

La méthode utilisée dans la boucle choisit donc ce que l'on parcourt.

### Question 1.3

> Comment s'appelle le type des objets renvoyés ici ?

Avec `.items()`, chaque `i` est un **tuple** (type `tuple`) qui regroupe une clé et sa valeur, par exemple `('Gontran', 23)`. Tu découvriras les tuples en détail dans la ressource suivante.

```python
for i in people.items():
  print(i, type(i))
```

### Question 1.4

> Ici, je peux récupérer l'âge des personnes. Comment pourrais-je récupérer leurs noms ?

Avec `for i, age in people.items()`, chaque tuple est « déballé » dans deux variables : `i` reçoit la clé (le nom) et `age` la valeur. Il suffit donc d'afficher `i`. Avec un nom de variable plus parlant :

```python
for nom, age in people.items():
  print(nom)
```

## Mission 2

### Question 2.1

> Le code ci-dessus me permet-il de confirmer que je peux avoir des valeurs de types différents dans un dictionnaire ?

Oui. Le code affiche des valeurs de type `int`, `str`, `list` et même `dict` dans le même dictionnaire.

### Question 2.2

> Puis-je avoir des clés de types différents dans un dictionnaire ?

Oui, des clés de types différents peuvent cohabiter dans un même dictionnaire :

```python
mixed_keys = {"Gontran": 23, 7: "sept", 3.5: "trois et demi"}

for cle in mixed_keys:
  print(cle, type(cle))
```

Attention cependant : une clé doit être d'un type qu'on ne peut pas modifier (comme `str`, `int` ou `float`). Une liste, elle, ne peut pas servir de clé :

```python
bad_keys = {["Gontran", "Jason"]: 23}
```

Ce code provoque l'erreur `TypeError: unhashable type: 'list'`.

### Question 2.3

> Qu'est-ce que le code ci-dessus m'a permis de faire ?

Il a converti la valeur associée à la clé `"Ayoub"` de la chaîne `"27"` (type `str`) en nombre entier `27` (type `int`), grâce à la fonction `int()`, puis il a remplacé l'ancienne valeur par la nouvelle. Le deuxième affichage des types le confirme : `<class 'int'>` au lieu de `<class 'str'>`. Comme l'âge est maintenant un nombre, on peut calculer avec :

```python
age = "27"
print(type(age))
age = int(age)
print(type(age))
print(age + 1)
```

## Mission 3

### Question 3.1

> Quel est le type de chaque valeur ?  
> Comment puis-je entrer dans chaque liste ?

Chaque valeur du dictionnaire `groups` est une **liste** (type `list`) de prénoms :

```python
groups = {"groupe_1": ["Lam", "Ghizlaine", "Khaled", "Florian"],
          "groupe_2": ["Lucile", "Mbaye", "Cécile", "Rohan"],
          "groupe_3": ["Agathe", "Charlotte", "Charles", "Maxime"],
          "groupe_4": ["Gaelle", "Linh", "Meral"]}

for i in groups.values():
  print(type(i))
```

Pour entrer dans chaque liste, il faut une **deuxième boucle**, placée à l'intérieur de la première : c'est une boucle imbriquée.

### Question 3.2

> Comment suis-je entré dans chaque liste ?  
> Prends le temps d'expliquer ton raisonnement pour répondre à cette question.

Avec deux boucles imbriquées :

1. la première boucle parcourt les valeurs du dictionnaire : à chaque tour, `i` est l'une des listes de prénoms ;
2. la seconde boucle, à l'intérieur de la première, parcourt les éléments de cette liste : à chaque tour, `v` est un prénom, que l'on affiche.

La seconde boucle s'exécute entièrement pour chaque liste : on affiche donc d'abord tous les prénoms du groupe 1, puis ceux du groupe 2, etc. Avec des noms de variables plus parlants :

```python
for liste in groups.values():   # chaque valeur du dictionnaire : une liste
  for prenom in liste:          # chaque élément de cette liste : un prénom
    print(prenom)
```
