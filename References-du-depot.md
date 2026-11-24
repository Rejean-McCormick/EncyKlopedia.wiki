# Références et hiérarchie des sources

Cette édition a été construite **à partir de l'archive utilisateur `znapshot_EncyKlopedia_11241552.zip`**, reçue le **24 novembre 2026**. Elle décrit le contenu de ce snapshot, sans prétendre accéder au registre Windows vivant ni au dépôt distant GitHub.

## Priorités documentaires

| Portée | Source dans le dépôt |
|---|---|
| Présentation et frontières | `README.md`, `AGENTS.md` |
| Comportement du noyau V32.2 | `encyk_v32/*.py`, `MISE_A_JOUR_V32_2.md` |
| Contrats V32 et référence IA/V8 | `docs/v32/docs/11_REFERENCE_V8_IA/00_INDEX.md` et chapitres associés |
| Inventaires des générations et sources | `docs/v32/docs/10_SYSTEME_MASSIF_20261117/`, `docs/v32/docs/01_ECOSYSTEME/` |
| Architectures et identité canonique | `docs/v32/docs/09_FEDERATION_KRISTAL/`, `docs/ARCHITECTURE.md` |
| Lecteur Node alpha | `package.json`, `src/`, `public/`, `tests/` |
| Publication et restrictions | `docs/RELEASE_GATES.md`, `docs/PRIVATE_V11_PACK_PREFLIGHT.md` |
| CI | `.github/workflows/ci.yml`, `.github/workflows/v32-python.yml` |
| GitHub et précautions de publication | `docs/GITHUB_SETUP.md` |
| Interop diK V5.9 | `docs/v32/docs/13_DIK_INTEROP/` |

## Conventions de lecture

**[CODE DU SNAPSHOT]** : présent et inspectable dans cette archive.

**[DOCUMENTÉ]** : affirmé par une documentation du dépôt mais pas nécessairement requalifié sur l'installation locale.

**[HISTORIQUE]** : décrit un ancien module ou une ancienne génération.

**[OBJECTIF]** : architecture, protocole ou qualification envisagés.

**[INCONNU]** : état de l'installation réelle, version distante, performance sur corpus vivant ou admission jamais démontrée.

Le code installé et les instructions d'une mission concrète priment sur un exemple historique. Une documentation n'est pas une preuve d'exécution.

## Documentation GitHub

- [Créer ou modifier des pages de Wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)
- [Personnaliser la barre latérale et le pied de page](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki)

[[Contribuer-et-tracer]] · [[Home]]
