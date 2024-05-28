# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs

_[La descriptions des différents types d'utilisateurs de l'application, par exemple :
]_
* Administrateur : [Explication du métier]

* Client connecté : [Description des spécificités de cet utilisateur, de ses besoins spécifiques et de ses droits d'accès]

* Secrétaire: [Description des spécificités de cet utilisateur, de ses besoins spécifiques et de ses droits d'accès]

# 2. EPICs

_Chaque étudiant décrit ici un EPIC, avec les maquettes associées, pour bien comprendre globalement l'application. La liste des fonctionnalités ("User Stories) des Epic est listée. (Le détail n'est pas obligatoire dans un premier temps.)_

## 2.1 Gestion de l'authentification des utilisateurs

### 2.1.1 Description
En tant qu'utilisateur de l'application "local eat", je veux pouvoir m'authentifier de manière sécurisée afin d'accéder aux fonctionnalités de l'application, notamment la recherche de produits locaux, la gestion de mes favoris et la communication avec les producteurs.

### 2.1.2 Tâches incluses

#### 1. Mise en place de l'interface utilisateur pour l'authentification
- Créer une page de connexion où les utilisateurs pourront saisir leur nom d'utilisateur (ou adresse e-mail) et leur mot de passe.
- Concevoir une page d'inscription permettant aux nouveaux utilisateurs de créer un compte en fournissant un nom d'utilisateur, une adresse e-mail et un mot de passe.

#### 2. Implémentation de la logique d'authentification côté front-end
- Intégrer la validation des données saisies par les utilisateurs lors de la connexion et de l'inscription.
- Afficher des messages d'erreur pertinents en cas de saisie incorrecte ou de compte inexistant.

#### 3. Développement de l'API REST pour gérer l'authentification
- Mettre en place des endpoints permettant l'inscription et la connexion des utilisateurs.
- Assurer la sécurité des données en utilisant des méthodes d'encryption basiques pour stocker les mots de passe des utilisateurs dans la base de données MySQL.

#### 4. Gestion des sessions utilisateur
- Générer et envoyer un cookie "token" sécurisé aux utilisateurs lorsqu'ils se connectent avec succès.
- Configurer une durée de validité limitée pour les sessions afin de garantir la sécurité et la confidentialité des utilisateurs.

#### 5. Intégration de fonctionnalités supplémentaires pour les comptes producteurs
- Permettre aux utilisateurs de passer du statut de client standard à celui de producteur en fournissant des informations supplémentaires telles que leur adresse, leur nom et leur numéro de contact.
- Ajouter des fonctionnalités permettant aux producteurs de gérer différentes entreprises de produits locaux, notamment la gestion des produits, des commandes et des informations de contact.

### 2.1.3 Critères d'acceptation
- Les utilisateurs peuvent s'inscrire et se connecter avec succès à l'application en utilisant un nom d'utilisateur (ou une adresse e-mail) et un mot de passe.
- Les sessions utilisateur sont gérées de manière sécurisée à l'aide de cookies "token" avec une durée de validité limitée.
- Les données d'authentification sont stockées de manière sécurisée dans la base de données MySQL.
- Les fonctionnalités supplémentaires pour les comptes producteurs sont correctement intégrées et fonctionnelles.

## 2.2 Gestion des produits de la compagnie

### 2.1.1 Description

En tant que producteur de l'application "local eat", je veux pouvoir accéder aux produits de ma compagnie afin de mieux gérer les stocks, le prix et le développement de ma compagnie

### 2.1.2 Tâches incluses

#### 1. Mise en place de la création d'une compagnie
- Créer un encadré avec un boutons pour afficher le formulaire de création de compagnie
- Développer un formulaire pour permettre aux producteur de crée leur propre compagnie

#### 2. Mise en place de la possibilité de quitter ou de rejoindre la ou une compagnie
- Ajout des boutons rejoindre compagnie et quitter compagnie
- Le bouton rejoindre compagnie permet de donner accès à un formulaire qui permet de saisir un nom de compagnie et un mot de passe pour rejoindre la compagnie
- Le bouton quitter la compagnie récupère la compagnie actuelle et supprime le producteur de celle-ci

#### 3. Développement de la base de donnée permettant de stocker une grande quantité de produit et de catégories
- Mise en place des différentes tables dans la base de donnée telle que la table catégories, la table produits, la table catalog_details
- Ajout des données pour les catégories et les produits (pour catégorie, nous avons ID, name, description) (pour produit, nous avons ID, name, category_id, description, picture)

#### 4. Développement de l'interface "Ajouter un produit"
- Mise en place d'un encadré avec une image + ou l'on peut cliquer dessus pour afficher un formulaire d'ajout de produit
- Mise en place d'un formulaire contenant un SELECT avec les catégories ainsi qu'un SELECT avec les produits + un input quantité + un input prix

#### 5. Affichage des produits précédemment ajouté et stockage des informations dans la base de donnée
- Lors le producteur clique sur ajouter ce produit après avoir rempli les différentes fonctionnalités du formulaire, le produit ajouté s'affichera à coté avec un image, un nom, une description,...


### 2.1.3 Critères d'acceptation
- Il est possible de rejoindre ou crée un compagnie que si on est producteur
- Les produits sont correctement ajouté à la base de donnée et sont toujours en lien avec une compagnie
- Les producteurs ont toujours un affiche des différents produits qu'ils possèdent dans la compagnie
- Le produit s'ajoute bien et il n'est pas possible de faire de doublon avec le même produit.

# 3. User Stories

_Mettre ici le lien vers le logiciel que vous utiliser pour définir votre backlog, ou décrire directement les US ici i c'est votre choix._
_Au fur et à mesure de l'avancement di projet, vous complèterez les User Stories. Il est attendu un soin tout particulier pour la description des US personelles. Le nom de l'auteur de l'US est clairement indiqué dans le backlog._

Pour rappel, une US analysée comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code, numéro ou nom unique, permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

Fournir également avant d'implémenter : 
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, 
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté

## US1 : En tant qu'utilisateur, je souhaite pouvoir m'inscrire depuis la page web afin d'accéder à l'application

- **Lien vers l'épic** : [Gestion de l'authentification des utilisateurs](https://github.com/Insanytil/Dev-Web-2024/wiki/Epic-Us-Backlog#21-gestion-de-lauthentification-des-utilisateurs)
- **Code unique** : US1
- **Valeur pour le client** : Permet aux utilisateurs de créer un compte et d'accéder aux fonctionnalités de l'application via l'interface web.
- **Description** : L'utilisateur peut accéder à la page d'inscription depuis l'écran d'accueil de l'application web. Après avoir fourni un nom d'utilisateur, une adresse e-mail et un mot de passe, les informations sont envoyées à l'API pour enregistrement dans la base de données.
- **Critères d'acceptation** :
  - L'utilisateur peut accéder à la page d'inscription depuis l'écran d'accueil de l'application web.
  - L'utilisateur doit fournir un nom d'utilisateur, une adresse e-mail valide et un mot de passe.
  - Les informations d'inscription sont envoyées à l'API via une requête HTTP POST.
  - L'API enregistre les informations dans la base de données.
  - Un message de confirmation est affiché si l'inscription est réussie.

## US2 : En tant qu'utilisateur, je souhaite pouvoir me connecter depuis la page web afin d'accéder à mon compte

- **Lien vers l'épic** : [Gestion de l'authentification des utilisateurs](https://github.com/Insanytil/Dev-Web-2024/wiki/Epic-Us-Backlog#21-gestion-de-lauthentification-des-utilisateurs)
- **Code unique** : US2
- **Valeur pour le client** : Permet aux utilisateurs enregistrés d'accéder à leur compte et aux fonctionnalités associées via l'interface web.
- **Description** : L'utilisateur peut accéder à la page de connexion depuis l'écran d'accueil de l'application web. Après avoir saisi son nom d'utilisateur (ou adresse e-mail) et son mot de passe, les informations sont envoyées à l'API pour authentification.
- **Critères d'acceptation** :
  - L'utilisateur peut accéder à la page de connexion depuis l'écran d'accueil de l'application web.
  - L'utilisateur doit saisir son nom d'utilisateur (ou adresse e-mail) et son mot de passe.
  - Les informations de connexion sont envoyées à l'API via une requête HTTP POST.
  - L'API authentifie l'utilisateur en vérifiant les informations dans la base de données.
  - L'utilisateur est redirigé vers la page principale de l'application web si l'authentification est réussie.
  - Un message d'erreur est affiché en cas de saisie incorrecte.

## US3 : En tant qu'utilisateur, je souhaite pouvoir réinitialiser mon mot de passe depuis la page web si je l'oublie

- **Lien vers l'épic** : [Gestion de l'authentification des utilisateurs](https://github.com/Insanytil/Dev-Web-2024/wiki/Epic-Us-Backlog#21-gestion-de-lauthentification-des-utilisateurs)
- **Code unique** : US3
- **Valeur pour le client** : Permet aux utilisateurs de récupérer l'accès à leur compte en cas d'oubli de mot de passe via l'interface web.
- **Description** : L'utilisateur peut accéder à la page de réinitialisation de mot de passe depuis l'écran de connexion de l'application web. Après avoir saisi son adresse e-mail, les informations sont envoyées à l'API qui envoie un e-mail de réinitialisation contenant un lien sécurisé pour choisir un nouveau mot de passe.
- **Critères d'acceptation** :
  - L'utilisateur peut accéder à la page de réinitialisation de mot de passe depuis l'écran de connexion de l'application web.
  - L'utilisateur doit saisir son adresse e-mail.
  - Les informations de réinitialisation sont envoyées à l'API via une requête HTTP POST.
  - L'API envoie un e-mail de réinitialisation à l'adresse saisie, contenant un lien sécurisé pour choisir un nouveau mot de passe.
  - Le lien de réinitialisation redirige l'utilisateur vers la page de modification de mot de passe.

## US4 : En tant que producteur, je souhaite pouvoir m'ajouter des produits dans ma compagnie pour les mettre à disposition des utilisateurs

- **Vidéo d'explication** : https://www.youtube.com/watch?v=UZZf9CuebZg
- **Lien vers l'épic** : [gestion des produits de la compagnie](https://github.com/Insanytil/Dev-Web-2024/wiki/Epic-Us-Backlog#22-gestion-des-produits-de-la-compagnie)
- **Code unique** : US4
- **Valeur pour le client** :  Permet aux producteurs au sein d'une compagnie de mettre à disposition pour les utilisateurs sur le site, des produits avec une certaine quantité et un certain prix
- **Description** : Le producteur peut accéder à son profil, et lorsqu'un compagnie est crée ou rejointe, celui ci peut voir les produits de sa compagnie et en ajouter grâce à un encadré (form), cet encadré contient un SELECT qui récupére les catégories de la table catégorie en backend et un autre SELECT qui récupère les produits de la table produits en fonction de la catégorie sélectionnée auparavant. 
Le producteur peut par la suite saisir un prix et une quantité et ajouter son produit.
Ce produit s'affichera par la suite a coté avec toutes les informations récupérée du backend (image du produit, nom, description, quantité, prix)

- **Critères d'acceptation** :
  - Le producteur ne peut pas ajouter de produit si il n'est pas dans une compagnie
  - Le producteur doit saisir un prix et une quantité
  - Les informations du produit sont envoyé à l'API pour être ajouté à la base de donnée
  - Le producteur voit les produits qu'il a ajouté instantanément
