> Sources : `document/referentiel/09-architecture-adr.md` (autorité en cas de conflit), `knowledge.md` (instantané du 9 oct. 2026), `document/01-architecture/CDCT_StockMaster_CM_Complet_Sections22-30.md` (gelé), `backend/` (pom parent). Vérifié le 21/10/2026.

# 🏗️ Architecture — StockMaster CM

## Monorepo

```
backend/    Spring Boot 3.3.5, Java 21, Maven multi-module (12 modules)
frontend/   React 18 + TypeScript (Vite)
document/   Spécifications, backlogs, pilotage
design/     Design système (code-first — voir [[Design-System]])
.github/    Workflows CI
```

## Modules backend (état constaté, `knowledge.md` — table du 9 oct. 2026)

| Module | Contenu | État le 21/10/2026 |
|---|---|---|
| `stockmaster-shared` | `AbstractEntity`, `ApiResponse<T>`, RFC 7807, agrégats tenant, migrations Flyway V1→V6, `MinioService`, `RedisHealthTracker` | ✅ |
| `stockmaster-auth` | JWT (jjwt 0.12.6, HS256), inscription/login/refresh/logout, rate limiting configurable | ✅ |
| `stockmaster-bootstrap` | Point d'entrée `@SpringBootApplication`, tests d'intégration + ArchUnit (4 règles) | ✅ |
| `stockmaster-groupe` | Groupe & filiales (US-014 → US-019) | ✅ |
| `stockmaster-utilisateur` | 6 contrôleurs (US-021 → US-026) | ✅ |
| `stockmaster-catalogue` | `Categorie`, `Article` — EPIC 5 en cours (catégories livrées) | 🟡 |
| `stockmaster-tiers` | `Client`, `Fournisseur` — EPIC 6 | 🟡 fondations |
| `stockmaster-achat` | `CommandeFournisseur`, machine d'états `DEC-006` — EPIC 7 | 🟡 fondations |
| `stockmaster-stock` | `MouvementStock`, `TransfertStock`, `SessionInventaire`, `CleIdempotence`, `CalculStockService` — EPICs 8/11/15/17 | 🟡 fondations |
| `stockmaster-vente` | `Vente`, `CommandeClient`, `SessionCaisse`, `Paiement` — EPICs 9/10/14 | 🟡 fondations |
| `stockmaster-notification` | `NotificationAlerte`, port `CanalNotification`, `EmailNotificationService` — EPIC 12 | 🟡 partiel |
| `stockmaster-reporting` | `CalculCaService` (`DEC-020`) — EPICs 13/16 | 🟡 fondations |

## Règles d'architecture imposées (normatif, `REF`)

- **Couches strictes** : `controller` → `service` (interface + impl) → `repository` → `domain`. **DTO obligatoire** entre controller et service ; jamais d'entités JPA exposées — *REF `document/referentiel/09-architecture-adr.md`, §Architecture ; rappelé dans `knowledge.md`*.
- **Isolation multi-tenant = règle n°1** : toute requête filtre sur l'entreprise (`groupe_id`/`entreprise_id` portés par le JWT via `StockMasterPrincipal`, jamais par le body). Aucune exception, même en lecture — *REF §3 (multi-tenant), `03-multitenant-rbac.md`*.
- **Interdiction de référencer le repository d'un autre module** : communication via conrats/ports (`notification.port`, Décision `DEC-014`) et événements applicatifs. Automatisé par **ArchUnit : 4 règles** dans `stockmaster-bootstrap` (`ModuleDependencyArchTest`) — *source : `knowledge.md` §"Backend — Règles d'architecture automatisées" + test exécuté à chaque build*.
- **Stock réel calculé à la volée** (`Σ ENTREE − Σ SORTIE`), jamais dénormalisé — *REF §4.1 ; `CalculStockService` pré-posé dans `stockmaster-stock`*.
- **Prix TTC calculé côté service**, jamais saisi — *REF §4.2, `DEC-003`*.
- **Erreurs** : `BusinessException(ErrorCode)` → `GlobalExceptionHandler` → RFC 7807 ; jamais de stack trace exposée.
- **Flyway uniquement** (`ddl-auto=none` en test/prod, `validate` en dev/integration) — migrations `backend/stockmaster-shared/src/main/resources/db/migration/` V1→V6.

## Machines à états & règles métier

Règles de gestion par domaine : `document/referentiel/04-regles-gestion.md`. Machines à états `DEC-006/007/011` : `document/referentiel/05-machines-etats.md`.

## Voir aussi

- Modèle de données complet (dérivé & annoté) : `document/referentiel/06-modele-donnees.md`
- Décisions : [[Decisions-Architecturales]]
- CI/Qualité : [[CI-CD]] et [[Tests-et-qualite]]
