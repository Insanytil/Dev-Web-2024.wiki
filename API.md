# Résumé coaching 5.a
```diff
+ Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
+ La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
"Pour chaque ressource, une section détaille au moins : 
* la description de la ressource
* les endpoints associés et les méthodes pour y accéder
* les éventuels paramètres disponibles
* un exemple de requête
* un exemple de réponse"
+ L'API respecte globalement les principes REST
+ Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
+ Le groupe utilise un outil adéquat dédié pour tester son API lors du développement

```
## 1. Choix de conception pour l'API
Nous avons choisi d'identifier les appels de l'api par une route principale "api" avant le reste de la route. Les routes suivantes définissent le groupe de tâches que cette route gère ("/api/auth" est la route qui gère les services d'authentification). Une fois le groupe de tâches défini, le reste de la route désigne la méthode spécifique choisie ("/api/auth/signup" permet de s'inscrire et donc de créer un compte utilisateur). Toute la documentation de l'api est directement disponible en appelant la route "/swagger/index.html". La documentation, géré via swagger, permet de directement tester les différentes routes.
  
## 2. Documentation de l'API
### Auth
* GET /api/auth/authenticate
    * Description: Validate user token
    * Success: 200 USER AUTHENTICATED
    * Failure: 401 UNAUTHORIZED
* Example:  
  
![image](https://github.com/Insanytil/Dev-Web-2024/assets/132346999/400197a2-58cc-48d8-907e-fd22d514309f)  
  
![image](https://github.com/Insanytil/Dev-Web-2024/assets/132346999/09c514b7-b814-4de7-ab17-72cb4e09dc95)

* POST /api/auth/login
    * Description: Send username and password to receive a token in a cookie
    * Parameters: User info in the body of the request  
![image](https://github.com/Insanytil/Dev-Web-2024/assets/132346999/b9dfe1e5-e300-496d-abd3-2ce03d45cd71)  
    * Success: 200 USER AUTHENTICATED
    * Failure: 400 INVALID REQUEST
    * Failure: 500 INTERNAL SERVER ERRROR
* Example:  
  
![image](https://github.com/Insanytil/Dev-Web-2024/assets/132346999/0ff138ad-e646-4060-a8c1-c190a76bb293)  
  
![image](https://github.com/Insanytil/Dev-Web-2024/assets/132346999/bd377c5e-8f83-4520-8c0c-8a6c1087612c)

* POST /api/auth/signup
    * Description: Send user data to create a new user
    * Parameters: User info in the body of the request  
![image](https://github.com/Insanytil/Dev-Web-2024/assets/132346999/b9dfe1e5-e300-496d-abd3-2ce03d45cd71)  
    * Success: 201 USER CREATED
    * Failure: 400 INVALID REQUEST
    * Failure: 500 INTERNAL SERVER ERRROR
    * Example:  
  
![image](https://github.com/Insanytil/Dev-Web-2024/assets/132346999/e40a91fd-3c92-4c8c-852b-c51f66e5020f)

## 3. Outils utilisés pour développer et tester l'API 
* [swaggo](https://github.com/swaggo/swag) (version de swagger pour golang)