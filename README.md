---
title: "2.5 Python - Dictionaries Introduction"
description: "Familiarise-toi avec les dictionnaires en Python et leurs méthodes keys(), values() et items(), à travers des exercices d'introduction."
show_toc: true
---

## Introduction

En python, les **Dictionnaires** sont un type d'objet très utilisés, comme les différents types d'objets que tu connais déjà.  
Les dictionnaires ont donc leur propres spécificités, également leurs propres méthodes.

## Objectifs

- ✅ Se familiariser avec les dictionnaires en Python.
- ✅ Réaliser des exercices introductifs pour comprendre les bases des dictionnaires.
- ✅ Préparer le terrain pour une utilisation plus avancée des dictionnaires dans les ressources suivantes.

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "2.4 Python - Les listes"](https://simplonco.github.io/data-2-4-python-les-listes/)

## Méthodes de dictionnaire

Tu vas te contenter ici d'exécuter des cellules de codes et expliquer ce qu'il se passe en répondant aux questions à l'écrit.  
Pour ce faire, tu vas devoir t'aider de la documentation que tu peux trouver sur internet.

Comme tu le verras, tu vas devoir trouver des informations sur le fonctionnement de:

* **.keys()**
* **.values()**
* **.items()**
* **boucles imbriquées**

## Challenge

Dans ce challenge tu vas t'entraîner à comprendre comment fonctionnent les dictionnaires.  
Crée une copie du notebook ci-après et réalise les missions qui s'y trouvent : [Python 2.5 - Dictionaries Introduction](https://colab.research.google.com/github/simplonco/data-2-5-python-dictionaries-introduction/blob/main/challenge.ipynb)

Tu trouveras aussi tous les exercices du notebook ci-dessous.

### Mission 1

Pour chaque cellule, exécute le code et réponds à la question avant de passer à la suivante.

```python
people = {"Gontran": 23,
          "Jason": 42,
          "Ayoub": 27}


for i in people:
  print(i)
```

#### Question 1.1

À quoi correspond `i` ? Pour répondre, tu dois utiliser les termes « clés » et « valeurs ».

```python
for i in people.keys():
  print(i)
```

```python
for i in people.values():
  print(i)
```

#### Question 1.2

À quoi correspond `i` dans la boucle avec `.keys()` (avant-dernière cellule) ?  
À quoi correspond `i` dans la boucle avec `.values()` (dernière cellule) ?

```python
for i in people.items():
  print(i)
```

#### Question 1.3

Comment s'appelle le type des objets renvoyés ici ?

```python
for i, age in people.items():
  print(age)
```

#### Question 1.4

Ici, je peux récupérer l'âge des personnes. Comment pourrais-je récupérer leurs noms ?

### Mission 2

```python
people = {"Gontran": 23,
          "Jason": 42,
          "Ayoub": "27",
          "Léo": [10,20,30],
          "Rosario": {"Juan": 3,
                      "Camelia": 6}}


for i in people.values():
  print(type(i))
```

#### Question 2.1

Le code ci-dessus me permet-il de confirmer que je peux avoir des valeurs de types différents dans un dictionnaire ?

#### Question 2.2

Puis-je avoir des clés de types différents dans un dictionnaire ?

```python
people["Ayoub"] = int(people["Ayoub"])

for i in people.values():
  print(type(i))
```

#### Question 2.3

Qu'est-ce que le code ci-dessus m'a permis de faire ?

### Mission 3

```python
groups = {"groupe_1": ["Lam", "Ghizlaine", "Khaled", "Florian"],
          "groupe_2": ["Lucile", "Mbaye", "Cécile", "Rohan"],
          "groupe_3": ["Agathe", "Charlotte", "Charles", "Maxime"],
          "groupe_4": ["Gaelle", "Linh", "Meral"]}


for i in groups.values():
  print(i)
```

#### Question 3.1

Quel est le type de chaque valeur ?  
Comment puis-je entrer dans chaque liste ?

```python
for i in groups.values():
  for v in i:
    print(v)
```

#### Question 3.2

Comment suis-je entré dans chaque liste ?  
Prends le temps d'expliquer ton raisonnement pour répondre à cette question.

### Critères de réussite

* Les exercices ont été correctement codés

---

[Voir la solution](solution){:.alert-info}
