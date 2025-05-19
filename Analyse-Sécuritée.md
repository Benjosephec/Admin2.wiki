# Schéma Réseau : 

![image](https://github.com/user-attachments/assets/bd250f35-e47c-497d-b5e6-47db859a1241)

# Liste des biens à protéger

## 1. Le serveur VPS

- Le VPS est l'infrastructure générale qui sert à héberger les différents services qui tourneront sur celui-ci. Le type de bien est logique/virtuel, qui est dépendant de ressources physiques. C'est quoi l'impact en cas de problème : l'attaquant a accès aux données complètes, il a un contrôle total sur l'infrastructure, il peut rendre les services et le système complètement indisponibles.

## 2. Le service DNS

- Service qui permet de traduire des noms de domaines en adresse IPv4, ce service est essentiel pour pouvoir accéder au service de web et de mail. Sans ce service, ils ne seraient pas actifs. Le type de bien est logique, car ce service est totalement dépendant du VPS. Si le VPS est attaqué, le DNS est vulnérable et peut être modifié à la guise de l'attaquant. Les impacts en cas de problème : l'attaquant peut faire des redirections sur des sites malveillants (phishing), il peut rendre le service DNS indisponible et potentiellement faire perdre des clients si site de vente.

## 3. Le service Web

- Ce service permet de mettre en route des sites accessibles, il permet de mettre en ligne/héberger des sites ou des applications via le VPS. Le type de bien est logique, car tout comme le service DNS, le service est dépendant de deux facteurs : le VPS et le service DNS. Si le VPS est down ou attaqué, le service sera par définition inaccessible. De plus, si le service DNS est rendu inaccessible ou même attaqué, l'attaquant peut utiliser le service afin de rediriger les clients/personnes sur des sites de fraude. L'impact en cas de problème : l'attaquant peut utiliser le service à des fins non éthiques :

- Fraude et phishing : l'attaquant peut mettre en place des sites frauduleux dans le but de récupérer les données personnelles des utilisateurs.
- Vol de données : si le service n'est pas bien sécurisé, cela peut entraîner un accès non autorisé à des infos sensibles.
- Injection de code malveillant : si le service est compromis, les attaquants peuvent injecter du code (XSS "type d'attaque qui utilise tous les langages", SQLi "Injections qui s'attaquent directement à la base de données", etc...)

### Comment protéger les données ?

1. **Chiffrement des données** : utiliser un HTTPS pour garantir la sécurité des communications.  
2. **Mises à jour régulières** : assurer que le VPS ait toujours les dernières versions pour la sécurité.  
3. **Sauvegarde régulière** : mettre en place des sauvegardes régulières pour récupérer les données en cas de panne.

## 4. Le service Mail

- Ce service permet d'envoyer et de réceptionner des mails, tout cela est également géré par le VPS. Tout comme les services DNS et Web, ce service est dépendant des autres. Si le service DNS est attaqué et est rendu inaccessible, le service de mail ne pourra donc pas tourner et on ne pourra pas envoyer de mail. L'impact en cas de problème : l'envoi de spam, envoi de mails contenant des sites de phishing.

- Vol de données : un email mal sécurisé peut exposer les données sensibles des utilisateurs.
- Spam et potentiel phishing : le service mail peut être utilisé pour envoyer des mails en spam contenant des sites de phishing pour de potentielles fraudes.
- Intrusion : si l'attaquant arrive à s'introduire dans le service mail, il peut se faire passer pour l'admin du service, ou encore accéder à des données de la victime.

### Comment protéger ?

1. **Chiffrement des mails** : utilisation de protocoles tels que TLS pour chiffrer et protéger l'envoi de mail.  
2. **Authentification renforcée** : mettre en place un système d'authentification à deux facteurs (A2F).  
3. **Filtre anti-spam/anti-phishing** : empêcher la propagation des spams et des emails de phishing.

---

# Liste des vulnérabilités et des menaces qui pèsent sur les biens

## Le serveur VPS

### Vulnérabilités & Menaces

Voici toutes les vulnérabilités qu'on a identifiées pour le serveur VPS :

- **Confidentialité** : exposition des mots de passe ou des clés SSH  
- **Intégrité** : modification non autorisée des fichiers Docker  
- **Disponibilité** : défaillance des services de Docker, mises à jour non planifiées, exposition des ports

## Le service DNS

### Vulnérabilités & Menaces

Voici toutes les vulnérabilités qu'on a identifiées pour le service DNS :

- **Confidentialité** : surveillance de la cache, potentielles fuites d'informations de zones  
- **Intégrité** : falsification des enregistrements et empoisonnement de la cache  
- **Disponibilité** : épuisement des ressources et attaques amplifiées

## Le service Web/NGINX

### Vulnérabilités & Menaces

Voici toutes les vulnérabilités qu'on a identifiées pour le service Web :

- **Confidentialité** : fuite des informations via HTTP, listage de répertoires  
- **Intégrité** : téléversement de fichiers à des fins non éthiques  
- **Disponibilité** : attaque DDOS/HTTP flood, saturation des connexions

## Le service Mail

### Vulnérabilités & Menaces

Voici toutes les vulnérabilités qu'on a identifiées pour le service Mail :

- **Confidentialité** : communication non chiffrée  
- **Intégrité** : usurpation des adresses, potentielle altération de contenu  
- **Disponibilité** : saturation de la file d'attente, spam, boucles d'erreurs

## Le service PHP

### Vulnérabilités & Menaces

Voici toutes les vulnérabilités qu'on a identifiées pour le service PHP :

- **Confidentialité** : divulgation des chemins internes ou des variables d'environnement (.env)  
- **Intégrité** : inclusion de fichiers non autorisés, exécution de code non autorisé  
- **Disponibilité** : script qui s'exécute à l'infini, blocage des workers

## Le service DB

### Vulnérabilités & Menaces

Voici toutes les vulnérabilités qu'on a identifiées pour le service DB :

- **Confidentialité** : accès non autorisé aux données  
- **Intégrité** : risque limité (avec le mode read-only)  
- **Disponibilité** : attaque déni de service affectant les performances

---

# Évaluer les menaces

*(Insérer ici le tableau des menaces en Markdown tel qu’il est dans le document original)*

---

# Choisir et mettre en œuvre des contre-mesures pour contrer les risques

### VPS :

- Désactivation du SSH pour root  
- Mettre en place une authentification par clé SSH  
- Mettre le système à jour de manière régulière  
- Application de mots de passe forts

### DNS :

- Vérification et validation du fichier de zone  
- Pare-feu pour filtrer les requêtes DNS

### Web :

- Ne pas stocker les fichiers importants au même niveau que le site  
- Vérifier et valider les permissions sur tous les fichiers  
- Filtrer et valider les entrées utilisateurs

### Mail :

- Configurer correctement le DNS (SPF, DMARC, DKIM)  
- Utiliser des outils pour vérifier la bonne configuration tels que MXToolbox  
- Forcer TLS/SSL pour la connexion  
- Utiliser uniquement les ports SMTP nécessaires  
- Configurer les serveurs pour relayer seulement les serveurs utilisés

---

# Prévoir les risques résiduels et organiser la réaction en cas d’incident

## Risques résiduels

1. **Risque de panne chez l’hébergeur** (matériel ou réseau), qui sont généralement atténués grâce à des systèmes de redondance. Cependant, ces incidents peuvent toujours survenir, comme l’a montré l’incendie chez OVH en 2021.

**Solution** : conserver les sauvegardes – ou au moins les plus critiques – sur un emplacement différent de celui des données principales.

2. **Failles de type zero-day** sur les services utilisés : il s’agit de vulnérabilités inconnues du public et non encore corrigées par les développeurs, mais qui peuvent être exploitées par des attaquants malveillants.

**Solution** : maintenir tous les services à jour dès qu’un correctif de sécurité est publié, afin de réduire le temps d’exposition à ces vulnérabilités.

## Réaction en cas d'incident

*(Insérer ici le tableau RPO/RTO en Markdown tel qu’il est dans le document original)*

---

# Amélioration continue

Afin d’avoir une amélioration continue optimale, il est essentiel d'implémenter une surveillance continue et des mesures préventives afin de détecter les vulnérabilités dès leur apparition pour minimiser les risques. Il est aussi nécessaire de faire des mises à jour régulières afin de répondre à de nouvelles menaces ou à des vulnérabilités non corrigées.

---

# Annexe IA

J'ai utilisé l’IA pour corriger l’orthographe et la grammaire.
# Liste des biens à protéger

## 1. Le serveur VPS

- Le VPS est l'infrastructure générale qui sert à héberger les différents services qui tourneront sur celui-ci. Le type de bien est logique/virtuel, qui est dépendant de ressources physiques. C'est quoi l'impact en cas de problème : l'attaquant a accès aux données complètes, il a un contrôle total sur l'infrastructure, il peut rendre les services et le système complètement indisponibles.

## 2. Le service DNS

- Service qui permet de traduire des noms de domaines en adresse IPv4, ce service est essentiel pour pouvoir accéder au service de web et de mail. Sans ce service, ils ne seraient pas actifs. Le type de bien est logique, car ce service est totalement dépendant du VPS. Si le VPS est attaqué, le DNS est vulnérable et peut être modifié à la guise de l'attaquant. Les impacts en cas de problème : l'attaquant peut faire des redirections sur des sites malveillants (phishing), il peut rendre le service DNS indisponible et potentiellement faire perdre des clients si site de vente.

## 3. Le service Web

- Ce service permet de mettre en route des sites accessibles, il permet de mettre en ligne/héberger des sites ou des applications via le VPS. Le type de bien est logique, car tout comme le service DNS, le service est dépendant de deux facteurs : le VPS et le service DNS. Si le VPS est down ou attaqué, le service sera par définition inaccessible. De plus, si le service DNS est rendu inaccessible ou même attaqué, l'attaquant peut utiliser le service afin de rediriger les clients/personnes sur des sites de fraude. L'impact en cas de problème : l'attaquant peut utiliser le service à des fins non éthiques :

- Fraude et phishing : l'attaquant peut mettre en place des sites frauduleux dans le but de récupérer les données personnelles des utilisateurs.
- Vol de données : si le service n'est pas bien sécurisé, cela peut entraîner un accès non autorisé à des infos sensibles.
- Injection de code malveillant : si le service est compromis, les attaquants peuvent injecter du code (XSS "type d'attaque qui utilise tous les langages", SQLi "Injections qui s'attaquent directement à la base de données", etc...)

### Comment protéger les données ?

1. **Chiffrement des données** : utiliser un HTTPS pour garantir la sécurité des communications.  
2. **Mises à jour régulières** : assurer que le VPS ait toujours les dernières versions pour la sécurité.  
3. **Sauvegarde régulière** : mettre en place des sauvegardes régulières pour récupérer les données en cas de panne.

## 4. Le service Mail

- Ce service permet d'envoyer et de réceptionner des mails, tout cela est également géré par le VPS. Tout comme les services DNS et Web, ce service est dépendant des autres. Si le service DNS est attaqué et est rendu inaccessible, le service de mail ne pourra donc pas tourner et on ne pourra pas envoyer de mail. L'impact en cas de problème : l'envoi de spam, envoi de mails contenant des sites de phishing.

- Vol de données : un email mal sécurisé peut exposer les données sensibles des utilisateurs.
- Spam et potentiel phishing : le service mail peut être utilisé pour envoyer des mails en spam contenant des sites de phishing pour de potentielles fraudes.
- Intrusion : si l'attaquant arrive à s'introduire dans le service mail, il peut se faire passer pour l'admin du service, ou encore accéder à des données de la victime.

### Comment protéger ?

1. **Chiffrement des mails** : utilisation de protocoles tels que TLS pour chiffrer et protéger l'envoi de mail.  
2. **Authentification renforcée** : mettre en place un système d'authentification à deux facteurs (A2F).  
3. **Filtre anti-spam/anti-phishing** : empêcher la propagation des spams et des emails de phishing.

---

# Liste des vulnérabilités et des menaces qui pèsent sur les biens

## Le serveur VPS

### Vulnérabilités & Menaces

Voici toutes les vulnérabilités qu'on a identifiées pour le serveur VPS :

- **Confidentialité** : exposition des mots de passe ou des clés SSH  
- **Intégrité** : modification non autorisée des fichiers Docker  
- **Disponibilité** : défaillance des services de Docker, mises à jour non planifiées, exposition des ports

## Le service DNS

### Vulnérabilités & Menaces

Voici toutes les vulnérabilités qu'on a identifiées pour le service DNS :

- **Confidentialité** : surveillance de la cache, potentielles fuites d'informations de zones  
- **Intégrité** : falsification des enregistrements et empoisonnement de la cache  
- **Disponibilité** : épuisement des ressources et attaques amplifiées

## Le service Web/NGINX

### Vulnérabilités & Menaces

Voici toutes les vulnérabilités qu'on a identifiées pour le service Web :

- **Confidentialité** : fuite des informations via HTTP, listage de répertoires  
- **Intégrité** : téléversement de fichiers à des fins non éthiques  
- **Disponibilité** : attaque DDOS/HTTP flood, saturation des connexions

## Le service Mail

### Vulnérabilités & Menaces

Voici toutes les vulnérabilités qu'on a identifiées pour le service Mail :

- **Confidentialité** : communication non chiffrée  
- **Intégrité** : usurpation des adresses, potentielle altération de contenu  
- **Disponibilité** : saturation de la file d'attente, spam, boucles d'erreurs

## Le service PHP

### Vulnérabilités & Menaces

Voici toutes les vulnérabilités qu'on a identifiées pour le service PHP :

- **Confidentialité** : divulgation des chemins internes ou des variables d'environnement (.env)  
- **Intégrité** : inclusion de fichiers non autorisés, exécution de code non autorisé  
- **Disponibilité** : script qui s'exécute à l'infini, blocage des workers

## Le service DB

### Vulnérabilités & Menaces

Voici toutes les vulnérabilités qu'on a identifiées pour le service DB :

- **Confidentialité** : accès non autorisé aux données  
- **Intégrité** : risque limité (avec le mode read-only)  
- **Disponibilité** : attaque déni de service affectant les performances

---

# Évaluer les menaces

*(Insérer ici le tableau des menaces en Markdown tel qu’il est dans le document original)*

---

# Choisir et mettre en œuvre des contre-mesures pour contrer les risques

### VPS :

- Désactivation du SSH pour root  
- Mettre en place une authentification par clé SSH  
- Mettre le système à jour de manière régulière  
- Application de mots de passe forts

### DNS :

- Vérification et validation du fichier de zone  
- Pare-feu pour filtrer les requêtes DNS

### Web :

- Ne pas stocker les fichiers importants au même niveau que le site  
- Vérifier et valider les permissions sur tous les fichiers  
- Filtrer et valider les entrées utilisateurs

### Mail :

- Configurer correctement le DNS (SPF, DMARC, DKIM)  
- Utiliser des outils pour vérifier la bonne configuration tels que MXToolbox  
- Forcer TLS/SSL pour la connexion  
- Utiliser uniquement les ports SMTP nécessaires  
- Configurer les serveurs pour relayer seulement les serveurs utilisés

---

# Prévoir les risques résiduels et organiser la réaction en cas d’incident

## Risques résiduels

1. **Risque de panne chez l’hébergeur** (matériel ou réseau), qui sont généralement atténués grâce à des systèmes de redondance. Cependant, ces incidents peuvent toujours survenir, comme l’a montré l’incendie chez OVH en 2021.

**Solution** : conserver les sauvegardes – ou au moins les plus critiques – sur un emplacement différent de celui des données principales.

2. **Failles de type zero-day** sur les services utilisés : il s’agit de vulnérabilités inconnues du public et non encore corrigées par les développeurs, mais qui peuvent être exploitées par des attaquants malveillants.

**Solution** : maintenir tous les services à jour dès qu’un correctif de sécurité est publié, afin de réduire le temps d’exposition à ces vulnérabilités.

## Réaction en cas d'incident

*(Insérer ici le tableau RPO/RTO en Markdown tel qu’il est dans le document original)*

---

# Amélioration continue

Afin d’avoir une amélioration continue optimale, il est essentiel d'implémenter une surveillance continue et des mesures préventives afin de détecter les vulnérabilités dès leur apparition pour minimiser les risques. Il est aussi nécessaire de faire des mises à jour régulières afin de répondre à de nouvelles menaces ou à des vulnérabilités non corrigées.

---

# Annexe IA

J'ai utilisé l’IA pour corriger l’orthographe et la grammaire.

![Capture d'écran 2025-05-15 145736](https://github.com/user-attachments/assets/45e8c1b4-1c18-444a-9d8f-65910a73fe4a)

Je l'ai aussi utilisé pour générer des tableaux pour rendre mieux sur le wiki : 

![image](https://github.com/user-attachments/assets/7a59c582-0ab1-490f-9661-7c32b9b624d7)
