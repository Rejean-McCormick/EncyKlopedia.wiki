# Architecture et composants

## Carte logique

```text
Thésaurus UNESCO et mappings P3916 candidats
             │
       branch_concepts
             │
Wikidata/Skope ─┐
                ├─> Découverte indexée ─> Sélection SEL
Wikipédia/index┘                             │
          │                                 SELECT
   Wikitext source                             │
          └────────────> Enrichissement ENR ───┘
                               │
                Propositions + citations privées
                               │
                        Revue / reprise
                               │
               [Admission Kit QUALIFIÉE : future]
                               │
                   États Kristal approuvés
                               │
             [Publication autorisée : future]
                               │
                  Lecteur EncyKlopedia
```

**Les étapes entre crochets indiquent une frontière ou une capacité à qualifier**, non une écriture canonique déjà ouverte.

## Modules principaux du dépôt

| Répertoire / fichier | Responsabilité vérifiable |
|---|---|
| `encyk_v32/config.py` | Paramètres locaux et chemins d'index |
| `encyk_v32/sql.py` | Registre SQLite V32.2, accès aux données et sources en lecture seule |
| `encyk_v32/sources.py` | Import UNESCO, découverte Wikidata/Wikipédia, pistes complémentaires |
| `encyk_v32/pipeline.py` | Préparation des ZIP, import, validation et reprise des missions |
| `encyk_v32/federation.py` | Inventaire et vues fédérées de lecture, pas admission du canon |
| `encyk_v32/cli.py`, `ui.py`, `doctor.py` | CLI, interface graphique, diagnostic |
| `src/server.mjs`, `src/catalog.mjs`, `src/research.mjs` | Lecteur Node local et contrôle des vues de recherche privées |
| `tools/`, `ecosystem/`, `archive/` | Outils spécialisés, références et héritage à évaluer séparément |
| `tests_v32/`, `tests/`, `.github/workflows/` | Tests et configuration CI |
| `docs/`, `docs/v32/` | Contrats, architecture, analyses de versions et provenance |

## Répartition d'autorité

- **EncyK** possède son registre d'acquisition privé : décisions, candidats, missions, propositions, erreurs et reçus.
- **UNESCO** fournit les concepts du thésaurus, non les vérités encyclopédiques d'une page.
- **Skope / Wikidata** apportent des relations et des candidats; leurs index ne sont pas des preuves de texte Wikipédia.
- **Médiathèque / index Wikipédia** identifient les documents et leurs révisions; le contenu original est requis pour la citation.
- **Kristal Framework / Authoring Kit** demeure l'autorité éventuelle d'admission sémantique.
- **diK / GF** relèvent d'une chaîne linguistique distincte à qualifier.

Voir aussi [[Federation-Kristal-et-diK]], [[Sources-et-index]] et [[Lecteur-Node-et-publication]].

### Sources du snapshot

`docs/v32/docs/01_ECOSYSTEME/01_DEPOTS_ROLES.md`, `docs/v32/docs/11_REFERENCE_V8_IA/04_PROGRAMMES_ET_CAPACITES.md`, `docs/ARCHITECTURE.md`, `encyk_v32/`.
