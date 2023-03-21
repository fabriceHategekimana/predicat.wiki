# Le query modifier
 
Un query modifier est une commande de type:
- `get`
- `add`
- `delete`

La particularité de ces pipe_command est qu'ils reçoivent un dataframe en entrée et resorte un nouveau dataframe en sortie.

Dataframe -> pipe_command -> Dataframe

L'utilisateur a la possibilité de pouvoir définir plusieurs pipe_command à la suite. Ces query modifier auront donc la possibilité de partager des données à l'aide d'une pipeline. La première commande prend en entrée un Dataframe vide.

Le comportement de ces objets varie selon leur dépendance. Sauf pour la commande `get`, s'ils utilisent des _variables_, alors ils sont potentiellement _dépendants_ du résultat de la commande précédente.

| entrée | dépendance | résultat         |
|--------|------------|------------------|
| v      | v          | ok               |
| v      | f          | ok (ignored)     |
| f      | v          | err (pas de df)  |
| f      | f          | ok (ignored)     |

