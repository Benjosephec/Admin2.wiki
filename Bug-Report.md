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

**Screenshots à insérer :**
- Résultat normalement attendu :

![image](https://github.com/user-attachments/assets/6f5b641c-9aa6-4272-ae4f-3df38be25eee)

- Message d’erreur affiché sur le site PHP.

![image](https://github.com/user-attachments/assets/e348b723-850d-4687-83a8-8f26ebe7e4e0)

- Logs d’erreur Apache / PHP.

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



# 3. Explication du problème


---

# 4. Correction du bug


---

# 5. Validation

## Procédure

---

## Vérification


---