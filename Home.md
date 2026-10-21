> Page générée à partir des documents officiels du dépôt. **Source de vérité : `document/referentiel/` (norme `GS-REF-2026-01`)**, citée à chaque affirmation. Dernière vérification : 21 octobre 2026.

# 🏠 StockMaster CM — Wiki

**StockMaster CM** est un SaaS multi-tenant de gestion de stock pour PME camerounaises (boutiques, pharmacies, distributeurs multi-sites) — *source : `document/referentiel/01-vision-perimetre.md`, `knowledge.md` §Vue d'ensemble*.

## 🚀 Liens rapides

| Ressource | Lien |
|---|---|
| 📋 Kanban projet (GitHub Projects) | https://github.com/users/ulruchdev/projects/7 |
| 📦 Dépôt | https://github.com/ulruchdev/gestion_de_stok_multifiliale |
| 🧭 Plan de projet | [[Plan-de-projet]] |
| 🏗️ Architecture backend | [[Architecture]] |
| 📚 Backlog & EPICs | [[Backlog]] |
| ⚖️ Décisions architecturales | [[Decisions-Architecturales]] |
| 🔄 Workflow de travail (11 étapes) | [[Workflow-de-travail]] |
| 🤖 CI/CD | [[CI-CD]] |
| 💻 Démarrage & environnement | [[Demarrage-et-environnement]] |
| 🎨 Design system | [[Design-System]] |
| 🧪 Tests & qualité | [[Tests-et-qualite]] |
| 📎 Sources de vérité | [[Referentiel-et-sources]] |

## ⚗️ Stack (résumé)

- **Backend** : Java 21, Spring Boot 3.3.5, Maven multi-module (11 modules métier + `stockmaster-bootstrap`), PostgreSQL 16 (Flyway uniquement), Redis 7, MinIO, JWT jjwt 0.12.x — *source : `knowledge.md` §Stack Backend, vérifié dans `backend/` (pom parent)*.
- **Frontend** : React 18 + TypeScript, Vite, React Router v6, TanStack Query, Zustand, Tailwind CSS — *source : `knowledge.md` §Stack Frontend, vérifié dans `frontend/package.json`*.

## 🐍 Cette organisation en une ligne

Le projet applique une règle documentaire stricte : **un seul référentiel normatif** (`GS-REF-2026-01`, décision `DEC-001`), un **backlog** par domaine, et un **journal de suivi** (`progress-ledger.md`) — les mentions de code dérivé ne sont jamais recopiées, elles sont *pointées* — *source : `document/referentiel/00-INDEX.md` (Règles 1 et 2)*.
