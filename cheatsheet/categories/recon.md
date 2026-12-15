# Recon

## Enumeration

### Scan rapide tous ports
```bash
nmap -p- --reason --min-rate 10000 $IP
```
- Quand l'utiliser : premier scan pour identifier tous les ports ouverts rapidement.
- Option cle : `--min-rate 10000` accelere le scan (risque de faux negatifs sur reseaux instables). `--reason` montre pourquoi le port est marque open/filtered.
- Lu sur : Baby

### Scan services/versions sur ports identifies
```bash
nmap -p <ports> -sCV $IP
```
- Quand l'utiliser : apres le scan all-ports, sur les ports ouverts uniquement.
- Option cle : `-sC` scripts par defaut, `-sV` detection de version. Les deux combinables en `-sCV`.
- Lu sur : Baby
