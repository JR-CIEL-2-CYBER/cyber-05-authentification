# Environnement — 05 Authentification

## Matériel requis

| Ressource | Version minimale | Obligatoire |
|-----------|-----------------|-------------|
| Docker Desktop | 4.x | Oui |
| 4 Go de RAM disponibles | — | Oui |
| 3 Go d'espace disque | — | Oui |
| GPU (optionnel) | — | Non — CPU suffisant pour les exercices |

## Lancer l'environnement

```bash
cd environnement/
docker compose up -d
docker exec -it kali-auth bash
```

## Outils disponibles

- `hashcat` — cassage de hashes par dictionnaire/brute-force
- `john` (John the Ripper) — cassage de hashes
- `python3` + `bcrypt` — manipulation de hashes bcrypt
- `libpam-pwquality` — politique de mots de passe Linux

## Wordlist disponible

La wordlist `rockyou.txt` est incluse dans Kali à :
```
/usr/share/wordlists/rockyou.txt
```
(peut nécessiter `gunzip /usr/share/wordlists/rockyou.txt.gz` au premier usage)

## Arrêter l'environnement

```bash
docker compose down
```
