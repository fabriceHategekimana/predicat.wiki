# Traitement des unions
 
On pourrait demander des éléments qui appartiennent à divers groupe (non à la fois).

Exemple:
```
"Je veut les personnes qui travaillent soit dans la police ou soit en tant que pompier."

get $personne such_as $personne travail pompier or $personne travail policier

SELECT subject AS personne FROM ([Select] union [Select])
```

On peut voir le or comme une union de deux tables.

On peut le voir dans une table de correspondance:

| raw predicat | SQL            | Dataframe                        |
|--------------|----------------|----------------------------------|
| triplet      | [SELECT]       | df(n); n in {1..3}               |
| comparaison  | [WHERE]        | filter(df(n))                    |
| and          | [NATURAL JOIN] | join(df1(n), df2(n))             |
| or           | [UNION]        | union(df1(n1), df2(n2)) n1 == n2 |

Il faut juste définir un ordre de précédence entre le and et le or.

Il y a une précédence entre les symbole * et +.

Comme * vient avant le +

Voir dans le lab `plus_time_parser`


