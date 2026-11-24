# Projet et périmètre

## Mission

EncyKlopedia a pour ambition de produire une encyclopédie structurée autour des **88 branches thématiques UNESCO**. Le travail consiste notamment à découvrir les sujets pertinents, examiner les correspondances article–concept, extraire des faits de sources identifiées et conserver les résultats dans un registre privé traçable. Une autre partie du dépôt prépare un **lecteur public en lecture seule**, mais **sa publication réelle est actuellement bloquée**.

## Trois ensembles à distinguer

| Ensemble | État établi dans le snapshot | Fonction |
|---|---|---|
| **Noyau EncyK V32.2** (`encyk_v32/`) | Code Python présent | Registre local, sources indexées, découverte, packs de sélection/enrichissement, import et récupération |
| **Lecteur EncyKlopedia 0.2.0-alpha.1** (`src/`, `public/`, `package.json`) | Code Node.js présent | Démonstration locale ou recherche UNESCO privée non approuvée, jamais service public de production |
| **Station autonome V8** | **Documentation**, mais distribution exécutable séparée | Campagnes, vue de production et dix postes ; vérifier le ZIP V8 réellement installé |

Ce tableau est essentiel : **un document de V8 n'établit pas que son moteur se trouve dans ce dépôt**. De même, un ancien script V27/V30 est une trace de fonctionnalité historique, pas nécessairement un module actif.

## Ce que le dépôt n'est pas

- Un importateur autorisé à publier les faits contenus dans un `ENR`.
- Un remplacement de **Skope**, **Kristalizer**, du **Kristal Framework** ou de la **Médiathèque**.
- Un miroir du corpus Wikipédia/Wikidata mondial ou des bases Windows vivantes.
- Une preuve que les 88 branches sont scientifiquement complètes.
- Un serveur Internet public prêt à déployer.

## Principes de conception

1. **Distinction des identités :** branche UNESCO, concept, QID Wikidata, page Wikipédia, assertion et îlot Kristal sont différents.
2. **Provenance :** conserver identifiants, révisions, textes et preuves associés à chaque mission.
3. **Rôles séparés :** acquisition privée d'un côté, approbation et publication canonique de l'autre.
4. **Reprise sans perte :** préserver les retours partiels, les erreurs et les versions antérieures.
5. **Sources externes intactes :** lecture indexée préférée à la copie ou à la réécriture de corpus.

## Documentation de référence

`README.md`, `AGENTS.md`, `docs/v32/docs/11_REFERENCE_V8_IA/00_INDEX.md`, `docs/ARCHITECTURE.md`.

[[Architecture-et-composants]] · [[Limites-et-feuille-de-route]]
