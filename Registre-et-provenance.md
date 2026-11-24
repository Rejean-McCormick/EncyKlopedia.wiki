# Registre privé, états et provenance

## Le registre de travail

Le noyau V32.2 utilise un **registre SQLite local** versionné `encyk.local-manager.v32/2`. Ce registre gère notamment les branches, concepts, candidats, décisions, missions, propositions, citations, résultats d'extraction, reçus et erreurs d'import.

**Ce registre n'est pas le canon Kristal.** Une proposition existe en tant qu'objet de travail interne, même si elle n'a pas été revue, acceptée ou publiée.

## Relations de base

```text
branches ──< branch_concepts >── concepts
    │                                 │
    └──────── candidates ─────────────┘
                  │
                decisions
                  │
              jobs / items
                  │
              propositions
                  ├── proposal_concepts
                  ├── proposal_citations
                  └── occurrences / provenance
```

Le candidat est identifié à l'échelle `branche × concept × page`. L'import de faits préserve en particulier les liens vers la **source**, les révisions et les IDs autorisés par la mission.

## États rencontrés dans la documentation V32.2

| Objet | États ou exemples | Interprétation |
|---|---|---|
| Décision de sélection | `SELECT`, `REJECT`, `HOLD` | Pertinence documentaire |
| Proposition | `DRAFT`, `UNASSIGNED`, `SUPERSEDED` | État privé de la proposition |
| Mission | `READY`, `SENT`, `DONE`, `PARTIAL`, `REVIEW_REQUIRED`, `DONE_EMPTY` | Suivi et reprise du travail |
| Couverture d'article | `processed`, `incomplete`, `blocked`, `no_relevant_claim` | Degré de traitement du document |

Ces noms reflètent la documentation du snapshot ; vérifier la liste exacte dans le code de la version en service avant de déclencher une transition.

## Intégrité et révisions

- Conserver les **réponses brutes**, leurs identifiants, les hash et les reçus.
- Distinguer un **renvoi idempotent** d'une soumission différente et conflictuelle.
- Préserver les erreurs pour reprise au lieu de supprimer les données qui ont déjà passé les contrôles.
- Ne pas modifier un ancien Wikitext/révision associé à une mission terminée.
- Ne pas attribuer de statut canonique sans l'autorité de l'Authoring Kit.

## Prudence dans les interventions

`encyk_v32/sql.py` contient les opérations d'ouverture et de migration du registre. Pour un simple audit, préférer une **connexion explicitement en lecture seule**. Les outils et commandes de production ne sont pas tous en lecture seule.

### Sources du snapshot

`encyk_v32/sql.py`, `encyk_v32/pipeline.py`, `MISE_A_JOUR_V32_2.md`, `docs/v32/docs/11_REFERENCE_V8_IA/08_MODELE_TECHNIQUE.md`.

[[Qualite-et-reprises]] · [[Federation-Kristal-et-diK]]
