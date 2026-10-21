> Source normative : `document/03-pilotage/A_JIRA_ET_GIT_FLOW.md` (v2.0) + `document/referentiel/14-workflow-ci.md`. Vérifié le 21/10/2026.

# 🔄 Workflow de travail — 11 étapes obligatoires

Chaque User Story suit **exactement** ce cycle (aucune étape sautée) — *source : `A_JIRA_ET_GIT_FLOW.md` (le canon projet)*.

```
1. ANALYSE        docs (referentiel + backlog + progress-ledger) + codebase
2. QUESTIONNEMENT si ambiguite/contradiction -> demander, ne jamais presumer
3. PLAN           plan d'implementation -> ATTENDRE VALIDATION avant de coder
4. BRANCHE        git checkout main && git pull && git checkout -b feature/GS-XXX-nom-court
5. TDD            ecrire les tests d'abord (RED)
6. IMPLEMENTER    code minimal pour passer (GREEN) + commits conventionnels
7. TESTER         mvn test -pl <module> -am  ( -am OBLIGATOIRE : resol. inter-modules )
8. DOCS           progress-ledger.md, strategie_test.md, postman, referentiel si migration
9. COMMIT         feat(GS-XXX): description concise
10. VALIDATION    commande de test manuel -> ATTENDRE pour pousser
11. PUSH          l'utilisateur cree lui-meme la PR vers main
```

## Branches

| Type | Format | Exemple |
|---|---|---|
| Feature | `feature/GS-XXX-nom-court` | `feature/GS-012-reset-password` |
| Fix | `fix/GS-XXX-description` | `fix/GS-012-regex-password` |
| Docs | `docs/GS-XXX-description` | `docs/GS-032-update-workflow` |
| Refactor | `refactor/GS-XXX-description` | `refactor/GS-001-rename-package` |

- **Pas de branche `develop`** — tout va vers `main` (`DEC-026`) via PR revue.
- **Une US = une branche = une PR** ; pas de branche sans US associée.
- Commit : Conventional Commits `type(scope): desc` — types `feat/fix/docs/refactor/test/chore/style` ; jamais « update », « wip », « save ».

## Definition of Done (`A_JIRA_ET_GIT_FLOW.md` §DoD)

- [ ] Analyse pré-implémentation validée · tests écrits (RED) → implémentation (GREEN)
- [ ] `mvn test -pl <module> -am` → `BUILD SUCCESS` (0 failure, 0 error)
- [ ] Documents impactés mis à jour (ledger, strategie_test, postman, `06-modele-donnees.md` si migration — règle `REF §14.3`)
- [ ] Commit conventionnel · push après validation · PR créée par l'utilisateur

## Agents (workflow Cadebuff Conventionnel)

`@task-architect` (plan → GO) → `@spring-module-guardian` / `@react-frontend-guardian` (vérifs) → `@doc-writer` (`HUMAN_CHANGELOG.md` + `progress-ledger.md`) → `@git-committer` (jamais de push auto).
⚠️ Les définitions d'agents vivent côté client Cadebuff — **le dossier `.agents/` n'existe pas dans ce dépôt** (`knowledge.md` §"Agents Cadebuff").

## Interdits (canoniques, copier-coller de la norme)

`❌ Push sans validation · push sur main · force-push · secrets versionnés · git stash entre branches · PR avec conflits · implémenter sans tests d'abord · ignorer les dépendances d'US · supposer qu'une lib existe sans vérifier`
