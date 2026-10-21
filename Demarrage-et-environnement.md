> Sources : `knowledge.md` §"Commandes utiles" et §"Variables d'environnement", `docker-compose.yml`, `document/referentiel/10-exploitation.md`, `document/guideconfiguration.md`. Vérifié le 21/10/2026.

# 💻 Démarrage & environnement

## Services de dev

```bash
docker compose up -d        # PostgreSQL 16 + Redis 7 + MinIO + MailHog
```

## Application (le `main()` est dans `stockmaster-bootstrap`)

```bash
mvn spring-boot:run -pl stockmaster-bootstrap   # profil dev
curl http://localhost:8080/actuator/health      # vérifier {"status":"UP"}
mvn spring-boot:run -pl stockmaster-shared      # ❌ ne pas faire : library, pas de main
```

## Build & tests

```bash
mvn compile -q
mvn test -pl stockmaster-auth -am     # -am OBLIGATOIRE sinon "Could not find artifact"
mvn test -pl stockmaster-auth -am -Dtest=AuthServiceImplTest
mvn package -DskipTests
```

⚠️ `mvnw` n'a pas le bit d'exécution dans ce dépôt → `chmod +x mvnw` ou `sh mvnw`.

## Variables d'environnement (`.env`, jamais commité)

Copier `.env.example` → `.env` et renseigner :

```env
JWT_SECRET=<base64, >=256 bits>
DB_HOST=localhost  DB_PORT=5432  DB_NAME=stockmaster_dev
DB_USERNAME=stockmaster  DB_PASSWORD=stockmaster
REDIS_HOST=localhost  REDIS_PORT=6379
MINIO_ACCESS_KEY=stockmaster  MINIO_SECRET_KEY=stockmaster
MAIL_HOST=localhost  MAIL_PORT=1025
CORS_ALLOWED_ORIGINS=http://localhost:5173,http://localhost:3000
```

Les seuils de **rate limiting** proviennent de `${RATE_LIMIT_*}` (variables env, plus aucune valeur en dur — commit `395400f`) — *source : `progress-ledger.md` §"Corrections de sécurité (juillet 2026)"*.

## Pièges connus (`knowledge.md` §"Pièges de build" + `progress-ledger.md` §"Note machine locale")

- Sans PostgreSQL : 3 tests d'`stockmaster-bootstrap` échouent — environnemental, `docker compose up -d postgres redis` les rend verts.
- Redis doit tourner pour les tests auth. Sans Redis : échec du health 503 (`US-085` fail-closed *ciblé* sur `/auth/refresh` uniquement, fail-open best-effort ailleurs).
- Un PostgreSQL **natif** Windows peut écouter 5432 et bloquer le conteneur → utiliser `DB_PORT=5433` avec un conteneur jetable.

## URLs utiles (dev)

| Service | Adresse |
|---|---|
| API | http://localhost:8080 |
| MailHog | http://localhost:8025 |
| MinIO | http://localhost:9000 (console : 9001 selon compose) |
