# EncyKlopedia — Wiki du dépôt

**EncyKlopedia** est un écosystème documentaire et logiciel consacré à l'acquisition, à la structuration et à la restitution de connaissances encyclopédiques. Son périmètre thématique vise **88 branches UNESCO**. Il relie des sources externes (UNESCO, Wikidata, Wikipédia) à un **registre privé de propositions**, et étudie leur intégration future à des états de connaissance qualifiés au moyen de Kristal.

> **État de cette documentation — snapshot fourni le 24 novembre 2026.** Ce dépôt contient notamment le **noyau Python V32.2**, des outils historiques de collecte et production, et un **lecteur Node.js 0.2.0-alpha.1**. La **station autonome V8** utilisée dans le workflow à dix postes est distribuée **séparément** : sa documentation est présente ici, mais **pas son code exécutable complet**. Ce wiki ne prétend pas avoir vérifié les chemins, les index ni la base en cours d'exécution sur Windows.

## Parcours rapide

| Je cherche à… | Lire |
|---|---|
| Comprendre le produit, ses limites et ses générations | [[Projet-et-perimetre]] |
| Identifier les modules et leurs responsabilités | [[Architecture-et-composants]] |
| Installer ou diagnostiquer le noyau Python du dépôt | [[Demarrage-V32]] |
| Comprendre la station de production V8 | [[Station-V8-et-campagnes]] |
| Comprendre les 88 branches et les sources | [[Branches-UNESCO]] · [[Sources-et-index]] |
| Suivre les missions ChatGPT | [[Workflow-de-production]] · [[Contrats-SEL-ENR]] |
| Vérifier les données, les statuts et les citations | [[Registre-et-provenance]] · [[Qualite-et-reprises]] |
| Comprendre le lecteur web et les limites de publication | [[Lecteur-Node-et-publication]] |
| Voir les tests et les consignes de maintenance | [[Tests-et-CI]] · [[Exploitation-et-securite]] |
| Contribuer sans confondre données privées et canon | [[Contribuer-et-tracer]] |

## Principe fondamental

La chaîne **candidat → sélection → proposition sourcée → révision éventuelle → admission autorisée** comporte des étapes de nature différente :

- une **correspondance UNESCO–Wikidata** reste une piste d'appariement ;
- une **page Wikipédia** est une source potentielle, pas un fait admis ;
- une **citation littéralement présente** n'est pas automatiquement une preuve scientifique suffisante ;
- une proposition **`DRAFT`** reste **privée** ;
- **aucune admission canonique** n'est autorisée par le seul retour d'un pack `SEL` ou `ENR`.

Le wiki documente les **capacités présentes**, l'**historique** et les **perspectives** sans les confondre.

## Sources internes prioritaires

Dans le dépôt : `README.md`, `AGENTS.md`, `MISE_A_JOUR_V32_2.md`, `encyk_v32/`, `docs/v32/docs/11_REFERENCE_V8_IA/00_INDEX.md`, `docs/ARCHITECTURE.md` et `docs/RELEASE_GATES.md`.

[[Glossaire]] · [[Limites-et-feuille-de-route]] · [[References-du-depot]]
