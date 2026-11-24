# FAQ et diagnostics

### Ce dépôt contient-il la station V8 entière ?

**Non, pas dans le snapshot examiné.** Le noyau `encyk_v32/` et les documents V8 sont présents, mais la distribution autonome avec son code de station complet doit être vérifiée séparément.

### Le fichier `EncyKlopedia.pyw` lance-t-il la station V8 ?

Il lance l'**interface du noyau V32** de ce dépôt. La station V8 a un lanceur et un code propres à sa distribution autonome.

### Peut-on publier les propositions `DRAFT` ?

**Non.** Une proposition privée n'est pas une admission canonique, et l'alpha Node refuse la publication publique réelle.

### `SELECT` signifie-t-il que le fait est vérifié ?

**Non.** `SELECT` indique la pertinence documentaire d'une association page/concept. L'extraction, les preuves, la revue et l'admission sont des étapes distinctes.

### Une citation qui apparaît mot pour mot dans le Wikitext est-elle suffisante ?

Elle fournit une **traçabilité formelle**, mais il faut encore vérifier que son sens justifie l'assertion et que les nuances, dates et unités sont correctement utilisées.

### Faut-il télécharger Wikipédia/Wikidata pour lancer les tests ?

Les **tests synthétiques** et la compilation du noyau ne devraient pas demander les index de production. En revanche, la découverte et l'extraction **réelles** dépendent des corpus/index configurés.

### Comment traiter un retour `PARTIAL` ?

Conserver ce qui a été validé, consulter `import_errors`, identifier les lacunes et utiliser la reprise ou la correction explicitement prévue par le contrat. Ne pas supprimer le résultat partiel.

### Peut-on utiliser ce Wiki pour installer un overlay V8 ?

Non. Ce paquet contient **uniquement de la documentation GitHub Wiki** et un outil de publication du wiki. Il n'est **pas** un retour SEL/ENR, une migration ni un patch de la station.

### Quel est le bon dépôt GitHub ?

Le snapshot contient un avertissement dans `docs/GITHUB_SETUP.md` : le nom `Rejean-McCormick/EncyKlopedia` a été utilisé par **un ancien dépôt** et ne doit pas être écrasé sans vérification. Le wiki doit être publié seulement dans le dépôt confirmé par son propriétaire.

### D'où viennent les faits de ce wiki ?

Du **snapshot du dépôt transmis**, principalement `README.md`, `AGENTS.md`, `encyk_v32/`, `src/`, `docs/ARCHITECTURE.md`, `docs/RELEASE_GATES.md` et les références sous `docs/v32/`.

[[Home]] · [[References-du-depot]]
