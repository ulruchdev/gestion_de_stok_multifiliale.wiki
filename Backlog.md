> Sources : `document/02-backlogs/BACKLOG_StockMaster_CM.md` (v1.2, validé), `document/02-backlogs/GS-FRONTEND-BACKLOG-2026-01.md` (v1.1, proposé), `document/03-pilotage/progress-ledger.md` (statuts), matrice de dépendances du backlog (~L2595). Vérifié le 21/10/2026.

# 📚 Backlog — StockMaster CM

## 🔗 Suivi en ligne

- **Kanban GitHub Projects** : https://github.com/users/ulruchdev/projects/7 — statuts : `Backlog` → `Ready` → `In Progress` → `In Review` → `Blocked` → `Done`.
- **Issues** : une issue par US et une issue-parente par EPIC, chacune citant sa source (`document/02-backlogs/… L<n>`).
- Les statuts de ce Kanban reflètent **l'état vérifié le 21/10/2026** (code + `progress-ledger.md`), pas une intention de plan.

## EPICs backend (17) — matrice de dépendances recopiée du backlog

```
EPIC 1 (Fondations) → EPIC 2 (Auth) → EPIC 3 (Groupe/Filiales) → EPIC 4 (Utilisateurs)
      → EPIC 5 (Catalogue) → EPIC 6 (Tiers) → EPIC 7 (Achats) & EPIC 9 (Commandes client) & EPIC 10 (Vente directe) → EPIC 8 (Stock) → EPIC 11 (Transferts), EPIC 12 (Notifications)
      → EPIC 13 (Reporting, dépend de EPIC 9 + 10)
EPIC 14 (Caisse), EPIC 15 (Inventaire), EPIC 16 (Import CSV), EPIC 17 (Idempotence)
```
*(copié de `BACKLOG_StockMaster_CM.md` §Matrice de dépendances)*

## État par EPIC (évidence du 21/10/2026)

| EPIC | US | Statut constaté |
|---|---|---|
| 1 — Fondations techniques | US-001→005 | ✅ Done |
| 2 — Auth & accès (+ durcissement US-083/086) | US-006→013, US-082→086 | ✅ Done (P0) — US-084 (Argon2id) et US-086 (logs d'audit) ❌ **P1** |
| 3 — Groupe & filiales | US-014→020 | ✅ sauf **US-020 (dashboard consolidé, bloqué** par la mise à jour d'EPICs 5-8-9-10), US-014b, US-081 ❌ |
| 4 — Utilisateurs | US-021→026, US-101 | ✅ Done |
| 5 — Catalogue | US-027→035, US-102→104 | 🟡 **In Progress** — US-027→030 ✅ (PR #32), US-031→035 + US-102/103/104 🟢 Ready |
| 6 — Tiers | US-036→043 | ❌ Backlog (Sprint 5) |
| 7 — Commandes fournisseur | US-044→050 | ❌ Backlog |
| 8 — Stock | US-051→055 | ❌ Backlog |
| 9 — Commandes client (B2B) | US-056→063, US-105 | ❌ Backlog |
| 10 — Vente directe (caisse) | US-064→064b→067 | ❌ Backlog |
| 11 — Transferts inter-filiales | US-068→070, US-106 | ❌ Backlog |
| 12 — Notifications & alertes | US-071→075 | ❌ Backlog (infra email livrée via US-021) |
| 13 — Statistiques & reporting | US-076→080 | ❌ Backlog |
| 14 — Caisse (sessions/paiements) | US-087→091 | ❌ Backlog |
| 15 — Campagnes d'inventaire | US-092→095 | ❌ Backlog |
| 16 — Import de mise en service (CSV) | US-096→099 | ❌ Backlog |
| 17 — Robustesse des écritures de stock | US-100 | ❌ Backlog |

## EPICs frontend (11)

| EPIC | Contenu | Statut constaté |
|---|---|---|
| F00 — Fondations (US-F001→F009) | Vite, design system technique, client API, routing, auth state, layout | ✅ US-F001→F007 — US-F008 (gestion réseau dégradée), US-F009 (i18n) ❌ |
| F01 — Onboarding public (US-F010→F016) | Accueil, inscription, connexion, mot de passe | ✅ US-F010→F015 — US-F016 ❌ (P1) |
| F02 → F10 | Dashboards, catalogue, tiers, achats, ventes, stock, admin, reporting, super-admin | ❌ Non commencés |

> ⚠️ Le backlog frontend est en statut **« Proposé »** (v1.1) : les US frontend ne sont actées que sur validation du porte-produit.

## Backlog design

EPIC-D00 (design system, 8 US) ✅ livré — mais le workflow Figma d'origine est **superseded** : « le code = le design » (`design/README.md`). Voir [[Design-System]].
