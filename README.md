# TP3 REST : Microservices « Calculatrice » avec Spring Boot

Ce dépôt contient les deux microservices Maven Spring Boot 4.0.9 du TP3 :
- `calcul-service/` (port `8081`) : expose `/calcul/...`
- `historique-service/` (port `8082`) : expose `/operations/...` et appelle `calcul-service` via `RestClient`

---

## Comment construire et lancer sans IntelliJ

Dans deux terminaux distincts :

```bash
# Terminal 1 : calcul-service (port 8081)
cd calcul-service
mvn clean package
java -jar target/calcul-service-0.0.1-SNAPSHOT.jar

# Terminal 2 : historique-service (port 8082)
cd historique-service
mvn clean package
java -jar target/historique-service-0.0.1-SNAPSHOT.jar
```

Extraits de logs obtenus au démarrage :
- `calcul-service` :
  `Tomcat started on port 8081 (http) with context path '/'`
  `Started CalculServiceApplication in 3.747 seconds`
- `historique-service` :
  `Tomcat started on port 8082 (http) with context path '/'`
  `Started HistoriqueServiceApplication in 4.978 seconds`

---

## Réponses aux questions du TP

### Partie A.4 : Questions de conception

1. **Avantage et inconvénient de l'appel HTTP par rapport à un simple appel de méthode Java :**
   - *Avantage :* découplage et indépendance — `calcul-service` et `historique-service` peuvent être développés, démarrés, arrêtés, mis à jour et mis à l'échelle indépendamment.
   - *Inconvénient :* latence réseau plus élevée et risque de panne réseau ou d'indisponibilité d'un service distant (il faut gérer les erreurs de communication comme `503`).
2. **Si `calcul-service` est arrêté :**
   - *Continuent de fonctionner :* `GET /operations`, `GET /operations/{id}` et `DELETE /operations/{id}` sur `:8082`, car ils n'accèdent qu'à la mémoire locale d'`historique-service`.
   - *Échouent :* toutes les requêtes `GET :8081/calcul/...` (service arrêté), ainsi que `POST :8082/operations` et `PUT :8082/operations/{id}`, car ils doivent appeler `calcul-service` pour calculer le résultat.
3. **Pourquoi les deux microservices ne peuvent-ils pas écouter sur le même port ?**
   - Sur une même machine (`localhost`), un port TCP ne peut être lié (`bind`) que par un seul processus à la fois ; le second serveur échouerait au démarrage avec `Port ... was already in use`.
4. **Code HTTP renvoyé par `historique-service` quand `calcul-service` est injoignable :**
   - **`503 Service Unavailable`** (service temporairement indisponible à cause d'une dépendance externe arrêtée).

---

### Partie C : Correspondances et URL

#### Tableau de correspondance (C.2)

| Spring (TP3) | JAX-RS (TP2) | Rôle dans cet exemple |
| --- | --- | --- |
| `@RestController` | *(pas d'équivalent direct)* | Indique que la classe est un contrôleur REST dont les méthodes retournent directement la réponse HTTP (texte/JSON) |
| `@RequestMapping("/calcul")` | `@Path("/calcul")` sur la classe | Définit le préfixe d'URI de base pour toutes les méthodes du contrôleur |
| `@GetMapping("/somme")` | `@GET` + `@Path("/somme")` | Associe les requêtes HTTP `GET` sur `/calcul/somme` à la méthode `somme` |
| `produces = MediaType.TEXT_PLAIN_VALUE` | `@Produces(MediaType.TEXT_PLAIN)` | Spécifie que la réponse produite est au format texte brut (`text/plain`) |
| `@RequestParam("a") int a` | `@QueryParam("a") int a` | Extrait le paramètre `a` de la chaîne de requête (`?a=2`) et le convertit en `int` |
| `ResponseEntity.ok(...)` | `Response.ok(...).build()` | Construit une réponse HTTP avec le statut `200 OK` et un corps |

#### Origine des parties de l'URL (C.6)

| Partie de l'URL | Origine |
| --- | --- |
| `localhost:8081` | Machine locale et port fixé par `server.port` dans `application.properties` |
| `/calcul` | Annotation `@RequestMapping("/calcul")` de la classe `CalculController` |
| `/somme` | Annotation `@GetMapping(value = "/somme", ...)` de la méthode `somme` |
| `?a=2&b=3` | Paramètres de requête lus par `@RequestParam("a")` et `@RequestParam("b")` |

- **Question C.1 (comparaison avec l'URL du TP2 `http://localhost:8080/RestWebApp/api/calcul/somme?a=2&b=3`) :**
  Les segments `/RestWebApp` (nom du fichier `.war` déployé dans Tomcat) et `/api` (préfixe défini par `@ApplicationPath("/api")`) ont disparu. Chaque microservice démarre seul à la racine `/` de son propre Tomcat embarqué, et le port passe de `8080` à `8081`.
- **Question C.2 (envoyer `POST` au lieu de `GET` sur `/calcul/somme?a=2&b=3`) :**
  On obtient le code **`405 Method Not Allowed`** (avec l'en-tête `Allow: GET`), exactement comme au TP2.

---

### Partie D : Paramètres, erreurs et `@PathVariable`

- **Question D.1 (paramètre absent `?a=2` ou non entier `?a=abc&b=3`) :**
  Spring rejette la requête avec **`400 Bad Request`** dans les deux cas (au lieu de remplacer un paramètre absent par `0` comme le faisait JAX-RS au TP2). L'attitude de Spring est plus conforme à REST : une requête client incomplète ou mal typée doit être signalée comme erreur client (`400`) plutôt que produire un calcul silencieux avec une valeur par défaut arbitraire.
- **Question D.2 (champs de l'objet JSON d'erreur de Spring) :**
  Observé sur `GET /calcul/somme?a=2` et `GET /calcul/somme?a=abc&b=3` :
  ```json
  {"timestamp":"2026-12-06T18:37:36.843Z","status":400,"error":"Bad Request","path":"/calcul/somme"}
  ```
  Il contient les 4 champs : `timestamp`, `status`, `error`, `path`.
- **Question D.3 :**
  - `@RequestParam` correspond à `@QueryParam` (JAX-RS).
  - `@PathVariable` correspond à `@PathParam` (JAX-RS).
  - Pour lire l'identifiant dans `/operations/{id}`, on utilise **`@PathVariable`**.

---

### Partie E : JSON et négociation de contenu

- **Question E.1 :**
  Oui, les deux textes JSON sont équivalents pour un client car un objet JSON est un ensemble non ordonné de paires clé/valeur. Cette fois-ci, la conversion est assurée par **Jackson** (inclus dans Spring Boot).
- **Question E.2 (`Accept: application/xml` renvoie `406 Not Acceptable`) :**
  Même si la méthode Java ne précise pas `produces`, Spring Boot n'inclut par défaut que le convertisseur JSON (Jackson) et aucun convertisseur XML. Lors de la négociation de contenu, le serveur constate qu'il ne peut pas satisfaire `application/xml` (il répond d'ailleurs avec `Accept: application/json, application/*+json`) et rejette la requête avec `406 Not Acceptable`.

---

### Partie F : Tests exécutés (`curl -i`) et questions

#### F.6 Série de tests (les deux services démarrés)

| N° | Requête | Corps envoyé | Statut | Réponse obtenue |
| --- | --- | --- | --- | --- |
| 1 | `POST /operations` | `{"operateur":"somme","a":8,"b":2}` | `201 Created` | `Location: http://localhost:8082/operations/1` — `{"a":8,"b":2,"id":1,"operateur":"somme","resultat":10.0}` |
| 2 | `POST /operations` | `{"operateur":"division","a":7,"b":2}` | `201 Created` | `Location: http://localhost:8082/operations/2` — `{"a":7,"b":2,"id":2,"operateur":"division","resultat":3.5}` |
| 3 | `GET /operations` | Aucun | `200 OK` | `[{"a":8,"b":2,"id":1,"operateur":"somme","resultat":10.0},{"a":7,"b":2,"id":2,"operateur":"division","resultat":3.5}]` |
| 4 | `GET /operations/2` | Aucun | `200 OK` | `{"a":7,"b":2,"id":2,"operateur":"division","resultat":3.5}` |
| 5 | `GET /operations/99` | Aucun | `404 Not Found` | *(corps vide)* |
| 6 | `POST /operations` | `{"operateur":"division","a":7,"b":0}` | `400 Bad Request` | `{"erreur":"Erreur : division par 0 impossible"}` |
| 7 | `POST /operations` | `{"operateur":"racine","a":9,"b":0}` | `400 Bad Request` | `{"erreur":"Opérateur inconnu : racine"}` |

#### F.7 Expérience : arrêt puis relance de `calcul-service`

| N° | Requête | Corps envoyé | Statut | Réponse obtenue |
| --- | --- | --- | --- | --- |
| 8 | `GET /operations` | Aucun | `200 OK` | `[{"a":8,"b":2,"id":1,"operateur":"somme","resultat":10.0},{"a":7,"b":2,"id":2,"operateur":"division","resultat":3.5}]` |
| 9 | `GET /operations/1` | Aucun | `200 OK` | `{"a":8,"b":2,"id":1,"operateur":"somme","resultat":10.0}` |
| 10 | `POST /operations` (`calcul-service` arrêté) | `{"operateur":"produit","a":3,"b":4}` | `503 Service Unavailable` | `{"erreur":"Service de calcul indisponible"}` |
| 10b | `POST /operations` (`calcul-service` relancé) | `{"operateur":"produit","a":3,"b":4}` | `201 Created` | `Location: http://localhost:8082/operations/3` — `{"a":3,"b":4,"id":3,"operateur":"produit","resultat":12.0}` |

- **Question F.1 :**
  Les lectures (`GET /operations` et `GET /operations/1`) interrogent uniquement la `ConcurrentHashMap` en mémoire dans `historique-service` et n'ont pas besoin d'appeler `calcul-service`. Au TP2, tout était déployé dans une seule application `.war` sur un seul Tomcat : l'arrêt du service ou du serveur rendait à la fois le calcul et l'historique inaccessibles.
- **Question F.2 :**
  Sans le bloc `catch (ResourceAccessException e)`, l'exception non interceptée remonterait jusqu'au gestionnaire d'erreurs par défaut de Spring Boot, qui renverrait un statut **`500 Internal Server Error`** au lieu de `503 Service Unavailable`.

#### F.8 Modification : `PUT /operations/{id}`

| Situation | Statut | Corps de la réponse |
| --- | --- | --- |
| Aucune opération ne porte cet identifiant (`PUT /operations/99`) | `404 Not Found` | *(corps vide)* |
| Calcul impossible : division par 0 (`PUT /operations/1` avec `division`, `8`, `0`) | `400 Bad Request` | `{"erreur":"Erreur : division par 0 impossible"}` |
| Calcul impossible : opérateur inconnu (`PUT /operations/1` avec `racine`, `8`, `2`) | `400 Bad Request` | `{"erreur":"Opérateur inconnu : racine"}` |
| `calcul-service` injoignable (`PUT /operations/2` service arrêté) | `503 Service Unavailable` | `{"erreur":"Service de calcul indisponible"}` |
| Modification réussie (`PUT /operations/1` avec `produit`, `8`, `2`) | `200 OK` | `{"a":8,"b":2,"id":1,"operateur":"produit","resultat":16.0}` |

Vérification `GET /operations/1` : `200 OK`, corps `{"a":8,"b":2,"id":1,"operateur":"produit","resultat":16.0}`.

#### F.9 Suppression : `DELETE /operations/{id}`

| Situation / Test | Statut | Corps de la réponse |
| --- | --- | --- |
| Suppression réussie (`DELETE /operations/1`) | `204 No Content` | *(corps vide)* |
| Vérification après suppression (`GET /operations/1`) | `404 Not Found` | *(corps vide)* |
| Aucune opération ne porte cet identifiant (`DELETE /operations/1` une 2e fois) | `404 Not Found` | *(corps vide)* |

---

### Questions de synthèse

1. **Correspondance du tableau A.3 avec les étapes du TP :**
   - *Technologie / Résultat `.jar` / Serveur Tomcat embarqué :* B.1, B.3, B.4, C.5.
   - *Découpage en deux applications indépendantes :* B.1 + F.1 + F.7.
   - *Port (`8081`, `8082`) :* C.4, F.1.
   - *Adresse (suppression de `/RestWebApp/api`) :* C.6 (Q.C.1).
   - *Activation (`@SpringBootApplication` + `main`) :* B.4.
   - *Ressource REST (`@RestController` + `@RequestMapping`) & Verbes (`@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`) :* C.2, D.1, F.5, F.8, F.9.
   - *Paramètres (`@RequestParam`, `@PathVariable`, `@RequestBody`) :* C.2, D.4, F.5.
   - *Réponse HTTP (`ResponseEntity`) :* C.2, D.2, E.4, F.5, F.8, F.9.
   - *Conversion JSON (Jackson) :* E.1, E.2, E.3.
   - *Création des objets (`@Service`, injection par constructeur, singleton sans `static`) :* C.1, C.2, F.4.
   - *Communication HTTP (`RestClient`) :* F.3, F.5, F.6, F.7.
2. **Tableau de correspondance complet des annotations JAX-RS (TP2) / Spring (TP3) :**

| JAX-RS (TP2) | Spring (TP3) |
| --- | --- |
| `@ApplicationPath("/api")` sur `RestApplication` | `@SpringBootApplication` sur `...Application` (racine `/`) |
| `@Path("/...")` sur la classe | `@RestController` + `@RequestMapping("/...")` |
| `@GET` (+ `@Path("/...")`) | `@GetMapping("/...")` |
| `@POST` | `@PostMapping` |
| `@PUT` + `@Path("/{id}")` | `@PutMapping("/{id}")` |
| `@DELETE` + `@Path("/{id}")` | `@DeleteMapping("/{id}")` |
| `@Produces(...)` | Attribut `produces = ...` de `@GetMapping` (JSON par défaut pour un objet) |
| `@Consumes(MediaType.APPLICATION_JSON)` + paramètre objet | `@RequestBody` sur le paramètre objet |
| `@QueryParam("a")` | `@RequestParam("a")` |
| `@PathParam("id")` | `@PathVariable("id")` |
| `Response` (`Response.ok(...)`, `status(...)`, `created(...)`, `noContent()`) | `ResponseEntity` (`ok(...)`, `badRequest()`, `status(...)`, `created(...)`, `notFound()`, `noContent()`) |
| *(new / attributs static)* | `@Service` + injection par constructeur |

3. **Commandes pour construire et lancer sans IntelliJ :**
   Dans chaque dossier (`calcul-service` puis `historique-service`) : `mvn clean package` puis `java -jar target/<nom>-0.0.1-SNAPSHOT.jar` (ou directement `mvn spring-boot:run`).
4. **Un microservice est-il un service web ? Un service web est-il toujours un microservice ?**
   Oui, dans ce TP chaque microservice (`calcul-service` et `historique-service`) est un service web REST exposé via HTTP/JSON. En revanche, un service web n'est pas toujours un microservice : au TP2, `RestWebApp.war` était un service web monolithique regroupant le calcul et l'historique dans une seule application déployée sur un Tomcat externe, et non un microservice autonome.
5. **Problème de l'URL fixe dans `application.properties` avec 3 exemplaires de `calcul-service` :**
   Avec `calcul.service.url=http://localhost:8081`, `historique-service` n'appelle qu'une seule adresse/port fixe (par exemple `8081`) : les autres instances (ex. sur `8083`, `8084`) ne reçoivent aucune requête et la charge n'est pas répartie. De plus, si l'instance `8081` tombe, `historique-service` échoue même si les autres sont actives (problème résolu au TP4 par la découverte de services et le load balancing).
6. **Principe *stateless* et stockage de la liste des opérations :**
   Le principe *stateless* interdit au serveur de mémoriser l'état d'une *session client* entre deux requêtes (comme un utilisateur connecté ou un panier en session). La liste des opérations dans `historique-service` est l'état persistant des **ressources** de l'application (comme une base de données) : chaque requête HTTP reste autonome et contient toutes les informations nécessaires pour être traitée sans contexte de session client.
7. **Répétition de `POST /operations` vs `PUT /operations/1` :**
   - Envoyer deux fois le même `POST /operations` crée **deux** ressources distinctes avec des identifiants différents (`id=1` puis `id=2`) : `POST` n'est **pas idempotent**.
   - Envoyer deux fois le même `PUT /operations/1` remplace deux fois la **même** ressource `1` avec les mêmes données : l'état du serveur après le 2e appel est identique à celui après le 1er appel : `PUT` est **idempotent**.
   - Ce comportement et ces réponses HTTP (`201` puis `201` pour `POST`, `200` puis `200` pour `PUT`) sont identiques à ceux du TP2.
