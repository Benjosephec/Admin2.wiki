# 1. Bug report

## Titre

**Impossible de se connecter à la base de données MariaDB depuis un site PHP — base créée manuellement , problème après redémarrage du container**

---

## Descriptif du bug

Lors de la mise en place de notre site PHP, la connexion à la base de données MariaDB fonctionnait à la première exécution. Cependant, lors d'un redémarrage du container MariaDB, la connexion échouait.

- **Résultat normalement attendu :**\
  Le site PHP doit pouvoir se connecter automatiquement à la base MariaDB dès son lancement, même après redémarrage du container MariaDB.

- **Résultat obtenu (bug) :**\
  Le site PHP affiche une erreur de connexion à la base de données après redémarrage du container MariaDB.

- Résultat normalement attendu :

![image](https://github.com/user-attachments/assets/6f5b641c-9aa6-4272-ae4f-3df38be25eee)

- Message d’erreur affiché sur le site PHP.

![image](https://github.com/user-attachments/assets/e348b723-850d-4687-83a8-8f26ebe7e4e0)

- Trace Wireshark : 

![image](https://github.com/user-attachments/assets/1e988ded-310e-4512-9334-fb1cc57f9168)

- Logs d’erreur Apache / SQL.

![image](https://github.com/user-attachments/assets/ec747efd-f35d-4478-adc2-274021fb63da)


---

## Descriptif du système

- **Infrastructure impliquée :**\
  Site PHP hébergé dans un container Docker, base de données MariaDB hébergée dans un autre container sur le même VPS.

*(Schéma d’infrastructure à insérer ici.)*

- **Logiciels utilisés :**

  - MariaDB version : 11.1.6
  - Docker version : 20.10.24
  - Php version : 8.3.19


- **Configurations utilisées :**\
  Base de données créée manuellement via MariaDB CLI dans son container.

---

## Étapes pour reproduire le bug

1. Créer la base de données manuellement dans le container MariaDB via la console.
2. Lancer le site PHP depuis un autre container Docker.
3. La connexion fonctionne une première fois.
4. Redémarrer le container MariaDB.
5. La connexion échoue.
---


# 2. Analyse du problème

## Symptôme 1

- **Commande :**\
  Connexion manuelle depuis le container PHP :

```bash
mysql -h <ip_container_mariadb> -u <user> -p
```

- **Résultat obtenu :**\
  `Access denied for user 'user'@'%' (using password: YES)`\
  *(Screenshot à insérer.)*

- **Conclusion :**\
  Les accès distants pour l’utilisateur MariaDB ne sont pas configurés correctement dans le container, car la base et les utilisateurs n’existent plus.

---

## Symptôme 2

- **Commande :**\
  Vérification des utilisateurs MariaDB dans le container :

```sql
SELECT user, host FROM mysql.user;
```

- **Résultat obtenu :**\
  Aucun utilisateur pour l'hôte `%` (utilisateur absent).

*(Screenshot à insérer.)*

- **Conclusion :**\
  Le site PHP étant dans un autre container, MariaDB rejette la connexion car les utilisateurs n’existent plus suite au redémarrage.

# 3. Explication du problème

Le problème est que la base de donnée qui a été créer manuellement, sans un volume persistant directement dans un container. Suite à ça, lors du redémarrage du container MariaDB, toutes les données, y compris les bases de données créé, les utilisateurs sont perdus, car les données n'ont pas été sauvegarder en dehors du container.

## Lors de la première exécution : 
- Le container MariaDB tourne sans problème.
- La/Les base(s) de données et les utilisateurs sont créés correctement.

## Lors du redémarrage : 
- Le container est recréé sans volume associé.
- La/les base(s) de données sont supprimé (MariaDB a été réinitialisé)

## Conclusion : 
Le redémarrage du container MariaDB à "supprimé" les données des utilisateurs créé manuellement, et donc l'accès à la page products.php n'était pas possible.


---

# 4. Correction du bug

Pour commencer, on a troubleshoot les fichiers afin de trouver la source du problème. 

## 1. 

On avait mis la mauvaise adresse ip, on a donc corrigé le problème et remis la correcte.

## 2. 

On a regardé les utilisateurs qui étaient présents, et comme indiquer précédemment, au redémarrage du container, la base de donnée et les utilisateurs ont été supprimés. On a donc dû créer un fichier qui au début du service créer un utilisateur afin d'avoir un utilisateur fonctionnel.

<img width="318" alt="image" src="https://github.com/user-attachments/assets/cf0d1eac-590b-4775-84c3-09f3950d7e54" />

<img width="447" alt="image" src="https://github.com/user-attachments/assets/7916a84e-f4ed-41f6-abe9-0cf1f5ed2a36" />


## 3. 

Par la suite, on a vérifié le fichier de la db pour voir si il existait. Résultat, il n'existait pas ! Comme les utilisateurs, au redémarrage du container, la base de donnée a été supprimé. Comme pour les utilisateurs, on a écrit un fichier afin de créer une base de donnée au lancement du container. 

<img width="1330" alt="image" src="https://github.com/user-attachments/assets/6227b2fd-767d-495b-8834-6f92ff06ebae" />


---

# 5. Validation

## Procédure

Après l'écriture des fichiers, on a relancé le container MariaDB et tout fonctionnait correctement.

---

## Vérification

Le site est donc bien accessible et communique bien avec la db : 

![image](https://github.com/user-attachments/assets/6f5b641c-9aa6-4272-ae4f-3df38be25eee)
---