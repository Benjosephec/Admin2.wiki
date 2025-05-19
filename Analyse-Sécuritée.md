# Schéma Réseau : 

![image](https://github.com/user-attachments/assets/bd250f35-e47c-497d-b5e6-47db859a1241)

# Liste des biens à protéger

## 1. Le serveur VPS

Le VPS est l'infrastructure générale qui sert à héberger les différents services qui tourneront sur celui-ci.  
Le type de bien est logique/virtuel, dépendant de ressources physiques.  

**Impact en cas de problème :**  
- L'attaquant a accès aux données complètes.  
- Il a un contrôle total sur l'infrastructure.  
- Il peut rendre les services et le système complètement indisponibles.

## 2. Le service DNS

Service qui permet de traduire des noms de domaines en adresse IPv4. Ce service est essentiel pour pouvoir accéder aux services web et mail.  
Sans ce service, ils ne seraient pas actifs.

**Type de bien :** Logique (car dépendant du VPS).  
**Impacts en cas de problème :**  
- Redirections vers des sites malveillants (phishing).  
- Indisponibilité du service DNS.  
- Perte potentielle de clients (si site de vente).

## 3. Le service Web

Ce service permet de mettre en ligne des sites ou applications via le VPS.

**Type de bien :** Logique (dépend du VPS et du service DNS).  
**Impacts en cas de problème :**  
- Redirections frauduleuses.  
- Utilisation du service à des fins non éthiques :

  - **Fraude et phishing** : sites frauduleux pour collecter des données personnelles.  
  - **Vol de données** : si mal sécurisé.  
  - **Injection de code malveillant** : XSS, SQLi, etc.

### Comment protéger les données :

1. **Chiffrement des données** : Utiliser HTTPS.  
2. **Mises à jour régulières** : Maintenir le VPS à jour.  
3. **Sauvegardes régulières** : Mettre en place des sauvegardes fréquentes.

## 4. Le service Mail

Ce service permet d’envoyer et de recevoir des mails. Il est également dépendant du VPS et du DNS.

**Impacts en cas de problème :**  
- Envoi de spam ou de mails malveillants.  
- **Vol de données** : exposition de données sensibles.  
- **Phishing** : via spams.  
- **Intrusion** : prise de contrôle ou usurpation.

### Comment protéger :

1. **Chiffrement des mails** : Utilisation de TLS.  
2. **Authentification renforcée** : A2F (authentification à deux facteurs).  
3. **Filtrage anti-spam/anti-phishing** : Mise en place de filtres.

---

# Liste des vulnérabilités et des menaces

## VPS

- **Confidentialité** : Mots de passe ou clés SSH exposés  
- **Intégrité** : Modification non autorisée des fichiers Docker  
- **Disponibilité** : Défaillance des services Docker, ports exposés, MAJ non planifiées

## DNS

- **Confidentialité** : Surveillance de la cache, fuites de zones  
- **Intégrité** : Falsification des enregistrements, empoisonnement de la cache  
- **Disponibilité** : Épuisement des ressources, attaques amplifiées

## Web/NGINX

- **Confidentialité** : Fuite via HTTP, listage de répertoires  
- **Intégrité** : Téléversement de fichiers malveillants  
- **Disponibilité** : Attaque DDoS/HTTP flood

## Mail

- **Confidentialité** : Communication non chiffrée  
- **Intégrité** : Usurpation, altération de contenu  
- **Disponibilité** : Saturation, spam, boucles

## PHP

- **Confidentialité** : Divulgation de chemins ou fichiers `.env`  
- **Intégrité** : Inclusion de fichiers, exécution non autorisée  
- **Disponibilité** : Script infini, blocage

## DB

- **Confidentialité** : Accès non autorisé  
- **Intégrité** : Risque limité (mode read-only)  
- **Disponibilité** : Déni de service

---

# Évaluation des menaces

| Service | Menace | Vraisemblance | Impact | Niveau de risque | Contre-mesure |
|---------|--------|----------------|--------|------------------|----------------|
| **VPS** | Mot de passe faible | Élevée | Élevé | **Élevé** | Désactiver l'accès SSH root, clé SSH |
|         | Logiciels obsolètes | Moyenne | Élevé | **Élevé** | MAJ régulières |
|         | Mauvaise configuration | Élevée | Moyen | **Élevé** | Audit, durcissement |
| **DNS** | Redirection incorrecte | Moyenne | Moyen | **Moyen** | Vérifier les fichiers de zone |
|         | Redirection phishing | Élevée | Élevé | **Élevé** | Pare-feu, sécurisation DNS |
| **Web** | Fichiers sensibles exposés | Moyenne | Moyen | **Moyen** | Ne pas les stocker dans le dossier public |
|         | Mauvaises permissions | Moyenne | Moyen | **Moyen** | Vérifier et corriger les permissions |
|         | Injection SQL | Élevée | Élevé | **Élevé** | Validation des entrées (ORM, prepared) |
| **Mail**| SPF/DKIM/DMARC mal configurés | Élevée | Élevé | **Élevé** | Configuration correcte, MXToolbox |
|         | Service mail mal sécurisé | Moyenne | Élevé | **Élevé** | TLS/SSL, authentification forte |
|         | SMTP open relay | Élevée | Élevé | **Élevé** | Restreindre les relais SMTP |

---

# Contre-mesures

### VPS

- Désactiver SSH pour root  
- Authentification par clé SSH  
- Mises à jour régulières  
- Mots de passe forts

### DNS

- Vérification des fichiers de zone  
- Filtrage via pare-feu

### Web

- Ne pas stocker de fichiers sensibles dans le répertoire public  
- Vérifier les permissions  
- Validation des entrées utilisateurs

### Mail

- Configurer SPF, DKIM, DMARC  
- Vérification via MXToolbox  
- Forcer TLS/SSL  
- Restreindre le relais SMTP

---

# Risques résiduels & réaction en cas d'incident

## Risques résiduels

1. **Panne chez l’hébergeur (réseau ou matériel)**  
   ➤ Sauvegardes sur un autre site

2. **Failles zero-day**  
   ➤ Appliquer rapidement les correctifs dès publication

## Réaction en cas d’incident

| Service | RPO | Justification RPO | RTO | Justification RTO |
|---------|-----|--------------------|-----|--------------------|
| VPS     | 24h | Sauvegardes quotidiennes | 2h  | Tous les services tournent dessus |
| DNS     | 0h  | Perte inacceptable de config | 1h  | Tous les services dépendent du DNS |
| Mail    | 2h  | Sauvegardes régulières | 4h  | Moyens de remplacement temporaire |
| Web     | 1h  | Sauvegardes horaires (commandes, produits) | 3h  | Vitrine principale |

---

# Amélioration continue

Pour garantir une amélioration continue optimale :

- Implémenter une **surveillance continue**  
- Appliquer des **mises à jour régulières**  
- **Réagir rapidement** aux vulnérabilités détectées

---

# Annexe IA

J'ai utilisé l’IA pour corriger l’orthographe et la grammaire.

![Capture d'écran 2025-05-15 145736](https://github.com/user-attachments/assets/45e8c1b4-1c18-444a-9d8f-65910a73fe4a)

Je l'ai aussi utilisé pour générer des tableaux pour rendre mieux sur le wiki : 

![image](https://github.com/user-attachments/assets/7a59c582-0ab1-490f-9661-7c32b9b624d7)
