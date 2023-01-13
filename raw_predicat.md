# Raw predicat
Le raw predicat est le langage qui vient juste au dessus du sql.

Si on regarde bien, les requêtes on une forme assez similaire à du sql.

# EXEMPLES
-----------------------
2022-12-27 01:26:56
J'ai fait quelques exemples intéressants
[raw_predicat_exemples](raw_predicat_exemples)
-----------------------

# CONCLUSION

Un requête raw prédicat classique se divise en 3 pratie.

L'entête de sélection qui correspont à un entête supérieur de SQL: Select 

![raw to sql](images/diagrams/from_raw_predicat_to_sql.png)
# But
- [X] header:
	- [X] selectors/get
	- [X] variables
- [o] columns:
	- [X] separator
	- [X] triplets:
		- [X] words
		- [X] variables
- [X] comparison:
	- [X] Comparison operators CoOp 
	- [X] add a test to check error with comparison operators
- [X] Groupe everyone:
	- [X] first simple query
	- [X] multiple variables
	- [X] "and" operators
	- [X] multiple triplets
	- [X] multiple comparisons
- [O] Convert to sql:
	- [X] header
	- [X] columns
	- [X] comparison
	- [ ] improve

[//]: # TODO: Comment traiter les unions ?
