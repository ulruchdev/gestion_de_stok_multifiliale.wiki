> Cette page fait foi sur **où trouver la réponse**. Conforme à `document/referentiel/00-INDEX.md` (norme `GS-REF-2026-01`, décision `DEC-001`) : en cas de conflit, **le référentiel a raison** — sauf pour ce qui est *dérivable du code*, où le code fait foi. Vérifié le 21/10/2026.

# 📎 Source de vérité & traçabilité

## Les documents officiels (éviter les doublons d'information)

| Sujet | Autorité | Notes |
|---|---|---|
| Règle du produit, règles de gestion, décisions | `document/referentiel/` — `GS-REF-2026-01` (14 parties) | Norme maître : vision (01), glossaire (02), RBAC (03), règles métier (04), machines-états (05), modèle de données (06, dérivé des migrations), API-erreurs (07, dérivé d'OpenAPI), parcours (08), architecture/ADR (09), exploitation (10), design system (11), journal des décisions (12), périmètre/planning (13), workflow/CI (14) |
| Identifiants des US backend (`US-XXX`) | `document/02-backlogs/BACKLOG_StockMaster_CM.md` (v1.2, **Validé**) | 108 US / 354 SP / 17 EPICs |
| Identifiants des US frontend (`US-FXXX`) | `document/02-backlogs/GS-FRONTEND-BACKLOG-2026-01.md` (v1.1, **Proposé**) | 11 EPICs |
| Design | `document/02-backlogs/GS-DESIGN-BACKLOG-2026-01.md` | gate Figma superseded (`design/README.md`) |
| **Statut réel des US** | `document/03-pilotage/progress-ledger.md` | mise à jour obligatoire à chaque merge — le backlog décrit une intention, pas un état (`knowledge.md` §"Protocole de démarrage") |
| Workflow US par US | `document/03-pilotage/A_JIRA_ET_GIT_FLOW.md` | 11 étapes + DoD + conventions de commit |
| Changelog métier | `HUMAN_CHANGELOG.md` | audience non technique |

## Ce qui est dérivable du code (ne jamais recopier, pointer)

| Élément | Autorité réelle |
|---|---|
| Schéma de données | migrations Flyway (`backend/stockmaster-shared/src/main/resources/db/migration/`) |
| Contrats d'API | OpenAPI généré + `document/postman_collection.json` |
| Codes d'erreur | `ErrorCode.java` (module `stockmaster-shared`) |
| Comptes de tests | recalculés — `mvn test` |

## Documents gelés (traces historiques, non maintenues)

- `document/03-pilotage/GS-AUDIT-2026-01_rapport_incoherences.md` (17 août 2026)
- `document/03-pilotage/INCOHERENCES_DOCUMENTAIRES_StockMaster_CM.docx` (17 août 2026)
- `document/03-pilotage/audit-analyse-stockmaster-2026-09.md` (7 septembre 2026)
- ⚠️ `document/implementation.md` **n'existe plus** (supprimé le 7 sept. 2026, item C-12 `DEC-031`) — remplacé par `progress-ledger.md`.

## Convention de citation

Citer l'emplacement précis, pas copier la règle : `REF §4.3.2`, `DEC-006`, `BACKLOG L905`, `ledger EPIC 2`, chemin de fichier + numéro de ligne. Une information présente à deux endroits finira par diverger.
