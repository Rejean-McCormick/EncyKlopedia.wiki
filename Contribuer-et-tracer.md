# Contribuer et documenter une évolution

## Avant de proposer une modification

1. Lire `AGENTS.md`, `README.md` et le chapitre pertinent de `docs/v32/docs/11_REFERENCE_V8_IA/`.
2. Décrire la **version et les fichiers réellement examinés**.
3. Distinguer une **constatation dans le code** d'une **observation sur un poste Windows** ou d'un **objectif futur**.
4. Vérifier si la responsabilité appartient à EncyK ou à un projet externe (Skope, Kristal Framework, Médiathèque, diK).
5. Fournir des tests ciblés et des preuves de non-régression pour tout code modifié.

## Rapport de changement recommandé

- **Objet et périmètre** : problème, version, composant propriétaire.
- **Sources et preuves** : fichiers, contrats, reproductibilité.
- **Différences apportées** : chemins réellement créés ou changés.
- **Vérification** : commandes exécutées et résultats, ou tests non effectués.
- **Risques et inconnues** : chemins locaux, dépendances, statut de publication.
- **Plan de retour arrière** : copies de sécurité du code ou des données si nécessaire.

## Règles de contribution documentaire

- Préserver les noms de contrat **effectifs** des ZIP et les versions de format.
- Ne pas remplacer les anciennes preuves par un chiffre plus récent sans source datée.
- Ne pas déduire une autorisation d'un nom de dossier `canon/`, d'un `QID` ou d'un résultat `processed`.
- Ne pas ajouter d'extrait privé ou de secret dans un wiki GitHub potentiellement public.
- Les corrections de documentation **ne déclenchent jamais** production, import, migration ni admission.

## Éditer ce Wiki

Ce wiki est un **dépôt Git distinct** du code principal (`REPOSITORY.wiki.git`). Les changements du wiki ne modifient pas le noyau ou le lecteur. Les pages ont des noms Markdown stables, notamment `Home.md`, `_Sidebar.md` et `_Footer.md`.

**Avant publication**, vérifier que le dépôt distant est bien le **nouveau projet EncyKlopedia** : `docs/GITHUB_SETUP.md` indique qu'un compte/référentiel homonyme a auparavant désigné un **ancien dépôt d'acquisition**, qui ne doit pas être écrasé.

### Sources du snapshot

`AGENTS.md`, `docs/GITHUB_SETUP.md`, `docs/v32/docs/11_REFERENCE_V8_IA/12_PASSATION_IA.md`, `docs/v32/docs/11_REFERENCE_V8_IA/13_REGISTRE_DES_PREUVES.md`.

[[References-du-depot]] · [[Tests-et-CI]]
