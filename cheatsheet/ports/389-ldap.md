# 389 — LDAP

LDAP expose l'annuaire Active Directory. Permet d'enumerer utilisateurs, groupes, OUs, GPOs, trusts. Le bind anonyme sur le rootDSE est souvent autorise ; le bind anonyme sur la base du domaine est plus rare mais arrive.

## Enumeration

### Recuperer le rootDSE (anonyme)
```bash
ldapsearch -x -H "ldap://$IP" -s base -b "" "(objectClass=*)" "*" "+"
```
- Quand l'utiliser : premier reflexe sur port 389. Donne le base DN, le functional level, le hostname.
- Option cle : `-x` bind simple (pas SASL), `-s base` scope base (rootDSE uniquement), `-b ""` base DN vide.
- Lu sur : Baby

### Dumper tous les objets du domaine (anonyme)
```bash
ldapsearch -H "ldap://$IP" -x -b "DC=$DOMAIN_PART1,DC=$DOMAIN_PART2"
```
- Quand l'utiliser : apres avoir confirme que le rootDSE repond en anonyme. Chercher les champs `description` (passwords oublies), `memberOf` (groupes privilegies), `userAccountControl` (comptes desactives/kerberoastables).
- Option cle : `-b` base DN du domaine (recupere via rootDSE `defaultNamingContext`).
- Lu sur : Baby — password initial trouve dans le champ `description` d'un user
