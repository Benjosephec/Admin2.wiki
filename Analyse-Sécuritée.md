# Liste des biens à protéger : 

1. Le serveur VPS : 

- Le vps est l'infrastructure générale qui sert à héberger les différents services qui tourneront sur celui-ci. Le type de bien est logique/virtuel, qui est dépendant de ressources physiques. C'est quoi l'impact en cas de problème : l'attaquant a accès aux données complètes, il a un contrôle total sur l'infrastructure, il peut rendre les services et le système complètement indisponible.

2. Le service DNS : 

- Service qui permet de traduire des noms de domaines en adresse IPv4, ce service est essentiel pour pouvoir accéder au service de web et de mail. Sans ce service, ils ne serraient pas actifs. Le type de bien est logique, car ce service est totalement dépendant du vps, si le vps est attaqué, le dns est vulnérable et peut être modifié à la guise de l'attaquant. Les impacts en cas de problèmes : l'attaquant peut faire des redirections sur des sites malveillants (phishing), il peut rendre le service dns indisponible et potentiellement perdre des clients si site de vente. 

3. Le service Web : 

- Ce service permet de mettre en route des sites accessibles, il permet de mettre en ligne/héberger des sites ou des applications via le VPS. Le type de bien est logique, car tout comme le service DNS, le service est dépendant de deux facteurs. Le vps et le service DNS. Si le vps est down ou attaqué, le service sera par définition inaccessible. De plus, si le service dns est rendu inaccessible ou même attaqué, l'attaquant peut utiliser le service afin de rediriger les clients/personnes sur des sites de fraudes. L'impact en cas de problèmes : l'attaquant peut utiliser le service à des fins non éthiques (site de fraude, phishing…), vol de donnés, injection de code malveillant,  

4. Le service Mail

- Ce service permet d'envoyer et de réceptionner des mails, tout ça est également géré par le vps. Tout comme le service Dns et web, ce service est dépendant des autres. Si le service DNS est attaqué, et est rendu inaccessible, le service de mail ne pourra donc pas tourner et on ne pourra pas envoyer de mail. L'impact en cas de problèmes : l'envoie de spam, envoie de mail contenant des sites vers du phishing.

# Liste des vulnérabilités et des menaces qui pèsent sur les biens

## Le serveur VPS : 

### Vulnérabilités : 
Voici toutes les vulnérabilités qu'on a identifiées pour le serveur vps : 

- Accès root non protéger ou pas asser sécurisé.
- Utilisations de logiciel trop ancien/obsolète. 
- Mot de passe trop faible. 
- Configuration et sécurisation trop faible.

### Menaces : 

- L'attaquant pourrait prendre la place de root et mettre en pérille le vps et ses accès.
- L'utilisation de logiciel trop ancien ou obsolète n'utilisera pas les dernières versions pour le vps et pourrait corrompre des fichiers ou ne pas les faire fonctionner. 
- L'attaquant pourrait prendre le contrôle en effectuant un brut force sur le mot de passe afin de se connecter au vps.
- Configuration faible ce qui permet l'entrée sut le vps relativement simple.


## Le service DNS : 

### Vulnérabilités : 
Voici toutes les vulnérabilités qu'on a identifiées pour le service dns : 

- Mauvaise configuration des zones 
- Accès non sécurisé 

### Menaces : 

- La mauvaise redirection de zones, pourrait causer des problèmes de redirection sur le site, voir aucune redirection.
- Accès trop simple au dns et permet donc la redirection sur des sites de phishing.

## Le service Web : 

### Vulnérabilités : 
Voici toutes les vulnérabilités qu'on a identifiées pour le service web :

- Fichier mal caché.
- Mauvaise gestion des permissions des fichiers.
- Injection SQL

### Menaces : 

- Exposition des fichiers permet donc la modification des données et l'obtention de données voir la suppression.
- La mauvaise gestion des fichiers, pourrait empêcher l'écriture des données et donc ne pas enregistrer des données entrantes.
- Les injections pouvant modifier les données de la base de données.

## Le service Mail : 

### Vulnérabilités : 
Voici toutes les vulnérabilités qu'on a identifiées pour le service mail :

- Mauvaise configuration du SPF, DKIM, DMARC.
- Mauvaise sécurisation du service mail.
- SMTP configuré en open relay (ouvert). 

### Menaces : 

- La mauvaise configuration du SPF pourrait permettre à l'attaquant de prendre possession de nos adresses mail et de notre identité, le DKIM (clé cryptographique) pourrait donc ne pas confirmer nos mails et donc les envoyer en spam ou autres, le DMARC la non-vérification des mails et tous les envoyer en quarantaine ou dans les spams. 
— Accès au service mail et suppression des mails, du dkim, du spf, du dmarc.
- Utilisation du serveur de mail à des fins non éthique qui pourrait servir pour envoyer des spams, envoie de mail de phishing…,

# Évaluer les menaces

| Service        | Menace                                                                 | Vraisemblance | Impact     | Niveau de risque |
|----------------|------------------------------------------------------------------------|----------------|------------|-----------------|
| **VPS**        | Accès root via mot de passe faible                                     | Élevée         | Élevé      |  **Élevé**      |
|                | Logiciels obsolètes                                                    | Moyenne        | Élevé      |  **Élevé**      |
|                | Configuration faible                                                   | Élevée         | Moyen      |  **Élevé**      |
| **DNS**        | Mauvaise configuration des zones → redirections incorrectes            | Moyenne        | Moyen      |  **Moyen**      |
|                | Accès non sécurisé → redirection vers sites de phishing                | Élevée         | Élevé      |  **Élevé**      |
| **Web**        | Fichiers sensibles accessibles                                         | Moyenne        | Moyen      |  **Moyen**      |
|                | Mauvaises permissions fichiers → blocage ou fuite de données           | Moyenne        | Moyen      |  **Moyen**      |
|                | Injection SQL → vol/modif de données                                   | Élevée         | Élevé      |  **Élevé**      |
| **Mail**       | SPF/DKIM/DMARC mal configurés → usurpation et spam                     | Élevée         | Élevé      |  **Élevé**      |
|                | Mauvaise sécurisation du service mail                                  | Moyenne        | Élevé      |  **Élevé**      |
|                | SMTP en open relay → envoi de spam/phishing                            | Élevée         | Élevé      |  **Élevé**      |


# Choisir et mettre en œuvre des contre-mesures pour contrer les risques

Pour contrer les mesures, les solutions proposées sont : 

*VPS :*
- Désactivation du ssh pour root
- Mettre en place une authentification par clé ssh 
- Mettre le système à jour de manière régulière 
- Application de mots de passe fort

*DNS :*
- Vérification et validation du fichier de zone
- Pare-feu pour filtrer les requêtes DNS

*Web :*
- Ne pas stocker les fichiers importants au même niveau que le site
- Vérifier et Valider les permissions sur tous les fichiers
- Filtrer et valider les entrées utilisateurs

*Mail :*

- Configurer correctement le DNS (SPF, DMARC, DKIM)
- Utiliser des outils pour vérifier la bonne configuration tel que MXToolbox
- Forcer TLS/SSL pour la connexion
- Utiliser les ports SMTP utilisé uniquement 
— Configurer les serveurs pour relayer seulement les serveurs utilisés. 

# Prévoir les risques résiduels et organiser la réaction en cas d’incident (détection, réaction et récupération)

* RPO (Recovery Point Objective) : La durée maximale d’indisponibilité ne doit pas permettre une perte de données supérieure à 6 heures. Il est donc important de faire une backup au moins toutes les 6 heures.

* RTO (Recovery Time Objective) : La durée maximale acceptable pour rétablir le service est de 12 heures. Ce temps peut changer en fonction du service concerné.

| Service | RPO  | RTO  |
|---------|------|------|
| VPS     | 6h   | 12h  |
| DNS     | 2h   | 4h   |
| Web     | 3h   | 6h   |
| Mail    | 2h   | 4h   |

# Amélioration continue

Afin d’avoir une amélioration continue optimal, il est essentiel d'implémenter une surveillance continue et des mesures préventives afin de détecter les vulnérabilités dès leur apparition afin de minimiser les risques. Il est aussi nécessaire de faire des mises à jour régulières afin de répondre à de nouvelles menaces ou de vulnérabilités non corrigées.