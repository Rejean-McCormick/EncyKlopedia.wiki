# Workflow de production

## Workflow actuel V10 RC4

| Phase | Entrée et travail | Sortie / point de contrôle |
|---|---|---|
| FOUNDATION | Human Mesh ; personnes, œuvres, contributions, institutions, lieux, événements | Stock sémantique et checkpoints, pas inventaire achevé |
| MESH | Dossier UNESCO candidat ; voisinage et définition intellectuelle, Arketype vérifié ou réserve | Définition révisée et plan d’acquisition ; la branche ne détermine pas la structure interne |
| MASSIVE | Acquisition privée bornée, réemploi des observations, missions SEL–ENR | Candidats natifs et reçus immuables ; qualification et admission indépendantes |

Le pilote séquentiel s'arrête sur les retours IA attendus. Un dossier différé ne compte pas comme terminé. Les campagnes complémentaires ciblent les sources non résolues ; les missions de contre-revue et la réparation documentaire ne sont pas des publications. Station et SmartAudit exposent les opérations et signaux, non une certification. En terrain, employer une collection d'essai neuve et les véritables dépôts et fichiers partenaires avant toute production massive. Voir [Architecture V10](Architecture-V10), [RC4 Qualite et exploitation](RC4-Qualite-et-exploitation) et [Demarrage et qualification V10](Demarrage-et-qualification-V10).


### Repères dans le snapshot (lecture statique)

- `encyk_v10/foundation.py` — `frontier`, `query_plan`, `fill`
- `encyk_v10/mesh.py` — `cid`, `init`, `reference`, `definition`
- `encyk_v10/branch_pilot.py` — `ident`, `folder`, `bounded`, `create`
- `encyk_v10/global_pilot.py` — `location`, `create`, `spec_for`, `status`
- `encyk_v10/campaign.py` — `location`, `create`, `status`, `prepare_window`
- `encyk_v10/dossier_evidence.py` — `build`
- `encyk_v10/terrain.py` — `overlaps`, `collection_conflicts`, `guard`, `report`
- `tests/test_v10.py` — `item`, `V10`

Documentation propriétaire: `encyk_v10/README.md`, `docs/v10/QUALIFICATION_TERRAIN_V10.md`. Les fichiers de test sont des références présentes, non des tests réexécutés.

## Archive du workflow V9/V8

La description ci-dessous est conservée pour sa valeur historique ; elle ne définit pas le runtime RC4.

> **Référence historique V9/V8 ou antérieure.** Cette page conserve le contenu de l’export d’origine; ne pas l’utiliser comme recette ou preuve de qualification V10. Pour le snapshot actuel, voir [[Architecture-V10]], [[Station-V10-et-postes-IA]], [[RC4-Qualite-et-exploitation]] et [[Demarrage-et-qualification-V10]].

```mermaid
graph TD
  H[Human Mesh et perspectives UNESCO] --> D[Découverte bornée]
  D --> S[SEL : pertinence]
  S -->|SELECT| E[ENR : empreinte documentaire]
  S -->|HOLD| R[Réexamen]
  S -->|REJECT| J[Décision conservée]
  E --> T[Dépôt et import transactionnel]
  T --> P[Patrimoine commun : assertions et preuves]
  P --> H
  P --> A[Signaux de qualité et revue]
  A --> C[Complément justifié si utile]
```

## Découvrir et préparer

Les index fournissent des pistes ; les curseurs permettent une exploration progressive. La sélection apprécie les candidats au regard des concepts. L'enrichissement se fonde sur les sources effectivement matérialisées et épinglées à une révision.

La qualification locale DEV.3 a rapporté des SEL de 300 candidats et des ENR jusqu'à 60 articles, avec une enveloppe documentaire souple autour de 70 000 mots et un traitement isolé pour un article volumineux. Ce sont des capacités de préparation, pas des quotas d'assertions ni des promesses de durée de conversation. Les paramètres du pack exact prévalent.

## Acquérir sans freiner inutilement

L'IA assimile le corpus, extrait une empreinte riche et conserve les nuances, les relations et les citations. Le système contrôle les identités, références et preuves à l'import. Un fait invalide ne doit pas annuler les autres faits valides du retour. Les erreurs et la couverture demeurent traçables.

## Réemployer et compléter

Les sources sont immuables à révision donnée. Les assertions exactes déjà présentes ne sont pas recréées en cas de collision ; des preuves ou occurrences nouvelles peuvent s'y rattacher. Une nouvelle facette justifiée ne fabrique ni assertion ni preuve. Une contradiction n'est pas effacée silencieusement. Les compléments se fondent sur une lacune réelle, pas sur un seuil arbitraire de productivité.

[[Bibliotheque-et-guidage-IA]] · [[Registre-et-provenance]] · [[Qualite-et-reprises]]

### Évolution du socle FOUNDATION (INDUSTRIEL-13 à 15)

Les nouveaux ENR peuvent utiliser le profil global achevé par requêtes indexées, sans étendre les identités ou assertions autorisées. La projection compacte et son index privé sont des opérations dérivées distinctes, non un passage automatique vers MESH ou MASSIVE. Les contrôles locaux ne remplacent ni le build Authoring Kit, ni la consolidation Manager, ni l'admission. Voir [[Human-Mesh]] et [[RC4-Qualite-et-exploitation]].
