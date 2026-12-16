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

## Setup environnement

### Generer /etc/hosts avec NetExec
```bash
nxc smb $IP --generate-hosts-file /etc/hosts
```
Ajoute automatiquement les entrees DC dans /etc/hosts a partir des infos SMB.
- `--generate-hosts-file` : chemin du fichier hosts a completer (ajoute, n'ecrase pas)

### Generer krb5.conf avec NetExec
```bash
nxc smb $IP --generate-krb5-file /etc/krb5.conf
```
Genere un krb5.conf fonctionnel pour l'authentification Kerberos sur le domaine.
- `--generate-krb5-file` : chemin du fichier krb5.conf a ecrire
