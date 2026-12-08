# Architecture V10 — trois phases, un patrimoine

**Candidat 10.0.0-rc.4.** La spécification `SYSTEME_CIBLE.md` décrit la cible; la présence des modules ci-dessous ne prouve pas une qualification de bout en bout.

## Répartition des responsabilités

| Composant | Rôle |
|---|---|
| EncyKlopedia | Stratégie documentaire, dossiers candidats, définition, campagnes, suivi et préparation des transferts. |
| Skope | Acquisition des sources. |
| Kristalizer | Extraction et transformation. |
| Arketype | Structures et modèles; une branche UNESCO n’impose pas un modèle unique. |
| Framework | Contrats natifs et validation structurelle. |
| Authoring Kit | Construction de Kristals. |
| Kristal Manager | Consolidation et administration du patrimoine. |

## Composants repérables dans le dépôt

| Domaine | Modules |
|---|---|
| FOUNDATION et MESH | `foundation.py`, `foundation_feed.py`, `mesh.py`, `human_global.py` |
| Définition et acquisition | `definition_readiness.py`, `branch_discovery.py`, `discovery.py`, `link_discovery.py` |
| Production documentaire | `campaign.py`, `document_selection.py`, `documentary.py`, `production.py`, `posts.py` |
| Qualité et exploitation | `document_quality.py`, `noise_lifecycle.py`, `refill.py`, `audit_operations.py` |
| Consolidation | `consolidation_package.py`, `consolidation_handoff.py`, `transfer.py` |

Ces modules sont dans `encyk_v10/`. Les composants V9 restent dans `encyk_v9/`; certaines fonctions, notamment le SDK, sont réutilisées avec des frontières explicites. Le nouveau centre de postes stocke des affectations et métadonnées opérateur; les missions, verrous, manifestes et reçus natifs V10 demeurent autorités.

## Frontières

Un dossier UNESCO est un candidat, pas un graphe vide déjà admis. Les références de bibliothèque ne sont pas des preuves documentaires. Ni un retour IA, ni une suggestion NOISE, ni une vue dérivée ne valent validation scientifique, admission ou publication. Les données privées et les installations partenaires ne sont pas incluses dans ce snapshot.

Voir [[Station-V10-et-postes-IA]], [[RC4-Qualite-et-exploitation]] et [[Demarrage-et-qualification-V10]].

## Sources du snapshot

- `docs/v10/SYSTEME_CIBLE.md`
- `encyk_v10/posts.py`
- `encyk_v10/mesh.py`
- `encyk_v10/consolidation_handoff.py`
- `docs/v10/CONTEXTE_POSTE_IA_V1.md`
