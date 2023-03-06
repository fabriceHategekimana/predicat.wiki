# Architecture

Prédicat adopte une structure bien singulière qui peut ses résumer avec cette simple image:

![architecture](images/schema/component.png)

![hierarchie](./images/diagrams/hierarchie.png)

L'architecture se divise actuellement en 4 parties:

- CLI
- [Intelligence](Intelligence)
- Data
- Display

# CLI
Le CLI possède deux composants:

- le [shell](shell) TODO
- l'[importer](importer) DONE

## Le shell
C'est l'interface de base de Predicat.
C'est là où on peut trouver le [langage](langage) complet de Predicat.

# Data
Le Package data dispose de toutes les données qu'on cherche à utiliser. Il contient le graphe des faits.

Il dispose de cette table:
facts(subject, link, goal)

- On commence par des triplets simples puis on ira plus loin.
- On voit l'ajout de triplet simple

Actions:
- [ ] connection à data.db
- [ ] créer si n'existe pas les tables
- [ ] fonctions pour le select
