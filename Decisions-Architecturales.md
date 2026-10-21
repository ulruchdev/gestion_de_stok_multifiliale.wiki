> Source unique : `document/referentiel/12-journal-decisions.md` (norme `GS-REF-2026-01 §12`). Une décision change → **nouvelle entrée** qui remplace l'ancienne (jamais amendée). 40 décisions actives, **0 ouverte** (au 7 septembre 2026). Vérifié le 21/10/2026.

# ⚖️ Décisions architecturales (DEC-nnn)

## Journal

| Décision | Objet | Statut |
|---|---|---|
| DEC-001 | Document maître unique (`GS-REF-2026-01`) | ✅ |
| DEC-002 | Catalogue au niveau groupe, transfert à états | ✅ |
| DEC-003 | Montants entiers XAF, quantités décimales | ✅ |
| DEC-004 | Module notification complet en P0 | ✅ |
| DEC-005 | Forme physique du référentiel (14 parties + index) | ✅ |
| DEC-006 | Machines à états minimales, réception partielle | ✅ |
| DEC-007 | Bon de transfert multi-lignes | ✅ |
| DEC-008 | E-mail utilisateur unique par plateforme | ✅ |
| DEC-009 | Paiements multiples + clôture de caisse | ✅ |
| DEC-010 | Remboursement en caisse, sans avoir | ✅ |
| DEC-011 | Règlement client B2B (indicateur + échéance) | ✅ |
| DEC-012 | Schéma lot-ready en V1, FEFO au jalon suivant | ✅ |
| DEC-013 | Conditionnement en V1, code-barres au jalon suivant | ✅ |
| DEC-014 | In-app + e-mail derrière un adaptateur (port `CanalNotification`) | ✅ |
| DEC-015 | Trois plans : GRATUIT (90 j), PRO, PERSONNALISÉ | ✅ |
| DEC-016 | Compte inactif jusqu'à vérification de l'e-mail | ✅ |
| DEC-017 | « Stock insuffisant » → 409 (pas de vente négative) | ✅ |
| DEC-018 | Contrôle sur la session de caisse, pas sur le rôle | ✅ |
| DEC-019 | Appels synchrones autorisés, par interface exposée | ✅ |
| DEC-020 | Chiffre d'affaires HT, deux indicateurs, jamais rétroactif | ✅ |
| DEC-021 | `Africa/Douala` pour l'affichage, UTC en base | ✅ |
| DEC-022 | XAF figé, aucune colonne devise | ✅ |
| DEC-023 | Le stock ne peut jamais devenir négatif | ✅ |
| DEC-024 | Jeton de réinitialisation en Redis, TTL 1 h | ✅ |
| DEC-025 | Access token en mémoire, refresh en cookie httpOnly | ✅ |
| DEC-026 | `main` seule (pas de branche `develop`) | ✅ |
| DEC-027 | Clé d'idempotence dès maintenant (écritures de stock) | ✅ |
| DEC-028 | Catégorie non supprimable si un article y est rattaché | ✅ |
| DEC-029 | « Prix d'achat ≥ prix de vente » : avertissement, non bloquant | ✅ |
| DEC-030 | Phasage V1/V1.5, schéma complet dès V5 | ✅ |
| DEC-031 | Lot de stabilisation « machine et corpus » (checklist) | ✅ |
| DEC-032 | Politique sauvegarde / restauration / rétention / purge | ✅ |
| DEC-033 | Volumétrie cible + archivage de `mouvement_stock` | ✅ |
| DEC-034 | Éléments retirés : abandon définitif (dont fidélité) | ✅ |
| DEC-035 | ~~`ECART_STOCK_DETECTE` déclenché par le refus~~ | ❌ remplacée par DEC-037 |
| DEC-036 | Campagne d'inventaire en V1, sans gel du stock | ✅ |
| DEC-037 | `ECART_STOCK_DETECTE` supprimé | ✅ |
| DEC-038 | Import de mise en service en V1 (CSV) | ✅ |
| DEC-039 | `change-password` aligné sur US-085 (best-effort si Redis down) | ✅ |
| DEC-040 | Session mono-appareil assumée en V1 | ✅ |
| DEC-041 | Rate limit IP derrière un proxy de confiance | ✅ |

*Table recopiée des en-têtes du journal — le texte normatif et les motivations restent dans `document/referentiel/12-journal-decisions.md`.*

## Règle de gouvernance

- Toute nouvelle décision = **nouvelle entrée** dans le journal (titre, statut, date), jamais une modification d'entrée existante.
- En cas de conflit entre documents, **le référentiel a raison** (`00-INDEX.md`, §Statut d'autorité) sauf pour ce qui est dérivable du code (migrations Flyway, `ErrorCode.java`, OpenAPI), où le code fait foi.
