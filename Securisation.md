# Résumé coaching 9
```diff
ANALYSE DE SECURITE
+ Le groupe a effectué et documenté sur le wiki une analyse de sécurité correcte, en identifiant les biens à protéger et en estimant les menaces et les risques associés.
+ Le groupe a identifié des contre-mesures adéquates pour l'ensemble des menaces identifiées.  
+ Le groupe connait et documente les limites de son travail de sécurisation (risques résiduels, …)
+ Le groupe a réfléchi au suivi des aspects sécurité du projet tout au long du cycle de vie du projet
+ Un diagramme de flux de données est attendu
	
SECURISATION	
+ Le groupe a mis en place les éléments de sécurité demandés dans le cadre du cours. Le groupe justifie et implémente correctement les mesures de sécurité au niveau du serveur (Utilisation https, version à jour / patchée, réflexion sur le hardening du serveur -par ex : pas d’autre port ouvert-, gestion des connexions et sessions, disponibilité, …), au niveau logiciel ( Librairies / Framework utilisés à jour, XSS, SQLi,gestion/stockage des mots de passe, ... ) et de la DB ( Inaccessible de l’extérieur, permissions / rôles définis adéquatement, backup, …)
	
VALIDATION DE LA SECURITE
+ Les étudiants ont utilisé des outils extérieurs pour valider la sécurisation de leur site, et présentent les résultats sur le wiki
+ Les étudiants ont compris, interprété et pris en compte les retours donnés par les outils extérieurs et corrigé les failles de sécurité éventuellement identifiées
	
ASPECTS LEGAUX	
+ Le wiki présente les contraintes légales auquel est soumis le site web (notamment RGPD)
+ Le wiki présente ce qui a été mis en place, ou aurait dû être mis en place, pour respecter le prescrit légal (traitement des données, backup, …)

```
# 1. Analyse de la sécurité

## 1.1 Biens à protéger

Les principaux biens à protéger dans l'application "local_eat" sont :

- Le serveur : Pour assurer la disponibilité de l'application et permettre aux utilisateurs d'y accéder.
- La base de données : Pour garantir l'intégrité des données stockées et éviter toute altération non autorisée.
- Le code source : Pour assurer le bon fonctionnement de l'application et éviter toute manipulation malveillante.

## 1.2 Risques

### Serveur :
- Menaces : DDoS, XSS, failles cryptographiques.
- Probabilité : DDoS pourrait être hautement probable, XSS et failles cryptographiques moins probables.
- Impact : Un DDoS entraînerait une interruption totale du service, tandis que les attaques XSS et les failles cryptographiques pourraient compromettre l'intégrité et la confidentialité des données.

### Base de données :
- Menaces : Injection SQL.
- Probabilité : Moyenne à haute.
- Impact : L'injection SQL pourrait entraîner la divulgation ou la modification non autorisée des données sensibles.

### Code source :
- Menaces : Injection de code malveillant.
- Probabilité : Faible à moyenne.
- Impact : L'injection de code malveillant pourrait entraîner des failles de sécurité dans l'application et potentiellement compromettre les données.

## 1.3 Contre-mesures

### Serveur :
- Mise en place d'une protection contre les DDoS avec des services spécialisés ou des pare-feu.
- Utilisation de HTTPS pour chiffrer la communication entre le serveur et les clients.
- Configuration de pare-feu pour limiter l'accès au serveur aux seules connexions nécessaires.

### Base de données :
- Utilisation de requêtes paramétrées dans l'API Golang pour éviter les injections SQL.
- Configuration stricte des autorisations d'accès à la base de données pour limiter l'accès aux seules opérations nécessaires.

### Code source :
- Utilisation de CSP pour limiter les risques de XSS côté frontend.
- Mise en œuvre de validations côté client pour prévenir les injections de code malveillant.
- Application régulière des correctifs de sécurité et des mises à jour pour maintenir le code source à jour.

## 1.4 Suivi de la sécurisation

- Mise en place d'un système de logs pour surveiller les activités suspectes et les tentatives d'accès non autorisées.
- Réalisation de tests réguliers de pénétration pour détecter les failles de sécurité potentielles.
- Surveillance active des mises à jour de sécurité et application rapide des correctifs nécessaires.
- Mise en place de procédures de réponse aux incidents en cas de compromission de la sécurité.

## 1.5 Diagramme de flux de données


# 2. Sécurisation

[Tout ce qui a été mis en place pour sécuriser l'application, le serveur, la DB, ... ]

# 3. Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

# 4. Cadre légal

## 4.1 Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]

## 4.2 Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

# 5. Bilan et Limites

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi? Quelles sont les limites ? Et les améliorations à envisager ?]













