# 389 - LDAP

LDAP expose l'annuaire Active Directory. Permet d'enumerer utilisateurs, groupes, OUs, GPOs, trusts. Le bind anonyme sur le rootDSE est souvent autorise ; le bind anonyme sur la base du domaine est plus rare mais arrive.

## Enumeration

### Recuperer le rootDSE (anonyme)
```bash
ldapsearch -x -H "ldap://$IP" -s base -b "" "(objectClass=*)" "*" "+"
```
Premier reflexe sur port 389. Donne le base DN, le functional level, le hostname.
- `-x` : bind simple, pas SASL
- `-H` : URL du serveur LDAP
- `-s base` : scope base, interroge uniquement le rootDSE
- `-b ""` : base DN vide, obligatoire pour le rootDSE

### Dumper tous les objets du domaine (anonyme)
```bash
ldapsearch -H "ldap://$IP" -x -b "DC=$DOMAIN_PART1,DC=$DOMAIN_PART2"
```
A lancer apres avoir confirme que le rootDSE repond en anonyme. Chercher les champs `description` (passwords oublies), `memberOf` (groupes privilegies), `userAccountControl` (comptes desactives/kerberoastables).
- `-b` : base DN du domaine, recupere via le rootDSE (`defaultNamingContext`)
