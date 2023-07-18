# Bot Discord en Python pour le lancement de dés avec TextX

Le bot Discord en Python est un outil pratique pour lancer des dés en utilisant la grammaire définie avec TextX. Il permet de créer des expressions complexes de lancement de dés avec des opérations mathématiques et des fonctions personnalisées. Les dés peuvent être exprimés en notation standard (par exemple, 1d6) ou en utilisant des fonctions pour des opérations plus avancées.

## Spécifications du Bot

Le bot Discord est écrit en Python et utilise TextX pour l'analyse syntaxique des expressions de dés. La grammaire pour les expressions de dés est définie comme suit :

```
"""
RollCommand:
    'roll' expr=DiceExpr 
;

DiceExpr: 
    (expr=FunctionCall | expr=Dice) (op=Operator value=/[0-9]+/)?
;

FunctionCall:
    name=FunctionName '(' params+=DiceExpr ')'
;

FunctionName:
    "sort" | "sum" | "max" | "min"| "mod"
;

Dice:
    num=/[0-9]+/'d'dice=/[0-9]+/
;

Operator: 
    '+' | '-'| '*'| '/'| '>'| '<'
;
"""
```

### Exemples d'utilisation

Voici quelques exemples d'utilisation du bot Discord :

1. Lancer un dé 6 faces :
   ```
   ?roll 1d6
   ```

2. Lancer un dé 20 faces et ajouter le résultat à un dé 6 faces :
   ```
   ?roll 1d20 + 1d6
   ```

3. Utiliser une fonction personnalisée pour obtenir la somme de deux dés 10 faces :
   ```
   ?roll sum(2d10)
   ```

4. Obtenir le résultat maximal de cinq dés 20 faces :
   ```
   ?roll max(5d20)
   ```

5. Lancer un dé 10 faces et un dé 20 faces, puis obtenir la somme des deux et la comparer à la somme de trois dés 20 faces :
   ```
   roll sum(1d10 + 1d20) > sum(3d20)
   ```

### Limitations

Le bot Discord a les limitations suivantes :

- Les opérations directes de dés (par exemple, 1d6 + 1d20 - 1d4) doivent toujours utiliser un nombre de dés égal à 1. Par conséquent, des opérations telles que 2d6 + 3d20 + 1d5 génèreront une exception.
- Les opérations utilisant des fonctions (par exemple, sum(2d6) + max(5d20)) peuvent utiliser un nombre quelconque de dés dans chaque fonction.
- Les opérateurs > et < permettent de filtrer les résultats des dés. Par exemple, 5d20 > 10 ne retournera que les dés ayant obtenu un résultat supérieur à 10.

Le bot Discord est une façon amusante et pratique de lancer des dés et d'effectuer des calculs complexes lors de jeux de rôle ou d'autres activités nécessitant des jets de dés. Avec sa grammaire flexible et sa prise en charge des fonctions personnalisées, il offre de nombreuses possibilités pour des opérations de dés avancées.