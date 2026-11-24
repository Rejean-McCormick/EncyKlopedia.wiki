# Station V8 et campagnes

> **Statut des informations :** les références `docs/v32/docs/11_REFERENCE_V8_IA` décrivent une livraison **autonome V8**, mais **le code complet de celle-ci ne figure pas dans ce snapshot de dépôt**. Toute commande, URL, configuration ou protection doit être recontrôlée sur le ZIP V8 réellement installé.

## Finalité

La station V8 organise la production documentaire des **88 branches UNESCO** et la préparation de missions auprès de **dix postes de conversation**. Sa documentation décrit une campagne alimentée par découvertes successives et retours importés.

Il faut distinguer trois niveaux :

1. **Branche** : domaine thématique durable, par exemple `unesco.mt2.45` (Météorologie).
2. **Fenêtre de découverte** : portion bornée d'exploration, avec budgets, limites et motif d'arrêt.
3. **Mission SEL/ENR** : archive figée identifiant des candidats ou des articles à étudier.

La fin d'une fenêtre ou la libération des dix postes **ne signifie pas** que la branche est achevée scientifiquement.

## Comportements rapportés pour la livraison autonome

- Découverte Skope, titres, liens Wikipédia et relations de thésaurus, organisée en tours bornés.
- Préparation de packs `SEL` et `ENR` transmis aux postes.
- Réimport des réponses, conservation des propositions privées et reprise des tâches partielles.
- Possibilité de pause et de continuation de campagnes sans suppression du stock acquis.
- Pilotage de plusieurs branches ; les chiffres historiques restent liés à une version et une date précises.

La documentation mentionne notamment un maximum **de dix postes**, des tours et des plafonds configurables, et des fenêtres successives. **Ne pas transformer ces valeurs de travail en garanties de performance ni présumer qu'elles ont exactement la même valeur dans la station installée.**

## Pratiques de sûreté

- Ne jamais repackager une mission existante sous le même `job_id` avec un autre contenu.
- Ne pas lancer une découverte non bornée simplement parce qu'une branche possède encore des concepts peu documentés.
- Conserver le motif d'arrêt d'une fenêtre, les révisions et les hash des packs.
- Ne pas « réparer » un import partiel en supprimant un retour précédent.
- **Ne jamais importer une mise à jour GitHub Wiki comme un ZIP de mission EncyK.**

## Comment vérifier le comportement actuel ?

Ouvrir dans la **distribution V8 séparée** le code du lanceur, de la station et de l'ordonnanceur de campagne. Confronter les écrans et les tests à cette distribution avant de documenter un endpoint ou un paramètre comme effectivement disponible.

### Sources du snapshot

`docs/v32/docs/11_REFERENCE_V8_IA/05_WORKFLOW_DE_BOUT_EN_BOUT.md`, `06_CAMPAGNES_V8.md`, `10_INSTALLATION_SECURITE.md`, `AGENTS.md`.

[[Workflow-de-production]] · [[Limites-et-feuille-de-route]]
