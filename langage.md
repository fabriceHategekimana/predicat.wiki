# 5 couches de langage:

Nous avons 5 couches de langage:
- la couche de module ([module_language](module_language))
- la couche [predicat](predicat)
- la couche [pipe_command](pipe_command) ([query](query), [modifier](modifier), [rule](rule)) TODO
- la couche du predicat doux ([soft_predicat](soft_predicat))
- la couche du predicat cru ([raw_predicat](raw_predicat)) 

![Couches du langage](images/schema/langage.png)

Ces langages forment cette hierarchie en terme de couche, mais pour avoir une idée plus claire de la forme des commande, il faut savoir quoi est inclu dans quoi. En effet predicat (soft ou raw) ne représente pas tout ce que l'interpréteur peut faire.

![inclusion du langage](./images/diagrams/inclusions_du_langage.png)

En terme de structure, prédicat (en jaune) est seulement l'un des quelques module existants pour la ligne de commande. Cependant, predicat reste le coeur du CLI et contient le langage le plus compliqué.
