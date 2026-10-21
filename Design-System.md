> Sources : `design/README.md` (« le code = le design »), `document/01-architecture/DESIGN_TOKENS_REFERENCE.md`, `document/02-backlogs/DESIGN_CORRECTIONS.md`, `frontend/src/index.css` (variables `:root` + `.dark`), `frontend/tailwind.config.ts`. Vérifié le 21/10/2026.

# 🎨 Design System — StockMaster CM

Design system propriétaire **codé directement** (pas de Figma), inspiré de références du secteur (`design/sources/…/awesome-design-md/`) et adapté au contexte des PME camerounaises : usage mobile dominant, coupures réseau fréquentes, devise XAF.

## Tokens principaux (vérifiés)

| Token | Valeur |
|---|---|
| Primary | `#533afd` (HSL `249 98% 61%`) |
| Texte principal / secondaire | `#0d253d` / `#64748b` |
| Fonds / Bordures | `#f6f9fc` / `#e3e8ee` |
| Sidebar | `#1c1e54` |
| Stock : Warning / Danger / Success | `#faad14` / `#ff4d4f` / `#52c41a` |

## Composants & état (évidence `progress-ledger.md`)

- **15 composants partagés** dans `frontend/src/shared/ui/` (`US-D003`/`US-F003`).
- **Badges d'état** : 10 variants + dot/removable (`US-D004`).
- **Templates d'état** : EmptyState (5), Skeleton (5), `OfflineBanner` (`US-D007` — coupures réseau du contexte camerounais).
- Suivi des 25 corrections : `document/02-backlogs/DESIGN_CORRECTIONS.md`.

## Backlog design

- EPIC-D00 (8 US) ✅ **livré**. Le workflow Figma d'origine du backlog design est **superseded** : aucun gate maquette, le frontend démarre contre un mock (MSW) dès l'écran fini — cf. `GS-DESIGN-BACKLOG-2026-01.md` (en-tête) et règle `knowledge.md` §Frontend.

## Règles frontend connexes (normatif)

- **RBAC frontend = miroir du RBAC backend**, jamais source de vérité (`REF §3`) ; toute garde de route a son `@PreAuthorize` côté backend.
- **Aperçu client (TTC, stock) OK pour l'UX** — la valeur de vérité vient toujours du serveur (`REF §4.2/§8.4`).
- **Gestion réseau dégradée obligatoire** : jamais un spinner infini sans état de reconnexion.
