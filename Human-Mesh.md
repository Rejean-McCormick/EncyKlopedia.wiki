# Human Mesh — tissu humain transversal

> **Référence historique V9/V8 ou antérieure.** Cette page conserve le contenu de l’export d’origine; ne pas l’utiliser comme recette ou preuve de qualification V10. Pour le snapshot actuel, voir [[Architecture-V10]], [[Station-V10-et-postes-IA]], [[RC4-Qualite-et-exploitation]] et [[Demarrage-et-qualification-V10]].

Le Human Mesh constitue le socle d'exploration humaine de V9, commun aux 88 perspectives UNESCO. L'espace 89 est une vue transversale et non une branche supplémentaire du thésaurus.

## Identité et contribution

L'identification d'une personne s'appuie sur une identité Wikidata vérifiée, notamment `P31 = Q5` dans l'index compact. Les libellés français, anglais et multilingues sont des moyens de recherche, pas des clés d'identité. Deux homonymes restent distincts. Le QID demeure une référence externe ; il ne devient pas un identifiant canonique Kristal par simple import.

Une personne peut être reliée à une œuvre, une découverte, une institution, une discipline, un lieu ou un événement. Les relations doivent correspondre à des acquisitions documentées. Les relations entrantes peuvent être explorées sans inventer une seconde assertion inverse.

## Découverte à partir des humains

1. Identifier les personnes vérifiées pertinentes pour les concepts de la perspective.
2. Explorer leurs relations et les documents associés, par fenêtres bornées.
3. Sélectionner puis enrichir les documents pertinents.
4. Rattacher les assertions et les preuves aux identités communes ; leur classement peut concerner plusieurs branches.

Le curseur durable introduit en DEV.5 conserve la personne, la direction, la propriété, la relation et la page. La fenêtre de calcul ne constitue pas une limite définitive de connaissances. Un test synthétique rapporte la récupération de 123 contributions avec des fenêtres de sept unités ; les coûts réels sur l'index intégral restent à mesurer.

## Exploration et comptage

Le nombre de personnes actives dans le registre est différent du nombre de sujets `P31 = Q5` dans l'index Wikidata externe. Le second comptage est explicite, indexé et lié à l'état du référentiel. Une observation périmée ou non disponible reste signalée ; elle ne devient pas un zéro.

La notice Wikidata complète est consultable par le lecteur rapide et son localisateur qualifié, sans balayage intégral du dump. La lecture d'une fixture JSON non compressée a été rapportée comme réussie ; la lecture réelle du BZIP2 demeure une exigence de terrain (Q47).

[[Branches-UNESCO]] · [[Sources-et-index]] · [[Registre-et-provenance]]

## État V10 RC4 — INDUSTRIEL-13 à 15 (8 décembre 2026)

Le journal propriétaire signale `ACQUISITION_COMPLETE` pour les 4 076 053 humains prioritaires, répartis en 4 077 partitions (7 307 878 273 octets gzip). Le profil total comprend 13 698 248 humains, dont 9 622 195 en réserve. Ces chiffres sont **rapportés**, non vérifiés sur les fichiers terrain dans cet overlay.

- **INDUSTRIEL-13 :** les nouveaux ENR consultent le profil global achevé via des requêtes SQLite par QID. Les anciennes missions et les anciens lots FOUNDATION restent intacts. Le contexte est limité à 100 nœuds/source, 30 arêtes par sens/nœud, 200 relations/source et 4 000 relations/mission. Un profil inachevé conserve le comportement antérieur ; une génération complète incohérente est refusée. Aucun élargissement des identités/PID autorisés ni de l'autorité des preuves.
- **INDUSTRIEL-14 :** projection native compacte reprenable, avec contrôles avant et après restauration. Le journal rapporte un pilote intégré de 5 000 humains / 5 partitions ; cela ne démontre pas une projection globale achevée.
- **INDUSTRIEL-15 :** index SQLite privé dérivé, indépendant de la campagne compacte, limité aux partitions commises du point de reprise. Les résultats renvoient aux assertions et aux preuves natives revérifiées, sans duplication des preuves JSON. Les cibles de qualificateurs ne sont pas indexées en sens inverse.

Pour les commandes, contraintes de stockage et qualification, voir [[RC4-Qualite-et-exploitation]]. Aucun build Kit, consolidation Manager, admission canonique ou publication ne résulte de ces opérations. L'intégration automatique de l'index compact dans MESH/ENR reste ouverte.

Sources : `docs/v10/MISE_A_JOUR_INDUSTRIELLE_13.md`, `14.md` et `15.md` (même préfixe), `docs/v10/LISTE_CLOTURE_INDUSTRIELLE.md`, `encyk_v10/mission_support.py`.
