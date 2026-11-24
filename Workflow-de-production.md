# Workflow de production : de la découverte à la proposition privée

## Vue d'ensemble

```text
UNESCO + Wikidata + Wikipédia
              │
        Découverte ciblée
              │
      Candidats concept/page
              │
     SEL (sélection humaine/IA)
       ├─ REJECT
       ├─ HOLD → réexamen documenté
       └─ SELECT
              │
   Acquisition de la source révisée
              │
     ENR (extraction de faits)
              │
  Contrôle du delta et des citations
              │
Propositions privées + reçus + erreurs
              │
       Révision / reprise
              │
  [Admission canonique : non activée]
```

## Étapes

1. **Importer les références UNESCO** dans un espace de travail autorisé.
2. **Découvrir** des pages et relations candidates depuis les index.
3. **Sélectionner** des couples concept/page avec `SEL_...`.
4. **Importer les décisions** en conservant les justifications et l'historique.
5. **Préparer les sources** à partir des pages sélectionnées et de leurs révisions.
6. **Enrichir** avec `ENR_...` en formulant des faits distinctifs avec citations probantes.
7. **Valider la forme des réponses**, enregistrer les propositions privées et les éventuelles erreurs.
8. **Reprendre** les cas `PARTIAL`, les `HOLD`, les corrections explicites et les découvertes supplémentaires.
9. **Différer** toute promotion canonique jusqu'à un processus indépendant, qualifié et autorisé.

## Deux objets qu'il ne faut jamais confondre

**Une mission** (`SEL` ou `ENR`) est une unité de travail dont les entrées sont figées. **Une campagne** orchestre plusieurs fenêtres et missions dans la durée. Le succès d'une mission n'établit pas la complétude d'une campagne ou d'une branche.

## Réemploi

Une source déjà traitée peut être réutilisée selon sa **page, révision, empreinte, profil d'extraction et concepts couverts**. Un nouveau concept peut nécessiter un `TARGETED_COMPLEMENT` plutôt qu'une suppression du travail antérieur ou une duplication du même fait.

### Sources du snapshot

`encyk_v32/pipeline.py`, `docs/v32/docs/11_REFERENCE_V8_IA/05_WORKFLOW_DE_BOUT_EN_BOUT.md`, `07_CONTRATS_ZIP_ET_PROMPTS.md`.

[[Contrats-SEL-ENR]] · [[Qualite-et-reprises]]
