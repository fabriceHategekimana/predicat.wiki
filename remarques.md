[requête](requête)

# Syntaxe pour les triplets:
## 2 variable + liens
- A lien B
- A.lien  // B est inféré tout seul
- lien of A // B est inféré tout seul
-> Fonction `link`(subject,link) -> goal

[//]: # TODO: travailler le lien predicat -> raw_predicat -> SQL

Prendre toutes les personne dont l'age est inférieur à 30 ans:
get A such_as age < 30;
get A B | A age B where B < 30;
select A, B from (select subject as A, goal as B from facts where link like "age" and B < 30);

Prendre toutes les personne dont l'age est inférieur à 30 ans et supérieur à 18
get A such_as age < 30 and age > 18;
get A B | A age B where B < 30 and B > 18;
select A, B from (select subject as A, goal as B from facts where link like "age" and B < 30 and B > 30);

Prendre toutes les personne dont l'age est inférieur à 30 ans et supérieur à 18 et qui travail à UBS.
get A such_as age < 30 and age > 18 and lieu_de_travail = ubs
get A B C | A age B where B < 30 and B > 18 join A lieu_de_travail C  where C = ubs
select A, B from (select subject as A, goal as B from facts where link like "age" and B < 30 and B > 30 natural join select subject as A, goal as B from facts where link like "age" and lieu_de_travail = "ubs");

Trouver deux personnages qui pourraient jouer le rôle d'élève-mentor.
Mes spécifications:
- le mentor doit être un adulte
- l'élève n'est pas encore un adulte
- le mentor est (bien-sûr) plus agé
- ils sont du même genre
- ils ont au moins un intérêt en commun

get A B who_has same genre and common interest and A.age >= 18 and B.age < 18
get A B | (get A B | `(A genre C join B genre D) where C = D`) join
		(get A B | `(A interest C join B interest D) where C = D`) join
		A age C where C <= 18 join
		B age D where D > 18
select A, B from (Select A, B from (select A, C from facts where subject like "genre" natural join select B, D from facts where subject like "genre") where C = D) natural join
		(Select A, B from (select A, C from facts where subject like "interest" natural join select B, D from facts where subject like "interest") where C = D) natural join
		select A, C from facts where link like "age" and C <= 18 natural join
		select B, D from facts where link like "age" and D > 18 
		
[//]: # TODO: question: comment faire pour filter des élément qui ont exactement le même set en sql?
[//]: # TODO: question: comment introduire les fonction personnelles et les liers sous forme de lien? 
[//]: # TODO: comment prouver l'inexistance d'un élément dans la base de donnée?
