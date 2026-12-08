# SmartAudit — diagnostic et pilotage

> **Référence historique V9/V8 ou antérieure.** Cette page conserve le contenu de l’export d’origine; ne pas l’utiliser comme recette ou preuve de qualification V10. Pour le snapshot actuel, voir [[Architecture-V10]], [[Station-V10-et-postes-IA]], [[RC4-Qualite-et-exploitation]] et [[Demarrage-et-qualification-V10]].

SmartAudit observe le registre, les stocks, la production et les ressources. L'audit est en lecture seule pour le patrimoine et ne crée ni missions ni décisions de production. Les observations externes peuvent être effectuées hors de l'instantané SQL et doivent être identifiées comme telles.

## Mesures utiles

| Domaine | Indicateurs |
|---|---|
| Stock | PENDING/SELECTED admissibles, réservations globales, exclusions d'état, NOISE |
| Production | File, états, missions, retours groupés ou indépendants, reçus |
| Rendement | Faits acceptés, nouveaux faits, invalides et dénominateur |
| Délais DEV.7 | Temps de traitement et attente par hash unique, moyenne, médiane, P95 |
| Découverte | Fenêtres, curseurs, familles de routes et durées observées |
| Sémantique | Assertions, preuves, occurrences, facettes, réemploi |
| Qualité | Échantillon de sections ENR, historique et revues |
| Ressources | Intégrité SQLite, bibliothèque, index, espace disque et mémoire si mesurée |

L'admissibilité observée précède la matérialisation des sources et le rafraîchissement NOISE. La suspension et la pause de découverte sont des états distincts. Un délai d'attente inclut éventuellement l'attente de scellement du lot ; il ne mesure pas le temps de réflexion de l'IA.

## Exports

Les rapports JSON/CSV et le ZIP manifesté comprennent notamment `audit.json`, `operations.csv`, `returns.csv`, `exceptions.csv`, `quality_history.csv`, `stock_admissibility.json`, `acquisition_metrics.json`, `section_sample.json`, `references.json` et `health.json` dans la famille d'exports documentée DEV.6–DEV.7. Les périmètres, limites de lignes, dates d'observation et mesures N/D doivent rester explicites. Les compteurs globaux ne sont pas des compteurs propres à une branche.

Les exports standard sont conçus pour éviter textes bruts et notes privées ; contrôler toutefois chaque export avant tout partage. Un ZIP de diagnostic n'est pas un retour de mission. Une intégrité SQLite correcte ne garantit ni la qualité scientifique ni l'absence de toutes les anomalies applicatives.

Q75 reste partielle : instrumentation fine, mesures d'actions humaines et qualification réelle ne sont pas terminées.

[[Exploitation-et-securite]] · [[Qualite-et-reprises]] · [[Tests-et-CI]]
