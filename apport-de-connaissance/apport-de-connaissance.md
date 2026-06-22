# 05 - Authentification et gestion des identités

## Objectifs pédagogiques

- Comprendre les mécanismes d'authentification (mots de passe, MFA, SSO)
- Savoir évaluer la robustesse d'un mot de passe et d'une politique de sécurité
- Connaître les attaques sur l'authentification et les contre-mesures
- Comprendre les protocoles AAA, LDAP, Kerberos, OAuth

---

## 1. Les facteurs d'authentification

L'authentification consiste à **prouver son identité** à un système. Il existe trois familles de facteurs :

| Facteur | Principe | Exemples |
|---------|----------|---------|
| **Ce que tu sais** (knowledge) | Secret connu uniquement de l'utilisateur | Mot de passe, code PIN, question secrète |
| **Ce que tu as** (possession) | Objet physique en possession de l'utilisateur | Téléphone (TOTP), carte à puce, clé USB FIDO2 |
| **Ce que tu es** (inherence) | Caractéristique biologique | Empreinte digitale, visage, iris |

### Authentification multi-facteurs (MFA)

Le MFA combine **au moins deux facteurs différents**. Un attaquant qui vole ton mot de passe n'a pas ton téléphone.

```
Authentification simple : mot de passe seulement → 1 facteur à compromettre
Authentification 2FA    : mot de passe + code SMS → 2 facteurs à compromettre
Authentification 3FA    : mot de passe + carte + empreinte → 3 facteurs
```

**Niveaux de MFA par sécurité croissante :**
1. SMS OTP (pratique mais interceptable — SIM swapping)
2. Application TOTP (Google Authenticator, Authy) — plus sécurisé
3. Clé hardware FIDO2/WebAuthn (YubiKey) — le plus sécurisé

---

## 2. Mots de passe — analyse et politiques

### Entropie d'un mot de passe

L'entropie mesure la difficulté à deviner un mot de passe. Elle dépend de la **longueur** et de l'**espace de caractères** utilisé.

```
Entropie = longueur × log₂(taille_alphabet)

Alphabet minuscules (26) : log₂(26) ≈ 4,7 bits/caractère
Alphabet alphanumérique + spéciaux (95) : log₂(95) ≈ 6,6 bits/caractère

Exemples :
"password"   (8 car. minuscules) : 8 × 4,7 = 37,6 bits → cassable en quelques heures
"P@ssw0rd1!" (10 car. mixtes)    : 10 × 6,6 = 66 bits → bien mais dans les dictionnaires
"correct-horse-battery-staple"   : passphrase longue → entropie élevée + mémorisable
```

### Politique de mots de passe (recommandations NIST 2023)

| Recommandation | Ancienne pratique | NIST actuel |
|----------------|-------------------|-------------|
| Longueur minimale | 8 caractères | **12+ caractères** recommandés |
| Complexité | Majuscule + chiffre + spécial obligatoires | Non obligatoire — longueur prime |
| Expiration forcée | Tous les 90 jours | **Non recommandé** sauf incident |
| Vérification | — | Vérifier contre listes de mots de passe compromis |
| MFA | Optionnel | **Fortement recommandé** |

### Stockage des mots de passe

On ne stocke **jamais** un mot de passe en clair ni avec un hash simple (MD5, SHA-1).

| Méthode | Sécurité | Remarques |
|---------|----------|-----------|
| Clair | ❌ Nulle | Interdit |
| MD5 | ❌ Nulle | Tables arc-en-ciel disponibles |
| SHA-256 | ❌ Insuffisant | Rapide → brute-force GPU |
| SHA-256 + sel | ⚠️ Faible | Mieux mais toujours rapide |
| **bcrypt** | ✅ Bon | Lent par conception, facteur de coût configurable |
| **Argon2** | ✅ Excellent | Vainqueur Password Hashing Competition 2015 |

**Sel (salt) :** valeur aléatoire unique ajoutée avant le hachage pour que deux mots de passe identiques donnent des hashes différents.

```
hash("motdepasse") = a3f4b2c1...
hash("motdepasse" + sel1) = 7e2a9f3b...
hash("motdepasse" + sel2) = c8d1e5a2...
→ Les tables précalculées ne servent plus
```

---

## 3. Attaques sur les mots de passe

### Attaque par force brute

Essai de toutes les combinaisons possibles. La durée dépend de la longueur et complexité du mot de passe.

| Longueur | Alphabet | Temps (GPU moderne) |
|----------|----------|---------------------|
| 6 car. | alphanumérique | < 1 seconde |
| 8 car. | alphanumérique | Quelques heures |
| 12 car. | alphanumérique + spéciaux | Des années |
| 20 car. | quelconque | Impraticable |

### Attaque par dictionnaire

Utilisation d'une liste de mots de passe courants. Les 10 premiers mots de passe les plus courants en 2023 :

```
1. 123456       6. password
2. 123456789    7. Password1
3. 12345678     8. 1q2w3e
4. 1234         9. 12345
5. qwerty       10. 123123
```

→ Des millions de comptes sont compromis par cette seule liste.

### Credential stuffing

Utilisation de paires login/mot de passe volées sur un site pour tenter de se connecter sur d'autres sites.

**Pourquoi ça marche :** 65% des gens réutilisent le même mot de passe sur plusieurs sites.

**Protection :** ne jamais réutiliser un mot de passe, utiliser un gestionnaire de mots de passe.

### Pass-the-hash

Dans les environnements Windows/Active Directory, les hashes de mots de passe peuvent parfois être utilisés directement pour s'authentifier sans connaître le mot de passe en clair.

### Phishing de credentials

Voir module 01. L'attaquant crée une fausse page de login pour voler les identifiants.

---

## 4. Gestion des identités en entreprise

### AAA : Authentication, Authorization, Accounting

| Composant | Rôle | Exemple |
|-----------|------|---------|
| **Authentication** | Qui êtes-vous ? | Login + mot de passe |
| **Authorization** | Que pouvez-vous faire ? | Droits d'accès aux fichiers |
| **Accounting** | Qu'avez-vous fait ? | Logs d'audit |

### LDAP et Active Directory

**LDAP** (Lightweight Directory Access Protocol) est le protocole standard pour les annuaires d'entreprise.

**Active Directory** (Microsoft) est l'implémentation LDAP la plus répandue en entreprise. Il centralise :
- Les comptes utilisateurs
- Les mots de passe
- Les groupes et droits
- Les politiques de sécurité (GPO)

```
Avantages :
- Un seul compte pour accéder à tous les services de l'entreprise
- Gestion centralisée des droits
- Application des politiques de sécurité
- Journalisation centralisée
```

### Kerberos

Protocole d'authentification utilisé dans Active Directory. Basé sur des tickets plutôt que sur des mots de passe transmis sur le réseau.

```
1. L'utilisateur s'authentifie auprès du KDC (Key Distribution Center)
2. Le KDC délivre un TGT (Ticket Granting Ticket)
3. L'utilisateur utilise le TGT pour demander des tickets de service
4. Les tickets permettent d'accéder aux ressources sans retransmettre le mot de passe
```

**Attaques Kerberos connues :** Pass-the-Ticket, Golden Ticket, Kerberoasting.

### SSO (Single Sign-On)

Le SSO permet de **s'authentifier une seule fois** pour accéder à plusieurs services.

| Protocole SSO | Utilisé pour |
|---------------|-------------|
| **SAML 2.0** | Applications d'entreprise (SSO fédéré) |
| **OAuth 2.0** | Autorisation (délégation d'accès) |
| **OpenID Connect** | Authentification basée sur OAuth |

**Exemple :** "Se connecter avec Google" sur un site tiers utilise OAuth 2.0 / OpenID Connect.

---

## 5. Gestion des sessions web

Une fois authentifié, le serveur doit maintenir la session de l'utilisateur.

### Cookie de session

```
HTTP/1.1 200 OK
Set-Cookie: session=abc123xyz; HttpOnly; Secure; SameSite=Strict; Path=/; Max-Age=3600
```

| Attribut | Rôle |
|----------|------|
| `HttpOnly` | Inaccessible en JavaScript (anti-XSS) |
| `Secure` | Transmis uniquement en HTTPS |
| `SameSite=Strict` | Pas envoyé dans les requêtes cross-site (anti-CSRF) |
| `Max-Age` | Durée de validité |

### Attaques sur les sessions

| Attaque | Description | Protection |
|---------|-------------|-----------|
| **Session hijacking** | Vol du cookie de session | HTTPS, HttpOnly, régénération d'ID après login |
| **Session fixation** | L'attaquant force un ID de session | Régénérer l'ID après authentification |
| **Session riding** (CSRF) | Action involontaire avec session active | Voir module 04 |

---

## 6. Bonnes pratiques d'authentification

### Côté développeur

- Utiliser une bibliothèque d'authentification éprouvée (ne pas réinventer)
- Hacher les mots de passe avec bcrypt/Argon2
- Régénérer l'ID de session après chaque login
- Mettre en place le MFA
- Limiter les tentatives de connexion (lockout après N échecs)
- Logger toutes les tentatives (succès et échecs)

### Côté utilisateur

- Mot de passe unique par service — utiliser un **gestionnaire de mots de passe** (Bitwarden, KeePass)
- Activer le MFA sur tous les comptes importants
- Vérifier régulièrement si ses emails ont été compromis (haveibeenpwned.com)

### Côté administrateur système

- Supprimer les comptes inactifs
- Politique de mots de passe forte sur l'AD
- Surveiller les logs d'authentification (alertes sur bruteforce)
- Principe du moindre privilège : chaque compte n'a que les droits nécessaires

---

## À retenir

- **MFA** : combine deux facteurs différents — mot de passe volé ne suffit plus
- **bcrypt/Argon2** : seuls algorithmes acceptables pour stocker les mots de passe
- **Sel** : rend les tables arc-en-ciel inutiles
- **Credential stuffing** : 65% des utilisateurs réutilisent leurs mots de passe → gestionnaire obligatoire
- **LDAP/AD** : authentification centralisée en entreprise
- **Sessions** : HttpOnly + Secure + SameSite sur les cookies
