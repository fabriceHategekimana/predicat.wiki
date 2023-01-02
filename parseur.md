# Parseur:
Le parseur de prédicat est assez spécifique.
Il converti du prédicat en sql cependant pour facilité l'assimilation du langage, il passe par du full_prédicat qui est un juste milieu entre le prédicat (qui contien du sucre syntaxique) et la structure des requêtes sql.

Pour plus d'info sur le langage parsé en Question, voir la rubrique [langage](langage).

## Remarques
### Précédences
Le parseur `word` est plus général que le parseur `connector` donc connector passe avant.

1. connector
2. word

### espaces
Les termes prendront souvent un espace avant et utiliseront pour la majorité le sequenceur `preceded` qui ignorera l'espace.

TODO: Éviter les pertes d'informations quand on remonte les éléments du langage
