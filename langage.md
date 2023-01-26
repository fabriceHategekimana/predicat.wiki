# Prédicat

Le langage de query prédicat est organisé selon plusieurs couches:

![Couches du langage](images/schema/langage.png) DONE

Le [raw_predicat](raw_predicat) est le langage juste au dessus du sql. TODO

Le [soft_predicat](soft_predicat) est un langage plus proche du langage humain et qui sera transformé en raw predicat.

--------------------

# Modifier

Prédicat a aussi des modifiers qui lui permettent de manipuler les données:

[add](add): ajoute des éléments
delete: supprime des éléments
modify: modifie des éléments
