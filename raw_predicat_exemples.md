get A B | A age B where B < 30;
select A, B from (select subject as A, goal as B from facts where link like "age" and B < 30);

------
# PARTIE 1
get A B |
select A, B from
------

------
# PARTIE 2
A age B 
subject as A, goal as B, link like "age"
`remaque`: une partie va dans le select intérieur et une autre dans le where
------

------
# PARTIE 3 Where
B < 30
B < 30
------

------------------------------------------

Maintenant on prend un exemple faisant intervenir plus de lien:
Prendre les note d'histoire, de géographie et de mathématique d'un étudiant.

```sql
get $histoire, $geographie, $mathematique | $X profession etudiant and $X histoire $histoire and $X geographie $geographie and $X mathematique $mathematique.
```

Qui va donner.
select histoire, geographie, mathematique from (
	select subject as X from facts where link like "profession" and goal like "etudiant" natural join
	select subject as X, goal as histoire where link like "histoire" natural join
	select subject as X, goal as geographie where link like "geographie" natural join
	select subject as X, goal as mathematique where link like "mathematique"
)

------------------------------------------

## EXEMPLE 3

Sélectionner tout les étudiants qui ont une note de mathematique d'au moins 5.

```
get $etudiant | $etudiant mathematique $mathematique and $mathematique > 5
```

select etudiant from (
	select subject as etudiant, goal as mathematique from facts where mathematique subject like "mathematique"
) where mathematique > 5

[//]: # TODO: vérifier si on peut mettre des accents en tant qu'alias de colonne dans SQL
