# Limites et feuille de route

Ce wiki décrit un **état documentaire daté du snapshot reçu le 24 novembre 2026**. Il ne doit pas être utilisé comme preuve que l'architecture cible est déjà installée, qualifiée et autorisée à publier.

## Capacités établies par le code présent

- Noyau V32.2 : gestion locale de branches, candidats, missions ZIP, propositions privées, tests et outils de reprise.
- Lecteur Node 0.2-alpha : démonstration synthétique/recherche privée, API locale de consultation, refus explicite du mode public.
- Références de données et d'outils historiques sous `ecosystem/`, `tools/` et `docs/`.

## Capacités documentées mais externes au snapshot

- Station **V8 autonome** avec ses modules de campagne et ses dix postes : décrite dans la référence V8, mais **distribution séparée**.
- Index et bases sur le poste Windows de production : chemins historiques documentés, pas leur disponibilité actuelle.
- Services partenaires Skope, Médiathèque, Kristalizer et Framework : **externes**, à consulter via contrats qualifiés.

## Travail restant à qualifier

| Thème | Risque à résoudre |
|---|---|
| Observabilité V8 | Confirmer le code, les limites réelles et le journal de campagne sur Windows |
| Enrichissement des grands articles | Découper proprement sans perdre révisions ni citations |
| Reprises fines | Réparer les cas `PARTIAL` sans dupliquer les propositions |
| Mémoire interbranches | Réutiliser une page sans perdre les liens propres à chaque concept |
| Sources Wikidata complètes | Rattacher les statements originaux, qualifiers et références plutôt que déduire depuis le compact |
| Revue sémantique | Contrôler sens, contradictions, biais, unités et provenance |
| Admission Kristal | Qualifier le Kit et les autorisations d'écriture ; aujourd'hui désactivées |
| Publication Node | Réaliser les gates C1–C4 et le dossier d'exploitation du service public |
| Langues | Valider lexicalisations diK, grammaires GF et couverture sans invention silencieuse |

## La complétude n'est pas un simple quota

Une branche peut avoir toutes ses pages candidates traitées et rester scientifiquement lacunaire. Les compteurs `SELECT`, `ENR`, `DRAFT`, citations structurées et importations réussies sont nécessaires pour piloter la production, **pas suffisants pour annoncer une encyclopédie achevée**.

### Sources du snapshot

`docs/v32/docs/11_REFERENCE_V8_IA/11_ROADMAP_ET_DECISIONS.md`, `docs/RELEASE_GATES.md`, `docs/v32/docs/01_ECOSYSTEME/03_FRONTIERES_ET_HISTORIQUE.md`.

[[Projet-et-perimetre]] · [[Qualite-et-reprises]]
