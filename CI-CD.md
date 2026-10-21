> Sources : `.github/workflows/` (fichiers versionnés), `knowledge.md` §"Gotchas" et §"Qualité", `document/referentiel/14-workflow-ci.md`. Vérifié le 21/10/2026.

# 🤖 CI/CD

## Workflows

| Fichier | Rôle |
|---|---|
| `.github/workflows/ci-backend.yml` | Build + tests + qualité (SonarCloud) — *voir fichier pour les jobs exacts* |
| Autres workflows | *lister depuis `.github/workflows/` au besoin* |

## Ce que la CI fournit (évidence)

- **PostgreSQL 16 + Redis en services Docker** : les tests d'intégration et les tests auth (`StringRedisTemplate`) tournent en conditions réelles en CI — non concernée par le `workflow local Windows)(*).
- **Scan SonarCloud scope** : job scoped à `-pl stockmaster-shared,stockmaster-auth,stockmaster-bootstrap` dans `ci-backend.yml`.
- ⚠️ **Règle d'or** : tout nouveau module qui reçoit du code doit être **ajouté au `-pl`** du job Sonar, sinon il passera la CI sans jamais être scanné — *source : `knowledge.md` §Gotchas, checklist `DEC-031` C-14*.
- ⚠️ Le gate `jacoco:check ≥ 80 %` annoncé dans la doc **n'est pas encore branché** (`DEC-031` C-14) — *source : `knowledge.md` §Gotchas*.

## Coulisses locales vérifiées (14/09/2026, `progress-ledger.md`)

- La CI a attrapé un **drift schéma/entités** invisible localement (`ddl-auto=none` en profil `test`) : le champ `utilisateur_id` de `CommandeFournisseur` n'existait ni en V1 ni en V5 → corrigé.
- **Nouveau profil `integration`** (Flyway + `ddl-auto=validate`) utilisé par `StockMasterApplicationTest` : l'exactitude schéma↔entités est vérifiée à chaque build.
- Flyway V1→V5 exécutée sur PostgreSQL 16 vierge, **0 « missing column »**.

## Avant tout push

```bash
mvn compile -pl <module>                 # compile le module
mvn test -pl <module> -am                # tests avec dependances resolues
mvn test 2>&1 | grep -E "Tests run:|BUILD"   # verification rapide globale
```
