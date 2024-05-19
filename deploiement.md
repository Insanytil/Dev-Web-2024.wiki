# Résumé coaching 6.a
```diff
+ Le groupe a pu mettre en ligne l'application développée dans son état actuel.
+ Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix. 

+ Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …
+ Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie. 
+ Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …  
+ Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.
```

## 1. Choix du serveur d'hébergement

**Frontend :**

Notre frontend, une application web développée en Angular, est déployée en utilisant Nginx comme serveur web. Nginx joue le rôle de reverse-proxy, routant le trafic HTTP et HTTPS vers notre application Angular. Pour garantir une connexion sécurisée, nous avons intégré un conteneur Certbot dédié à la génération et au renouvellement automatique des certificats SSL/TLS.

L'ensemble de notre déploiement frontend est encapsulé dans des conteneurs Docker, ce qui facilite la gestion et la mise à l'échelle de notre infrastructure. En outre, l'utilisation de Docker nous permet de maintenir un environnement de développement et de production cohérent, ce qui simplifie les déploiements successifs et les mises à jour de notre application.

Ainsi, en combinant l'utilisation de Docker avec un VPS et des outils comme Nginx et Certbot, nous avons pu déployer notre projet de manière efficace, en assurant la disponibilité, la sécurité et les performances nécessaires pour répondre aux besoins de nos utilisateurs.

## 2. Choix du serveur d'hébergement

**Backend :**

Pour héberger notre backend, développé en Golang, ainsi que notre base de données MySQL, nous avons opté pour l'utilisation d'un VPS. Cette décision nous donne un contrôle total sur le déploiement et la configuration de notre infrastructure backend. Afin de garantir une gestion efficace des ressources et une isolation des services, nous avons choisi d'utiliser Docker.

En utilisant Docker, nous avons créé des conteneurs distincts pour notre application backend et notre base de données. Le conteneur Golang héberge notre API et traite toutes les requêtes provenant de notre application frontend via le serveur Nginx. Ce conteneur est également connecté à notre base de données MySQL pour la gestion des données.

## 3. Technique de déploiement

[Schéma + explication de la méthodologie de déploiement du code sur le serveur.  Quand le code est-il déployé/mis à jour?  Quelles sont les étapes?  Les outils utilisés?  Avez-vous mis de l'automatisation en place? ]

<img width="1200" src="https://github.com/Insanytil/Dev-Web-2024/assets/132346999/a401a73f-d507-4b6d-b759-2061d1c107c8">


## 4. Automatisation (CI/CD)


