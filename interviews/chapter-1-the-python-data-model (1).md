# Chapter 1. The Python Data Model

## Fundamental Concepts

### Question 1
Expliquez ce qu'est le modèle de données Python et en quoi il est fondamental pour la "pythonicité" du code. Donnez des exemples concrets de la manière dont les méthodes spéciales (dunder methods) sont utilisées par l'interpréteur.

### Question 2
Quelle est la différence entre les méthodes spéciales `__repr__` et `__str__` ? Dans quel scénario privilégieriez-vous l'une par rapport à l'autre et pourquoi ?

### Question 3
Pourquoi la fonction `len()` est-elle une fonction intégrée plutôt qu'une méthode sur les objets en Python (par exemple, `collection.len()`) ? Quels sont les avantages de cette approche pour les types intégrés et les objets personnalisés ?

### Question 4
Comment les opérateurs arithmétiques comme `+` et `*` sont-ils implémentés pour les objets personnalisés en Python ? Expliquez le concept d'immutabilité et pourquoi il est important de retourner de nouvelles instances plutôt que de modifier les opérandes en place pour ces opérateurs.

### Question 5
Décrivez comment Python détermine la valeur booléenne (truthiness) d'un objet personnalisé. Quelles méthodes spéciales sont impliquées et dans quel ordre sont-elles consultées ?

---

## Practical Engineering Questions

### Question 6
Vous devez créer une classe `Deck` représentant un jeu de cartes. Expliquez comment vous utiliseriez le modèle de données Python pour faire en sorte que votre classe `Deck` se comporte comme une séquence standard, supportant `len()`, l'indexation, le slicing et l'itération.

### Question 7
Considérez une classe `Vector` 2D. Comment implémenteriez-vous l'addition de vecteurs (`+`) et la multiplication scalaire (`*`) en utilisant les méthodes spéciales ? Quelles sont les considérations importantes en termes de conception pour ces implémentations ?

### Question 8
Votre classe `Vector` actuelle ne gère pas la multiplication scalaire dans le cas où le scalaire est le premier opérande (par exemple, `2 * Vector(1, 2)`). Comment résoudriez-vous ce problème pour assurer la commutativité de la multiplication scalaire ?

---

## Design and Trade-offs

### Question 9
Discutez des avantages et des inconvénients de l'implémentation de méthodes spéciales pour surcharger des opérateurs (par exemple, `__add__`, `__mul__`). Quand est-il approprié de le faire, et quels sont les pièges à éviter pour maintenir un code clair et maintenable ?

### Question 10
Le chapitre mentionne que l'interpréteur Python prend un raccourci pour `len()` avec les types intégrés en C. Discutez des compromis entre la "pureté" d'un modèle objet où tout est une méthode et l'approche pragmatique de Python pour la performance des opérations courantes.

---

## Troubleshooting Scenarios

### Question 11
Un développeur junior a implémenté une classe personnalisée et s'attend à ce que l'opérateur `in` fonctionne, mais il reçoit une erreur. La classe n'implémente ni `__contains__` ni `__iter__`. Expliquez pourquoi l'erreur se produit et comment la résoudre.

### Question 12
Vous avez une classe `MyObject` et vous remarquez que `bool(MyObject())` renvoie toujours `True`, même si l'état interne de l'objet suggère qu'il devrait être "falsy". Comment débogueriez-vous et corrigeriez-vous ce comportement ?
```

chapter-1-the-python-data-model-answers.md