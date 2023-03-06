# Les connecteurs:
Les connecteurs sont des éléments pouvant contenir des [sous_requête](sous_requête)

# Mot clés spéciaux
connecte le getter et le corps
connecteurs:
- who_is
- who_has
- such_as
- if
- where


Le comportement du connecteur peut varier selon le nombre de variable en paramètre du getter:
## Pour 1 variable
- 1 mot:
	- le mot est un lien et on invoque tout les var et  goals (`var` mot `goals`)
- 2 mots:
	- le 1er mot est un lien et le 2e est un goal. on invoque tout les vars (`var` mot1 mot2)
	- le 1er est un [opérateur_commutatif](opérateur_commutatif) et le 2e est un lien
- >= 3 mots:
	- bug

## Pour 2 variables
- 1 mot: 
  - le mot est un lien et on invoque les deux variables (`var1` mot `var2`)
- >= 2 mots:
	- bug

## Pour n variables
- 1 mot:
	- le mot est un lien et on invoque le lien pour chaque variable deux à deux (`va1` mo `var2`, `var1` mot `var3`, etc.)
