# 5985 — WinRM

WinRM (Windows Remote Management) expose un shell PowerShell distant. Necessite que l'utilisateur soit membre de `Remote Management Users` ou admin local.

## Exploitation

### Shell interactif avec evil-winrm
```bash
evil-winrm -u '$USER' -p '$PASS' -i $IP
```
- Quand l'utiliser : quand on a des credentials valides et que le user est dans `Remote Management Users`.
- Lu sur : Baby
