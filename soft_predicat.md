Le soft predicat essaie de regrouper des requêtes que l'utilisateur pourrai souvent utilisé et leur donner un sens plus cru (raw_predicat).

## REQUIREMENTS

Tenter de faire en sorte à ce qu'on puisse ajouter de nouvelle macro pour cela.
Créer une liste de macro de transformation

[soft_predicat_exemples](soft_predicat_exemples)

## soft sub functions

Le langage a la forme:

```
[function_name] [param1] [param2] ... = body;
```

### exemple 1:
On peut définir une fonction qui récupère les étudiants
```
students = get $Student who_is type student;
```
On peut invoquer la fonction comme tel:
```
get students
```

### exemple 2:
On définit une fonction qui récupère tout les éléments d'un type donné:
```
all $x = get $all who_is type $x;
```

[//]: # TODO: est-ce qu'il devrait y avoir une séparation entre les variable du soft et du hard?'

Il suffit juste de l'appeller comme tel:
```
get all person
```

### exemple 3:
Si on veut créer une fonction pour sélectionner des personnes entre différente tranche d'âge, on peut faire une fonction comme ceci:

```
person between $start $end = get $person where age >= $start and age <= $end;
```

Ici le terme `between` sert de constante et est parfaitement reconnu comme valide dans ce cas particulier.

Il nous suffit juste d'appeller cette fonction:
```
get person between 4 24
```

FIXME
Dans l'idéal, on aura toujours la possibilité de généraliser la fonciton en déclarant l'emplacement des constantes person et between comme une variable globale mais l'ordre d'exécution dépendra de l'ordre dans laquelle les fonctions ont étés écrites.

### Cas par cas
On peut créer des sous commandes au cas par cas (un peut comme dans haskell)

```
[function_name] [const] $1 [const] $2 = body
```

Le soft ajouté par les utilisateur doit être un langage de type fonctionnel préfixé.
