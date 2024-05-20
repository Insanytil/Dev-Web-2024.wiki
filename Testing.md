# Résumé coaching 8
```diff
PAR GROUPE
+ Le groupe présente bien, sur le wiki, la stratégie de testing mise en place : Quels tests (unitaire, intégration, API, end2end, …) et pourquoi?  
+ Tous les étudiants comprennent les différences entre les types de tests utilisés

+ Les étudiants ont mis en place au moins des tests unitaires
+ Les étudiants indiquent s'ils ont mis d'autres types de tests en place : tests d'intégration, d'API, End2End et montre des exempes
+ Sur le wiki, le groupe présente le choix de l'outil pour chaque type de tests
+ Le groupe indique ce qu'ils ont utilisé comme DB pour leurs tests (autre que production?)

```

```diff
INDIVIDUEL
+ Chaque étudiant a mis des tests unitaires en oeuvre pour son US personnelle (ou une autre au besoin, en concertation avec le coach).   
+ Chaque étudiant a écrit sur le wiki un bilan des tests qu'il a réalisés, sur base d'un rapport de testing et de son interprétation, avec le code coverage.
+ Chaque étudiant a réfléchi aux valeurs d'input à utiliser pour les tests, et présente cette analyse dans la page "Tests" du wiki, notamment en fournissant un tableau valeurs d'input/résultat attendu
+ Les tests sont intéressants, couvrent bien l'US et passent.  L'étudiant est capable de les expliquer. 
```

# 1. Présentation globale des tests

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

# 2. Tests effectués

## 2.1 Tests unitaires : Outils et Bilan

### US1 & US2

#### Outil de Test Utilisé
Les tests unitaires ont été réalisés en utilisant **Angular Testing Framework** avec **Jasmine** et **Karma**. Jasmine permet d'écrire les tests tandis que Karma est utilisé pour les exécuter dans différents navigateurs.

#### Nombre de Tests
Pour les deux composants principaux de l'application, à savoir la page de **signup** et la page de **login**, nous avons mis en place un total de **23 tests unitaires**.

- **SignupComponent** : 13 tests
- **LoginComponent** : 10 tests

#### Code Coverage
Les tests unitaires ont permis de couvrir environ **95%** du code des composants testés. Les principales fonctionnalités et cas d'erreur ont été couverts.

#### Méthodologie pour le Choix des Valeurs d'Input
Pour les valeurs d'input, nous avons utilisé une approche systématique couvrant :
- Les cas normaux (valeurs valides)
- Les cas limites (par exemple, mots de passe courts)
- Les cas d'erreur (valeurs manquantes, formats incorrects)

#### Tableaux Input/Output Utilisés
Pour structurer les tests, nous avons utilisé les tableaux suivants :

**SignupComponent:**

| Input Username  | Input Password    | Input Email         | Expected Output       |
|-----------------|-------------------|---------------------|-----------------------|
| "test"          | "password123"     | "test@example.com"  | Form valid            |
| ""              | "password123"     | "test@example.com"  | Form invalid          |
| "test"          | ""                | "test@example.com"  | Form invalid          |
| "test"          | "password123"     | ""                  | Form invalid          |
| "test"          | "pass"            | "test@example.com"  | Form invalid          |
| "test"          | "password123"     | "test"              | Form invalid          |

**LoginComponent:**

| Input Username  | Input Password    | Expected Output       |
|-----------------|-------------------|-----------------------|
| "test"          | "password123"     | Form valid            |
| ""              | "password123"     | Form invalid          |
| "test"          | ""                | Form invalid          |
| "test"          | "pass"            | Form invalid          |
| ""              | ""                | Form invalid          |

#### Détail des Tests Réalisés

**Tests pour SignupComponent:**

1. Le composant est créé avec succès.
2. Le formulaire est invalide lorsqu'il est vide.
3. Le formulaire est valide lorsque tous les champs sont remplis correctement.
4. Le formulaire est invalide si l'email est incorrect.
5. Le formulaire est invalide si le mot de passe est trop court.
6. Le formulaire est invalide si le mot de passe est manquant.
7. Le formulaire est invalide si le nom d'utilisateur est manquant.
8. Le formulaire est invalide si l'email est manquant.
9. Le formulaire est invalide si l'email et le mot de passe sont manquants.
10. Le formulaire est invalide si le nom d'utilisateur et l'email sont manquants.
11. Le formulaire est invalide si le nom d'utilisateur et le mot de passe sont manquants.
12. Le formulaire appelle la méthode `signup` lors de la soumission.
13. La méthode `signup` utilise correctement le service d'authentification simulé.

**Tests pour LoginComponent:**

1. Le composant est créé avec succès.
2. Le formulaire est invalide lorsqu'il est vide.
3. Le formulaire est valide lorsque tous les champs sont remplis correctement.
4. Le formulaire est invalide si le mot de passe est trop court.
5. Le formulaire est invalide si le mot de passe est manquant.
6. Le formulaire est invalide si le nom d'utilisateur est manquant.
7. Le formulaire est invalide si le nom d'utilisateur et le mot de passe sont manquants.
8. Le formulaire appelle la méthode `login` lors de la soumission.
9. La méthode `login` utilise correctement le service d'authentification simulé.

#### Couverture des Tests Concernés
Les tests couvrent principalement les aspects suivants :
- Validation des formulaires (présence et format des champs)
- Intégrité des composants Angular
- Interaction avec les services d'authentification simulés
- Comportement des composants lors de la soumission des formulaires

#### Lien vers le Code des Tests
Le code des tests peut être consulté sur le dépôt GitHub du projet à l'adresse suivante : 
- [Test du component de signup](https://github.com/Insanytil/Dev-Web-2024/blob/main/local_eat/web/src/app/components/signup/signup.component.spec.ts)
- [Test du component de login](https://github.com/Insanytil/Dev-Web-2024/blob/main/local_eat/web/src/app/components/login/login.component.spec.ts)

#### Contribution Étudiante
Ces tests unitaires ont été mis en place par Mateo Verbiest, en tant que partie intégrante du projet académique visant à garantir la robustesse et la fiabilité de l'application web développée.

## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan 

### US1 & US2

#### Outil de Test Utilisé
Les tests d'intégration ont été réalisés en utilisant les bibliothèques **testing**, **net/http/httptest** et **github.com/stretchr/testify/assert** de Golang. Ces outils permettent de simuler des requêtes HTTP et de vérifier les réponses de l'API.

#### Nombre de Tests
Nous avons mis en place un total de **4 tests d'intégration** couvrant les principales routes de l'API :

- **TestSignup** : Tests de l'inscription des utilisateurs
- **TestLogin** : Tests de la connexion des utilisateurs
- **TestAuthenticate** : Tests de l'authentification des utilisateurs
- **TestLogout** : Tests de la déconnexion des utilisateurs

#### Code Coverage
Les tests d'intégration couvrent environ **85%** des fonctionnalités des routes de l'API, en mettant l'accent sur les cas d'utilisation principaux et les erreurs potentielles.

#### Méthodologie pour le Choix des Valeurs d'Input
Les valeurs d'input ont été choisies de manière systématique pour couvrir :

- Les cas normaux (inscription et connexion avec des données valides)
- Les cas d'erreur (données manquantes ou incorrectes, erreurs serveur)
- Les cas limites (tentative de duplication, utilisation de jetons expirés ou invalides)

#### Tableaux Input/Output Utilisés

**TestSignup:**

| Input                          | Expected Output                 |
|-------------------------------|----------------------------------|
| Username, Password, Email valides | 200, `{}`                        |
| Données manquantes              | 400, `{"error":"Invalid request"}` |
| Duplication d'utilisateur       | 400, `{"error":"Invalid request"}` |
| Erreur serveur                  | 500, `{"error":"Internal server error"}` |

**TestLogin:**

| Input                          | Expected Output                        |
|-------------------------------|-----------------------------------------|
| Username, Password, Email valides | 200, `{}`, token valide                 |
| Données manquantes              | 400, `{"error":"Invalid request"}`        |
| Mot de passe incorrect          | 400, `{"error":"Invalid password"}`       |
| Nom d'utilisateur/Email incorrect | 400, `{"error":"Invalid username or email"}` |
| Erreur serveur                  | 500, `{"error":"Internal server error"}` |

**TestAuthenticate:**

| Input              | Expected Output              |
|--------------------|-------------------------------|
| Jeton valide       | 200, `{"user":"username"}`    |
| Absence de jeton   | 401, `""`                     |
| Jeton invalide     | 401, `""`                     |
| Jeton expiré       | 401, `""`                     |

**TestLogout:**

| Input              | Expected Output              |
|--------------------|-------------------------------|
| Jeton valide       | 200, `{}`, token supprimé     |
| Absence de jeton   | 400, `{"error":"Not logged in"}` |

#### Couverture des Tests Concernés
Les tests couvrent principalement les aspects suivants :

- Validation des formulaires d'inscription et de connexion
- Gestion des sessions utilisateur (création, validation et suppression de jetons JWT)
- Gestion des erreurs et des cas d'utilisation courants
- Interaction avec la base de données MySQL pour la création et la vérification des utilisateurs

#### Lien vers le Code des Tests
Le code des tests peut être consulté sur le dépôt GitHub du projet à l'adresse suivante : 
- [Test auth routes](https://github.com/Insanytil/Dev-Web-2024/blob/main/local_eat/api/main_test.go)

#### Contribution Étudiante
Ces tests d'intégration ont été mis en place par Mateo Verbiest, dans le cadre du projet académique visant à garantir la robustesse et la fiabilité de l'API développée.

## 2.3 Tests end-to-end : Bilan 

[A indiquer : 
- l'outil de test
- le nombre de test, 
- le code coverage
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
- si cela est relevant, l'étudiant qui a mis en place le système permettant d'effectuer les tests.
]

# 3. Rapport de test et interprétation



# 4. Tests individuels (a priori pour US personnelles)

## 4.1 Etudiant 1

_[Bilan personnel de la réalisation des tests, ce que l'étudiant a testé.]_

_[Lien vers le code de test produit par l'étudiant]_

_[Nombre de tests réalisés, avec des Tableaux de valeurs input/output utilisés pour comprendre la philosophie des tests]_

## 4.2 Etudiant 2

## 4.3 Etudiant 3

## 4.4 Etudiant 4

