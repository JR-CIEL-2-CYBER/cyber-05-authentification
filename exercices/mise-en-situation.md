# Mise en situation — Audit d'authentification d'un système d'information

## Contexte

La société **MédiData** (cabinet médical de 15 praticiens) stocke les dossiers patients sur un serveur Linux. Suite à un audit de conformité RGPD, le délégué à la protection des données (DPO) a détecté des failles dans la gestion des accès.

Il te confie la mission suivante :

> "Nos mots de passe sont stockés en MD5 dans la base de données. Plusieurs comptes partagent le même mot de passe. Notre ancien informaticien est parti avec ses accès encore actifs. Nous n'avons aucune politique MFA. Aide-nous à sécuriser tout ça."

## Mission

### Phase 1 — Audit des mots de passe existants (30 min)

Tu récupères un export (fictif) de la base de données utilisateurs :

```bash
# Créer le fichier d'export simulé
cat > /root/travail/users_export.txt << 'EOF'
dr_martin:5f4dcc3b5aa765d61d8327deb882cf99
dr_dupont:5f4dcc3b5aa765d61d8327deb882cf99
secretaire1:482c811da5d5b4bc6d497ffa98491e38
admin:21232f297a57a5a743894a0e4a801fc3
ancien_it:202cb962ac59075b964b07152d234b70
EOF
```

1. Identifie l'algorithme de hachage utilisé (MD5 = 32 caractères hexadécimaux)
2. Lance une attaque par dictionnaire sur tous ces hashes
3. Identifie les comptes qui partagent le même mot de passe
4. Évalue le niveau de risque

```bash
hashcat -m 0 /root/travail/users_export.txt /usr/share/wordlists/rockyou.txt
```

### Phase 2 — Plan de migration vers bcrypt (20 min)

Rédige le script Python de migration des mots de passe (à remettre au développeur) :

```python
import bcrypt
import mysql.connector  # simulation

def migrer_vers_bcrypt(ancien_hash_md5, nouveau_mdp_force):
    """
    Lors de la prochaine connexion de l'utilisateur :
    1. Vérifier l'ancien MD5 (pour la transition)
    2. Recalculer en bcrypt
    3. Remplacer dans la base
    """
    # À compléter
    nouveau_hash = bcrypt.hashpw(nouveau_mdp_force.encode(), bcrypt.gensalt(12))
    return nouveau_hash.decode()

# Tester
print(migrer_vers_bcrypt("5f4dcc3b...", "NouveauMotDePasse2024!"))
```

### Phase 3 — Politique de mots de passe et MFA (20 min)

Rédige une **charte de gestion des mots de passe** pour MédiData incluant :

1. Règles de création des mots de passe (longueur, complexité)
2. Politique de non-réutilisation
3. Procédure de départ d'employé (comptes à supprimer dans les 24h)
4. Recommandation MFA (quel type, pour qui en priorité)
5. Recommandation gestionnaire de mots de passe

### Phase 4 — Rapport au DPO (10 min)

Le DPO doit présenter le risque RGPD à la direction. Aide-le en rédigeant :
- La liste des violations constatées
- Le risque de sanction RGPD (amende potentielle)
- Les 3 actions prioritaires avec délai de mise en œuvre

## Critères d'évaluation

| Critère | Points |
|---------|--------|
| Analyse correcte des hashes (algorithme, mots de passe trouvés) | /4 |
| Script de migration fonctionnel | /4 |
| Qualité de la charte | /5 |
| Pertinence des recommandations MFA | /4 |
| Rapport DPO clair et actionnable | /3 |
| **Total** | **/20** |

---

La correction est disponible auprès de ton enseignant.
