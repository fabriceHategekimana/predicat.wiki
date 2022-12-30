Le set défini un ensemble de tuples de trois type

`retourne`: [Option<Pred_Set>]

Elles se divisent en trois catégorie selon les variables recherchées:

## 1. 0 variables
Requêtes de la forme:

- subject link goal

`retourne`: None

## 2. 1 variable
Requêtes de la forme:

- A link goal
- subject A goal
- subject link A

`retourne`: [Option<Single(String)>]

## 3. 2 variables

Requêtes de la forme:

- A B goal
- A link B
- subject A B

`retourne`: [(String, String)]
`retourne`: [Option<Couple(String, String)>]

## 4. 3 variables

Requête de la forme:
 
- A B C

`retourne`: [Option<Triplet(String, String, String)>]
