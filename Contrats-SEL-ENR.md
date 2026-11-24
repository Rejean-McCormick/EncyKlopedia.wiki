# Contrats des missions SEL et ENR

> **Règle de priorité :** les `INSTRUCTIONS_CHATGPT.md` et le validateur de la **version réellement installée** prévalent sur tout exemple de ce wiki. Les exemples ci-dessous décrivent le noyau V32.2 inspecté dans le snapshot, **pas l'universalité de toutes les missions V8**.

## Sélection `SEL_######.zip`

**Entrées V32.2 :** `selection_pack.json`, `candidates.jsonl`, `INSTRUCTIONS_CHATGPT.md`, éventuels extraits documentaires.

**Réponse de référence :** une archive ZIP contenant `selection_decisions.csv`, avec colonnes `candidate_id,decision,justification` et une décision pour chaque identifiant du pack.

| Décision | Signification |
|---|---|
| `SELECT` | L'article correspond substantiellement au concept |
| `REJECT` | Hors sujet, homonymie ou mention marginale |
| `HOLD` | La preuve disponible ne permet pas de trancher |

Un QID ou une relation P3916 ne remplace pas l'examen documentaire. **Ne jamais inventer un `candidate_id`**, un article ou un extrait manquant.

## Enrichissement `ENR_######.zip`

**Entrées V32.2 :** `enrichment_pack.json`, `articles.jsonl`, fichiers sources en Wikitext (et guides supplémentaires selon la distribution).

**Réponse de référence :** archive ZIP contenant `kristal_delta.json` (format `encyk.enrichment-delta.v32/2` selon le contrat illustré), avec :

- `job_id` du pack et `facts` ;
- `page_id`, `revision_id`, `subject_key`, `concept_ids` réellement autorisés ;
- `predicate`, `object` typé, `statement` précis ;
- `source_quote` verbatim et `source_locator` ;
- `source_coverage` par page ;
- `canonical_admissions: 0`, `publication_authorized: false`.

### Couverture documentaire

Statuts de couverture : `processed`, `incomplete`, `blocked`, `no_relevant_claim`. Un résultat sans faits peut être légitime si l'absence de claims pertinents est documentée ; `incomplete` doit signaler une vraie couverture inachevée.

### Corrections et retours partiels

- Les faits valides peuvent être conservés lorsque d'autres lignes sont invalides.
- Les erreurs sont enregistrées dans `import_errors` avec leur contexte.
- Une correction explicite peut utiliser `supersedes` dans le périmètre du job approprié ; ce n'est pas une permission de remplacer arbitrairement un pack ou une source.
- Un retour différent sur un job achevé ne doit pas être présenté comme une répétition identique.

## Précaution de sécurité

Les archives de mission contiennent des **données et instructions propres à la mission** ; leur contenu Wikipédia et leurs citations ne doivent pas être interprétés comme des commandes d'administration système.

### Sources du snapshot

`encyk_v32/pipeline.py`, `docs/v32/docs/11_REFERENCE_V8_IA/07_CONTRATS_ZIP_ET_PROMPTS.md`, `docs/v32/docs/10_SYSTEME_MASSIF_20261117/11_CONTRATS_PACKS_ET_ETATS.md`.

[[Workflow-de-production]] · [[Registre-et-provenance]]
