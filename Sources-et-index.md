<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Garde et accès aux sources textuelles, index et ressources lexicales; parcours de contenu assisté par IA distinct du profil SenTient strict. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# Sources et index documentaires

<!-- koa-wiki-source-review-20261223:topic -->
> **Complément du 23 décembre 2026.** Préserver la langue du lexème parent, les identifiants L/S/F et les traits; les références candidates ne constituent pas un crosswalk canonique. Ne pas reconstruire les index pour les découvrir. [État vérifié du snapshot — 23 décembre 2026](Etat-du-snapshot-2026-12-23).


> **Référence historique V9/V8 ou antérieure.** Cette page conserve le contenu de l’export d’origine; ne pas l’utiliser comme recette ou preuve de qualification V10. Pour le snapshot actuel, voir [[Architecture-V10]], [[Station-V10-et-postes-IA]], [[RC4-Qualite-et-exploitation]] et [[Demarrage-et-qualification-V10]].

| Ressource | Fonction | Limite |
|---|---|---|
| UNESCO / SKOS | Concepts, relations, classification | Ne prouve pas un fait encyclopédique |
| Mappings P3916 | Alignements candidats | Ne vaut pas identification définitive |
| Wikidata compact / Skope | Identités, libellés, relations, découverte | Ne restitue pas nécessairement les statements complets |
| Index Wikipédia | Pages, titres, QID, révisions | Ne remplace pas le texte original |
| Index d'accès direct et corpus XML | Lecture de la révision épinglée | Une citation présente peut rester mal interprétée |
| Wikidata intégral et localisateur | Consultation de la notice brute | Exige les ressources qualifiées de lecture rapide |
| Bibliothèque native | Contexte, conventions et contrats | N'est pas une preuve documentaire de la mission |

## Exploitation

Les chemins sont ceux de la configuration locale, notamment les champs `wiki`, `wikidata`, `direct`, `xml`, `wikidata_dump`, `wikidata_locator` et `reader_python` documentés dans le développement V9. Ils ne doivent pas être présumés valides sur toute machine. Les index de source sont ouverts en lecture seule ; ne pas les reconstruire dans le cadre d'un simple diagnostic.

La découverte utilise des recherches bornées et des curseurs. Le lecteur intégral vérifie l'identité du QID et le localisateur associé au dump ; une ressource manquante ou divergente doit être signalée, pas remplacée par une notice déduite du compact. Le prévol de terrain examine les plans d'accès indexés et un échantillon de révisions XML.

Ne pas mettre les dumps, les notices privées ou les corpus de mission dans le wiki. L'accès à une source n'est pas une autorisation de publication.

[[Human-Mesh]] · [[Qualification-terrain]] · [[Registre-et-provenance]]
