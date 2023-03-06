# 1
Donne-moi tout les `ages`
get all `age`
get A if type `age`
get A who_is type `age`

# 2
Donne-moi tout les amis de Pierre
get `Personne` (`Personne` ami Pierre)
get `Personne` who_is ami Pierre
get `Personne` who_has ami Pierre
get `Personne` if Personne.ami == Pierre

# 3
Donne-moi le nom de tout les mineurs
get Nom (A nom Nom and A.age < 18)
get Nom (A nom Nom and (A age B) < 18)
get A.nom (A.age < 18)
get A.nom if A.age < 18
get nom of A if A.age < 18
get nom of A who_has age < 18

# 4
Donne-moi des amis qui ne sont pas dans la même classe
get A B (A ami B and A.classe != B.classe)
get A B (A ami B and classe of A != classe of B)
get A B who_are ami and who_has different classe

get A B such_as A age B
