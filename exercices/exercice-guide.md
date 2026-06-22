# Exercice guidé — Audit de mots de passe et configuration MFA

## Objectifs

- Évaluer la robustesse de mots de passe avec hashcat et john
- Comprendre pourquoi MD5 est dangereux pour les mots de passe
- Configurer une politique de mots de passe Linux

## Matériel requis

```bash
cd environnement/
docker compose up -d
docker exec -it kali-auth bash
```

---

## Partie 1 — Analyse et cassage de hashes (30 min)

### Étape 1 : Créer des hashes à différents algorithmes

```bash
# MD5 (obsolète)
echo -n "password123" | md5sum

# SHA-256 (sans sel — encore insuffisant)
echo -n "password123" | sha256sum

# bcrypt (via Python)
python3 -c "import bcrypt; print(bcrypt.hashpw(b'password123', bcrypt.gensalt()).decode())"
```

**Question 1 :** Note les trois hashes. Quelle différence de longueur et de format observes-tu ?

### Étape 2 : Casser le hash MD5

```bash
# Créer un fichier avec des hashes MD5 courants
echo "482c811da5d5b4bc6d497ffa98491e38" > hashes_md5.txt  # password123
echo "5f4dcc3b5aa765d61d8327deb882cf99" >> hashes_md5.txt  # password
echo "e10adc3949ba59abbe56e057f20f883e" >> hashes_md5.txt  # 123456

# Attaque par dictionnaire
hashcat -m 0 hashes_md5.txt /usr/share/wordlists/rockyou.txt

# Avec John the Ripper
john --format=Raw-MD5 hashes_md5.txt
```

**Question 2 :** Combien de temps a mis le cassage ? Quel mot de passe correspond à chaque hash ?

### Étape 3 : Tenter de casser un hash bcrypt

```bash
python3 -c "import bcrypt; print(bcrypt.hashpw(b'password123', bcrypt.gensalt(12)).decode())" > hash_bcrypt.txt
john --format=bcrypt hash_bcrypt.txt --wordlist=/usr/share/wordlists/rockyou.txt
```

**Question 3 :** Compare la vitesse d'attaque entre MD5 et bcrypt. Combien de tentatives par seconde ?

### Étape 4 : Tester des mots de passe forts

```bash
# Hash d'une passphrase
echo -n "cheval-batterie-correct-agrafe" | md5sum
# Comparer la résistance
```

**Question 4 :** Pourquoi une longue passphrase aléatoire est-elle plus sûre qu'un "P@ssw0rd!" complexe mais court ?

---

## Partie 2 — Politique de mots de passe Linux (20 min)

### Étape 1 : Examiner la configuration PAM

```bash
cat /etc/pam.d/common-password
```

**Question 5 :** Quels modules PAM sont configurés ? Y a-t-il des règles de complexité ?

### Étape 2 : Configurer une politique de mots de passe

```bash
# Installer pwquality
apt-get install -y libpam-pwquality

# Configurer la politique
cat > /etc/security/pwquality.conf << 'EOF'
minlen = 12
dcredit = -1
ucredit = -1
lcredit = -1
ocredit = -1
maxrepeat = 3
EOF
```

### Étape 3 : Tester la politique

```bash
# Créer un utilisateur de test
useradd -m testuser

# Tenter de définir un mot de passe faible
echo "testuser:abc" | chpasswd
echo $?   # 0 = succès, non-0 = refusé

# Tenter un bon mot de passe
echo "testuser:MonMotDePasse#2024" | chpasswd
echo $?
```

**Question 6 :** La politique fonctionne-t-elle ? Quelles règles bloquent les mots de passe faibles ?

---

## Synthèse

| Algorithme | Vitesse hashcat (MH/s) | Résistance | Recommandé ? |
|------------|----------------------|------------|--------------|
| MD5 | | | |
| SHA-256 | | | |
| bcrypt (cost 10) | | | |
| bcrypt (cost 12) | | | |

---

La correction est disponible auprès de ton enseignant.
