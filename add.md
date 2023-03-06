La commande add permet de pouvoir ajouter des éléments:
[dataframe] -> serialized query

result:
INSERT INTO facts (subject, link, goal)
VALUES (Louis, ami, Ani); 

## Exemple 1:

![add_modifier1](./add_modifire1.png) DONE
Sans utiliser le dataframe
```
add Louis ami Ani

[(Louis, ami, Ani)]

result:
INSERT INTO facts (subject, link, goal)
VALUES (Louis, ami, Ani); 
```

## Exemple 2
Avec un dataframe qui a les colonne (nom, age)
```
add $nom est mineur

[($nom, est, mineur)]

result:
INSERT INTO facts (subject, link, goal)
VALUES
(nom1, est, mineur),
(nom2, est, mineur)
...
(nomN, est, mineur);
```

## Exemple 3
Avec des and
```
add Louis ami Ani and Sophia ami Marc

[(Louis,ami,ani), (Sophia,ami,Marc)]

result:
INSERT INTO facts (subject, link, goal)
VALUES
(Louis, ami, Ani),
(Sophia, ami, Marc); 
```

- [ ] modifier add:
	- [ ] parse add
	- [ ] pour chaque triplet : créer les tuples avec le df
	- [ ] combiner les tuples
	- [ ] faire la commande
