
Noms des auteurs :  Benjamin, Simon

Date de réalisation : 07-02-25


## 1. Premier container

### 1.1. Hello World 

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande ?

 1. Le client Docker a communiqué avec le serveur Docker (le démon).
 2. Le serveur Docker a téléchargé l'image « hello-world » depuis Docker Hub.
 3. Le serveur Docker a créé un conteneur à partir de cette image, ce qui a généré le message que vous lisez.
 4. Le serveur Docker a envoyé ce message au client Docker, qui l'a affiché dans votre terminal.


### 1.2.  Observer un container


Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ? 
-->a723c72FF301
2. Quel est son nom ? 
-->upbeat_brown
3. Quel est son état ? 
-->Exited
4. Quel est le nom de son image ?  Avez-vous vu au point 1.1. d''où cette image provenait ? 
-->L'image provient du docker Hub et son nom est hello-world 
5. Quelle commande le container a-t-il exécutée ? 
-->/hello
6. Si vous avez installé Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique ? 
--> Oui dans la partie containers

### 1.3. Les images 

1. Quelles informations voyez-vous ?  Quel est le lien avec ce que vous avez observé auparavant ? 
--> On voit les informations du dossier hello-world
2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  
-->Les deux sont les mêmes. La différence est que sur le cmd, il fait une moyenne et sur l'interface met en claire
3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque ! 
-->la commande est _docker system prune -a_ le -a permet de supprimer les containers et les images qui sont arrêter ou exited.

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? 
--> Le i est pour indiquer _interactive_ et le t est pour le _terminal_
2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? 
-->_bash_ : la commande une fois exécutée dans le conteneur, lancera un shell bash
3. Dans le container, quels sont les processus présents?  Et leurs PIDs? 
-->## ID : 1 et 7 
4. Avec quel utilisateur êtes-vous loggé? 
-->Root
5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 
-->nameserver 192.168.65.7, on a bien accès à internet car on peut bien ping l'adresse 8.8.8.8

### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container?  
-->172.17.0.3
2.  Votre container a-t'il des **ports** ouverts?  
-->Pas de port ouvert


### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 
-->Le container nginx tourne bien sûr le port 80 en TCP cependant sur l'interface les ports ne sont pas affichés : 

![image](https://github.com/user-attachments/assets/0a5d13be-b6e1-4dbd-b345-a68179597182)

![image](https://github.com/user-attachments/assets/a5c65354-e032-4c98-953f-5548bafdfca5)



## 3. Construire des images

### 3.1. Figer un container 
-->Pour figer un container, il suffit de taper la commande _docker stop_ : 

![image](https://github.com/user-attachments/assets/15839cb6-73d5-4f3c-9da8-b8ea61e794b1)


### 3.2. Créer une image sur base d'un Dockerfile

  FROM nginx:latest
  RUN apt update
  RUN apt install -y nano net-tools
  COPY index.html /usr/share/nginx/html

--> index.html représente un fichier qui sera votre page d'accueil. Pour lancer le processus qui construira votre image vous devez tapez : _ docker build -t <nom de l'image> ._ 

## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python