# Sources et index documentaires

Les sources sont utilisées pour des opérations différentes et ne sont **pas interchangeables**.

| Source | Usage | Ce qu'elle ne prouve pas |
|---|---|---|
| **UNESCO / SKOS** | Concepts, branches, relations et libellés | Qu'un fait encyclopédique sur une page soit vrai |
| **P3916 candidats** | Propositions d'appariement vers Wikidata | Exactitude d'un lien concept–entité sans revue |
| **Skope / Wikidata compact** | Voisins de graphe, QID, relations, priorités de découverte | Statement original doté de qualifiers et références |
| **Index Wikipédia** | `page_id`, révisions, titres, QID, recherche | Citation textuelle si le Wikitext n'a pas été consulté |
| **Wikitext original** | Lecture de l'article à une révision et citation verbatim | Interprétation correcte de toute affirmation extraite |
| **Médiathèque** | Conservation et référencement des objets documentaires | Autorisation d'admettre une proposition canonique |

## Provenance d'un fait

Pour pouvoir retracer une proposition, conserver :

- le `page_id` et `revision_id` réellement fournis ;
- la portion source (`source_quote`) **présente dans le texte correspondant** ;
- un repère de lecture (`source_locator`) ;
- les concepts et identifiants de sujet réellement autorisés par la mission ;
- la couverture des sections et l'état du retour.

Le moteur `encyk_v32/pipeline.py` vérifie notamment la cohérence **formelle** des identifiants, de la révision et de la citation littérale. Cette vérification ne constitue pas à elle seule une expertise scientifique de la phrase.

## Mise à jour des index

Le dépôt renvoie historiquement à des index sur `D:\EncyKlopedia\...`. Ce sont des **emplacements de configuration**, non des fichiers systématiquement présents dans GitHub. La source peut changer entre deux campagnes : épingler les révisions et l'`extraction_profile`, puis contrôler la cohérence des indices.

Éviter les balayages intégraux de dumps mondiaux pour une vérification pouvant être faite par requêtes indexées. Ne pas copier de corpus privés ou de dumps massifs dans le wiki.

### Sources du snapshot

`encyk_v32/sources.py`, `docs/v32/docs/02_SOURCES_ET_INDEX/`, `docs/v32/docs/11_REFERENCE_V8_IA/03_SOURCES_ET_INVENTAIRE.md`.

[[Branches-UNESCO]] · [[Qualite-et-reprises]]
