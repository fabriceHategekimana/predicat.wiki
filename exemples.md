# Exemples

Donner une médaille à un officier de police si c'est un commandant et s'il a une distinction.

rule infer add * * * : get A such_that A is commandant and A has distinction | add A has medaille

Syntaxe simplifiée:

```
rule infer get A such_that A is commandant and A has distinction | add A has medaille
```

Comment la règle doit être stockée ?

Elle doit pouvoir réagir à deux type d'événements:
A is commandant
A has distinction

Comment faire en sorte de stocker le tout ?
"|term|" semble le moyen le plus simple de stocker le tout (et je pense que je fais déjà ça).


