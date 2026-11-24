# Les 88 branches UNESCO

## Le périmètre documentaire

Le projet utilise **88 espaces thématiques** issus du thésaurus UNESCO, regroupant des concepts, des libellés, des relations et des correspondances candidates vers Wikidata.

La branche constitue une **unité d'organisation**, non un article, un QID unique ou un Kristal canonique.

### Identités distinctes

| Objet | Exemple ou forme | Rôle |
|---|---|---|
| Branche | `unesco.mt2.45` | Périmètre thématique (Météorologie) |
| Concept | ID de concept UNESCO | Sujet documentaire répertorié dans le thésaurus |
| Candidat | `(branch_id, concept_id, page_id)` | Hypothèse de pertinence d'une page Wikipédia |
| QID | `Q...` | Entité Wikidata utilisée comme alignement ou piste |
| Proposition | ID généré par EncyK | Fait candidat privé avec justification et sources |
| Îlot Kristal | Identité de l'autorité Framework | Cible potentielle distincte de la branche |

Une même page peut concerner plusieurs concepts ou plusieurs branches. L'exploration doit donc préserver les **relations plusieurs-à-plusieurs**, plutôt que ramener un concept à une seule page ou à un seul QID.

## Découverte et sélection

Les relations UNESCO/SKOS, les correspondances P3916, les titres Wikipédia, les catégories et les relations de graphe sont des **indices**. Une page candidate est sélectionnée lorsque son contenu correspond suffisamment au concept, pas simplement parce que son titre ou sa relation Wikidata ressemble à un libellé.

États de décision : `SELECT`, `REJECT`, `HOLD`. `HOLD` conserve un cas où les données ne suffisent pas pour trancher.

## Que signifie une couverture complète ?

Ce n'est pas simplement « 100 % de concepts avec au moins une proposition » : des sous-thèmes, mécanismes, controverses et exceptions peuvent encore manquer. Les compteurs de production documentent **le traitement effectué**, non l'exhaustivité scientifique.

## Références locales

`ecosystem/UNESCO_Kristals/` contient des références de branches et de mappings. Elles peuvent être des **snapshots sources**, pas des vérités admises ou des autorisations d'écrire sous `canon/`.

### Sources du snapshot

`docs/v32/docs/02_SOURCES_ET_INDEX/02_UNESCO_LDH_88_BRANCHES.md`, `docs/v32/docs/11_REFERENCE_V8_IA/03_SOURCES_ET_INVENTAIRE.md`, `docs/v32/docs/11_REFERENCE_V8_IA/08_MODELE_TECHNIQUE.md`.

[[Sources-et-index]] · [[Registre-et-provenance]]
