# Achat

Spring Boot microservices for purchasing, products, suppliers, invoices, and payments.

The repository contains two applications:

| Folder      | What it is                                    | Default URL             |
| ----------- | --------------------------------------------- | ----------------------- |
| `backend/api-gateway/` | Main entry point for the microservices | <http://localhost:8080> |
| `frontend/` | Angular 21 + Angular Material web UI          | <http://localhost:4200> |

The frontend has its own guide in [`../frontend/README.md`](../frontend/README.md).

## Microservices startup

From `backend/`, create the local environment file and launch the whole stack,
including the Angular frontend:

```powershell
Copy-Item .env.example .env
docker compose up --build
```

Open the frontend at <http://localhost:4200>. It sends `/api/...` requests
through its Nginx container to the API gateway at <http://localhost:8080>,
which removes the `/api` prefix before routing them to the microservices. The
gateway routes catalogue requests (`/produits`, `/stocks`,
`/categories-produits`) to the product service; supplier and sector requests
to the supplier service; and invoice, payment and operator requests to the
purchase service. The services are also available directly on ports 8081,
8082 and 8083. Config Server uses 8888 and Eureka uses 8761.
The observability and CQRS tools use Prometheus 9090, Grafana 3000, Zipkin
9411, and Axon Server 8024/8124.

The Compose stack creates one MySQL database per business service. Set
`APP_SEED_ENABLED=false` in `.env` to disable the local sample data.

### Metrics in Grafana

Prometheus scrapes the gateway and business services, and Grafana is provisioned
to use that Prometheus instance as its data source. Open
<http://localhost:3000/d/achat-microservices/achat-microservices> and choose a
service to view HTTP request rates/latency and Resilience4j circuit-breaker
calls, failure rate, and state. These panels populate after the relevant
services receive requests; circuit-breaker metrics appear after the breaker is
used at least once.

## Legacy monolith quick start

1. Start a local MySQL instance for the legacy monolith.
2. Start the API from the `backend/` folder (see [Local setup](#local-setup)):

   ```bash
   cd backend
   ./mvnw spring-boot:run
   ```

3. In a second terminal, start the web UI:

   ```bash
   cd frontend
   npm install
   npm start
   ```

4. Open <http://localhost:4200>. The Angular dev server forwards every `/api/...`
   request to the API on port 8089, so no CORS setup is needed.

## Requirements

- Java 21
- MySQL 8+
- Docker and Docker Compose are required for the microservices stack
- For the frontend: Node.js 22.12+ (or 20.19+ / 24+) and npm

## Legacy monolith local setup

The old application in `backend/src/` can still be run locally from Maven while
connecting to a MySQL instance running on your machine or in an existing
development environment. The current `compose.yaml` starts the microservices
stack, not the legacy monolith's single-database setup.

1. Create a local environment file (inside `backend/`):

   ```bash
   cp .env.example .env
   ```

2. Configure the database values in `.env` to match your local MySQL server:

   ```dotenv
   DB_URL=jdbc:mysql://localhost:3306/mydatabase?serverTimezone=UTC
   DB_USERNAME=root
   DB_PASSWORD=your-local-password
   ```

   Create `mydatabase` first if it does not exist, or change `DB_URL` to an
   existing local database. `JPA_DDL_AUTO=update` allows Hibernate to create
   and update the development tables.

3. Start the application from the `backend/` folder:

   ```bash
   ./mvnw spring-boot:run
   ```

> **Setup note:** Spring Boot imports `.env` through
> `spring.config.import=optional:file:.env[.properties]`. Keep `.env` in the
> `backend/` folder (the folder you start Maven from) and do not commit it; it
> is ignored by Git. The `.env.example` file is only a safe template. The `.env`
> file activates the `dev` profile and enables the development data seeder.

The seed data is inserted during application startup. It is limited to the
`dev` profile and runs only when `APP_SEED_ENABLED=true`. The seeder is
idempotent: restarting the application does not duplicate existing records.
The database credentials in `.env` are separate from API authentication;
development API authentication is currently disabled.

To disable seeding, set `APP_SEED_ENABLED=false` in `.env` and restart the
application.

### Environment variables

| Variable                 | Default                 | Purpose                                   |
| ------------------------ | ----------------------- | ----------------------------------------- |
| `SPRING_PROFILES_ACTIVE` | `dev`                   | `dev` opens the API and enables seeding   |
| `SERVER_PORT`            | `8089`                  | HTTP port of the API                      |
| `DB_URL`                 | `jdbc:mysql://localhost:3306/achatdb?...` | JDBC URL                |
| `DB_USERNAME`            | `achat_user`            | Database user                             |
| `DB_PASSWORD`            | `change-me`             | Database password                         |
| `JPA_DDL_AUTO`           | `update`                | Hibernate schema strategy                 |
| `APP_SEED_ENABLED`       | `false`                 | Insert the development data on startup    |

### Legacy monolith database

The legacy monolith expects one MySQL database configured by `DB_URL`,
`DB_USERNAME`, and `DB_PASSWORD`. The microservices Compose stack instead
creates separate databases and credentials for the product, supplier, and
purchase services. Its MySQL container does not initialize the legacy
monolith's database or account.
before starting it again.

If you prefer to start the application with explicit environment variables
instead of importing `.env`, use:

```bash
set -a
source .env
set +a
./mvnw spring-boot:run
```

## API documentation and testing

- Gateway health: <http://localhost:8080/actuator/health>
- Product Swagger UI: <http://localhost:8081/swagger-ui/index.html>
- Supplier Swagger UI: <http://localhost:8082/swagger-ui/index.html>
- Purchase Swagger UI: <http://localhost:8083/swagger-ui/index.html>
- Eureka dashboard: <http://localhost:8761>
- Prometheus: <http://localhost:9090>
- Grafana: <http://localhost:3000>
- Zipkin: <http://localhost:9411>

In `dev`, API authentication is disabled for local testing. Import `postman/achat-api.postman_collection.json` into Postman. Copy `postman/achat-local.postman_environment.example.json` to a local environment file and update its variables if necessary.

### Tester les traces distribuées avec Zipkin

Démarrez le stack Docker depuis `backend/` et vérifiez que les services sont
sains. Dans Postman, envoyez les requêtes suivantes une par une. Les routes
`GET` n'ont pas de body :

| Étape | Méthode et URL | Body | Résultat attendu |
| ----- | -------------- | ---- | ---------------- |
| Gateway | `GET http://localhost:8080/actuator/health` | Aucun | `200` ; trace `api-gateway` |
| Produits | `GET http://localhost:8081/produits` | Aucun | `200` ; trace `product-service` |
| Fournisseurs | `GET http://localhost:8082/fournisseurs` | Aucun | `200` ; trace `supplier-service` |
| Factures | `GET http://localhost:8083/facture/retrieve-all-factures` | Aucun | `200` ; trace `purchase-service` |

Pour vérifier l'appel entre **deux services** (`purchase-service` puis
`product-service`), envoyez ensuite cette requête. Prenez un `idProduit`
existant dans la réponse de `GET /produits` :

```http
POST http://localhost:8083/facture/add-facture
Content-Type: application/json
```

```json
{
  "dateCreationFacture": "2026-11-22",
  "archivee": false,
  "detailsFacture": [
    {
      "qteCommandee": 2,
      "pourcentageRemise": 0,
      "produit": {
        "idProduit": 4
      }
    }
  ]
}
```

Remplacez `4` si cet identifiant n'existe pas dans votre base. Cette requête
crée une facture ; ne la relancez pas inutilement. N'ajoutez pas
`fournisseurId` pour garder ce test limité à l'appel entre les deux services.
Une réponse `200` avec la facture créée est attendue.

Ouvrez <http://localhost:9411>, choisissez le service voulu et cliquez sur
**Find Traces**. Pour le test de facture, recherchez `purchase-service` :
ouvrez la trace et vérifiez qu'elle contient aussi un span pour
`product-service`. La recherche doit porter sur une période incluant l'heure
du test. La liste brute des services enregistrés est disponible sur
<http://localhost:9411/api/v2/services>.

### Endpoints

All paths are relative to `http://localhost:8080` (no context path). Errors for
unknown ids are returned as `ProblemDetail` JSON with status `404`.

| Resource           | Endpoints                                                                                     |
| ------------------ | --------------------------------------------------------------------------------------------- |
| Stocks             | `GET/POST /stocks`, `GET/PUT/DELETE /stocks/{id}`                                              |
| Products           | `GET/POST /produits`, `GET/PUT/DELETE /produits/{id}`, `PUT /produits/{id}/stock/{stockId}`    |
| Product categories | `GET/POST /categories-produits`, `GET/PUT/DELETE /categories-produits/{id}`                    |
| Suppliers          | `GET/POST /fournisseurs`, `GET/PUT/DELETE /fournisseurs/{id}`, `PUT /fournisseurs/{id}/secteurs-activite/{secteurId}` |
| Business sectors   | `GET/POST /secteurs-activite`, `GET/PUT/DELETE /secteurs-activite/{id}`                        |
| Operators          | `GET/POST /operateurs`, `GET/PUT/DELETE /operateurs/{id}`                                      |
| Payments           | `GET/POST /reglements`, `GET/PUT/DELETE /reglements/{id}`, `GET /reglements/facture/{factureId}`, `GET /reglements/revenue?startDate=yyyy-MM-dd&endDate=yyyy-MM-dd` |
| Invoices           | `GET /facture/retrieve-all-factures`, `GET /facture/retrieve-facture/{id}`, `POST /facture/add-facture`, `PUT /facture/cancel-facture/{id}`, `GET /facture/getFactureByFournisseur/{fournisseurId}`, `PUT /facture/assignOperateurToFacture/{operateurId}/{factureId}`, `GET /facture/pourcentageRecouvrement/{startDate}/{endDate}` |

Request bodies use the entity field names (for example a stock is
`{"libelleStock": "Main", "qte": 10, "qteMin": 2}`). Dates are sent as
`yyyy-MM-dd`.

### Known API limitations

- `POST`/`PUT /reglements` always answer `400`: `Reglement.facture` is required
  (`@NotNull`) but ignored in JSON (`@JsonIgnore`), so a payment cannot be
  created or edited through the API. The web UI therefore only lists, shows and
  deletes payments.
- Invoices have no update or delete endpoint; they can only be cancelled
  (archived). A supplier can be supplied as `fournisseurId`; invoice lines
  include the product identifier in the `produit` object.
- A product's category cannot be set through the API (`categorieProduit` is
  ignored in JSON); only its stock can be assigned.
- Creating a supplier requires `detailFournisseur.adresse` and
  `detailFournisseur.matricule`. On update, omitting `detailFournisseur` keeps
  the existing details.
- An operator's `password` is required on create **and** on update, and is
  never returned.
- `retrieve-facture/{id}` answers `200` with an empty body for an unknown id.

## Troubleshooting

- **`LazyInitializationException` / `500` on suppliers, operators or invoices:**
  `spring.jpa.open-in-view` is disabled, so collections that are serialized
  after the service returns must be fetched up front. The repositories use
  `@EntityGraph` for this (`FournisseurRepository`, `OperateurRepository`,
  `FactureRepository`). Keep this in mind when adding new read methods.
- **Port 8089 already in use:** another instance is running; stop it or change
  `SERVER_PORT` in `.env`.
- **Access denied for user:** the credentials in `.env` do not match your MySQL
  server.

## Production

Do not use the `dev` profile, development seeding, root database credentials, or open API security in production. Provide production configuration through a secret manager or deployment environment and use a dedicated database user.
