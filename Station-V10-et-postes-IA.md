# Station V10 et postes IA

**RC4-CONTEXTE-1 + RC4-POSTES-1** : un opérateur, une collection, jusqu’à dix postes documentaires. Aucun transfert automatique vers ChatGPT ni publication. Les missions et retours restent gouvernés par les exporteurs, validateurs, verrous et reçus V10.

## Configurer les postes

- **Concentré** : une perspective FOUNDATION ou une branche pour les postes.
- **Distribué** : perspectives distinctes, jusqu’à dix, avec possibilité de laisser des postes libres. Les configurations sont mémorisées séparément.
- Changer de mode met le remplissage en pause et conserve les missions déjà affectées; aucun réacheminement ni annulation automatique.
- Inscrire une campagne existante ou des lots déjà acquis d’une perspective. Un lot sans branche commune reste classé par phase. Les cas ambigus exigent un choix manuel.
- Reprendre le remplissage : ENR déjà sélectionnés d’abord, puis SEL, uniquement dans les campagnes inscrites. Si les sources manquent, laisser les postes libres avec motif. Reprendre les missions existantes sans les reconstruire; réserver une page même lorsque sa révision diffère.

## Contexte permanent et bibliothèque

Le poste IA reçoit un contexte permanent et une bibliothèque de référence épinglée. Vérifier `V10_LIBRARY_MANIFEST.json` et les empreintes utiles; `V10_LIBRARY_INDEX.sqlite` est un index FTS5 facultatif. Transmettre explicitement texte et ZIP une fois par conversation et réinitialiser le contexte concerné lorsque l’empreinte change. Les anciens packs demeurent immuables. Si le contexte manque, demander sa retransmission plutôt que supposer une mémoire inter-conversations.

Les références de constitution, Arketype, UNESCO et autres modèles éclairent une mission; elles ne constituent pas ses preuves. Le poste produit seulement le retour demandé et n’autorise ni fusion, ni admission, ni publication.

## État natif

`encyk_v10/posts.py` gère `station/posts.json`, format `encyk.v10.posts/1`, dix lanes et `publication_authorized: false`. Le changement d’affectation ne confère pas d’autorité sur les campagnes.

Voir [[RC4-Qualite-et-exploitation]] et [[Demarrage-et-qualification-V10]].

## Sources du snapshot

- `encyk_v10/posts.py`
- `docs/v10/MISE_A_JOUR_POSTES_V1.md`
- `docs/v10/CONTEXTE_POSTE_IA_V1.md`
