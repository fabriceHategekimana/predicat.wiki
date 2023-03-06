La commande delete permet de pouvoir ajouter des éléments:
[dataframe] -> serialized query

result:
INSERT INTO facts (subject, link, goal)
VALUES (Louis, ami, Ani); 

## Exemple 1:

Sans utiliser le dataframe
```
delete Louis ami Ani

[(Louis, ami, Ani)]

result:
DELETE FROM facts WHERE
subject = "Louis",
link = "ami",
goal = "Ani")
```

## Exemple 2
Avec un dataframe qui a les colonne (nom, age)
```
delete $nom est mineur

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
delete Louis ami Ani and Sophia ami Marc

[(Louis,ami,ani), (Sophia,ami,Marc)]

result:
INSERT INTO facts (subject, link, goal)
VALUES
(Louis, ami, Ani),
(Sophia, ami, Marc); 
```
