# Recon

## Scan de ports

### Scan rapide tous ports
```bash
nmap -p- --reason --min-rate 10000 $IP
```
Premier scan pour identifier tous les ports ouverts.
- `-p-` : scanne les 65535 ports TCP
- `--reason` : affiche pourquoi chaque port est marque open/filtered (syn-ack, no-response, etc.)
- `--min-rate 10000` : envoie au moins 10000 paquets/seconde, accelere le scan (risque de faux negatifs sur reseaux instables)

### Scan services/versions sur ports identifies
```bash
nmap -p <ports> -sCV $IP
```
A lancer apres le scan all-ports, uniquement sur les ports ouverts.
- `-p` : liste des ports a scanner (separes par des virgules)
- `-sC` : lance les scripts NSE par defaut (enum, vuln basique)
- `-sV` : detecte la version du service
- `-sCV` : combine `-sC` et `-sV`
- `-oN`/`-oX`/`-oA` : sauvegarde la sortie en texte, XML, ou les deux
