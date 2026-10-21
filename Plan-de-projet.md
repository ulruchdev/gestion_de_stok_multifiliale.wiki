> Sources : `document/02-backlogs/BACKLOG_StockMaster_CM.md` (backlog produit, v1.2 du 8 septembre 2026, **Statut : Validé**), `document/referentiel/13-perimetre-planning.md`, `document/03-pilotage/progress-ledger.md`. Vérifié le 21/10/2026.

# 🧭 Plan de projet — StockMaster CM

## Objectif produit

Délivrer une **application de gestion de stock multi-filiale** pour PME camerounaises : catalogue, tiers, achats, ventes (B2B et caisse), stock & transferts, inventaire, reporting et notifications — *sources : `BACKLOG_StockMaster_CM.md` §EPIC 1→17, `document/referentiel/01-vision-perimetre.md`*.

## Backlog en un coup d'œil

| Metrique | Valeur | Source |
|---|---|---|
| US backend | **108** (incl. 20 US ajoutées le 8 sept. 2026 : `US-087` à `US-106`) | `BACKLOG_StockMaster_CM.md` v1.2, en-tête |
| Points | **354 SP** (P0 248 / P1 103 / P2 3) | Récapitulatif par Sprint (§ Récapitulatif, ~L2546) |
| EPICs backend | 17 | Plan du fichier + matrice de dépendances (~L2595) |
| Backlog frontend | 11 EPICs (US-F001 → US-F09x, statut v1.1 « Proposé ») | `GS-FRONTEND-BACKLOG-2026-01.md` |
| Backlog design | EPIC-D00 livré ; gate Figma **superseded** (décision « le code = le design ») | `GS-DESIGN-BACKLOG-2026-01.md` (en-tête) + `progress-ledger.md` |

## Sprints planifiés (backlog v1.2)

Les ajouts du 8 septembre ont sur-souscrit la colonne « Sprint » : le rééquilibrage relève de `GS-PLAN-2026-01` (`ACTIVE-REF` : `REF §13`), **pas** du backlog — *avertissement recopié de `BACKLOG_StockMaster_CM.md` §Récapitulatif par Sprint, section ⚠️*.

| Sprint | US | Objectif |
|---|---|---|
| 1 | US-001 à US-005 | Fondations techniques, CI/CD, Docker |
| 2 | US-006 à US-012, US-082-086 (sécu) | Authentification complète |
| 3-4 | US-013 à US-026, US-074/075, US-101 | Groupe, filiales, utilisateurs |
| 5 | US-027 à US-043, US-096-102-103-104-105-106 | Catalogue, tiers, imports |
| 6-10 | US-044 à US-106 | Achats, stock, ventes, caisse, inventaire, reporting |

→ Suivi de rattrapage exact de chaque sprint : voir `document/03-pilotage/GS-PLAN-2026-01_planning_projet_reorganise.md`.

## Statut d'avancement (évidence : `progress-ledger.md`, vérifié le 21/10/2026)

| Période | Statut |
|---|---|
| EPICs 1-2 (Fondations + Auth) | ✅ livrés (incl. US-083/085 durcissement P0 ; US-084 Argon2id et US-086 logs d'audit **non livrés**) |
| EPIC 3 (Groupe & filiales) | ✅ livré — sauf US-020 dashboard (prérequis : mises a jour EPICs 5-8-9-10) |
| EPIC 4 (Utilisateurs, 6 contrôleurs) | ✅ livré (US-021 → US-026 + US-101 intégré) |
| EPIC 5 Catalogue | 🟡 en cours — US-027→US-030 (catégories) livrées, branches `feature/GS-027-creer-categorie` PR #32 |
| EPICs 6 → 13 | ❌ Non Incontiennent (7 modules posés en « fondations » le 14/09/2026, services applicatifs à implémenter) |
| Frontend | EPIC-F00 ✅ et EPIC-F01 (sauf US-F016) ✅ ; US-F008/F009 non ; F02→F10 ❌ |
| Design | EPIC-D00 ✅ (23/23 SP) |

## Étape suivante (évidence)

**US-031 → US-035** puis **US-102/103/104** : continuer le catalogue (articles, rattachement groupe, unités, lots) — branche courte après `feature/GS-027-creer-categorie`. Voir le [[Backlog]] et le Kanban.

> ⚠️ Rappel de gouvernance : tout sprint démarré est fusionné via PR vers `main` ; avancement à consigner dans `document/03-pilotage/progress-ledger.md` — voir [[Workflow-de-travail]].
