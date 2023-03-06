# Importer
Un importer est juste un composant qui va permettre d'importer un format de fichier spécial.

## Signature:
(Format) -> [Modifier(fact)]

Bien-sûr les faits seront d'abord vérifiés par le controller.

En tant que tel, il va appeller un executable qui lira le fichier en entrée et retournera des faits.

On s'arrête actuellement à faire des fait.
