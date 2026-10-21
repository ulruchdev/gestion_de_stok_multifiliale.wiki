> Sources : `document/03-pilotage/strategie_test.md` (stratégie officielle), `document/03-pilotage/test_postman.md` (vérification manuelle des endpoints), `progress-ledger.md` (comptes de tests actualisés à chaque merge), `document/referentiel/annexe-correspondance-audits.md`. Vérifié le 21/10/2026.

# 🧪 Tests & qualité

## Stratégie

- **TDD obligatoire** : tests écrits AVANT l'implémentation (`A_JIRA_ET_GIT_FLOW.md` §TDD, étape 5). Un cas nominal + un cas d'erreur minimum par méthode testée ; `@DisplayName` avec émoji ✅/❌.
- Par US : deux groupes de tests — service (`<Service>Test`) et contrôleur (`<ControllerTest>`), avec vérification des `ErrorCode` (`hasFieldOrPropertyWithValue("errorCode", ...)`).
- Niveaux documentés dans `document/03-pilotage/strategie_test.md` ; comptes exacts disponiblespour chaque module dans `progress-ledger.md` (mis à jour à chaque US).

## État de Jest / vérifications constatées (évidence `progress-ledger.md`)

| Sujet | État |
|---|---|
| Comptes de tests | **421/421 verts** au merge de US-026 (milieu septembre 2026) — la dernière valeur fiable au 21/10/2026 : **rerun`mvn test`** pour actualiser |
| ArchUnit | 4 règles exécutées à chaque build (`ModuleDependencyArchTest` dans `stockmaster-bootstrap`) |
| Schéma | Profil `integration` : Flyway V1→V5 + `ddl-auto=validate` vérifié à chaque build (0 « missing column » après fix CI du 14/09/2026) |
| SonarCloud | Coverage on New Code ≥ 80 % sur scope `shared + auth + bootstrap` ; Lombok exclu via `@Generated` (`backend/lombok.config`) |
| Postman | collection `document/postman_collection.json` + guide `document/test_postman.md` |

## Qualité (records concrets)

- Constraintes de duplication / complexité : gate « dup. > 3 % > rebasé après refactor `PerimetreAdminGuard` (US-025) » cf. entry `progress-ledger.md` EPIC 4.
- Les 7 modules en fondations ont posé des **services métier purs testés** aux fondations du 14/09/2026 (ex: `CalculStockService` 10 tests, `CalculTvaService` 12 tests, `CalculCaService` 11 tests).

## Vérification manuelle d'un endpoint

```bash
# 1. Env démonter l'environnement
docker compose up -d
# 2. Démarrer l'API
mvn spring-boot:run -pl stockmaster-bootstrap
# 3. Exercer la collection Postman documentée dans document/test_postman.md
```
