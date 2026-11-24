# Fédération Kristal, diK et réalisation linguistique

## Frontière canonique

Le **Kristal Framework / Authoring Kit** demeure l'autorité des identités et états admis (KQ, KP, KA, KS). EncyK produit des **propositions privées** et des vues de travail ; il ne doit pas inventer une nouvelle autorité canonique.

`encyk_v32/federation.py` fournit des outils d'inventaire et de consultation des îlots. La documentation V32.2 précise que **l'admission via Kit reste désactivée jusqu'à qualification des contrats**.

## Relations d'identité

Une branche UNESCO, un concept, un QID Wikidata et une identité locale Kristal ne sont pas le même objet. Plusieurs correspondances sont possibles, parfois ambiguës, et exigent un arbitrage.

### Registre fédéré diK V5.9

Le document `docs/v32/docs/13_DIK_INTEROP/00_REGISTRE_FEDERE_V59.md` décrit un **précontrôle candidat en lecture seule**. Il distingue les identités locales `namespace_id` + `KQ/KP` des alignements externes `Q/P`. Un rapprochement exact signalé par une autre application ne vaut pas admission automatique dans EncyK.

## Chaîne linguistique projetée

La cible architecturale sépare :

```text
Identité et assertion sémantique approuvées (Framework)
                   │
        Projection de lecture dérivée
                   │
     Liaisons lexicales revues (diK)
                   │
   Réalisation grammaticale typée (GF)
                   │
       Texte affichable par langue
```

Les composantes lexicales (Kaikki, UniMorph, Wikidata Lexemes), les dictionnaires diK et le GF Wordbench sont mentionnés dans les travaux préparatoires. **La qualification d'une réalisation multilingue de production reste un projet**, pas une propriété de l'alpha déjà certifiée.

## Règle de gouvernance

Ne jamais traiter une phrase bien formée ou traduite comme une nouvelle assertion canonique. L'absence de traduction ou de construction grammaticale fiable doit rester visible au lecteur.

### Sources du snapshot

`encyk_v32/federation.py`, `docs/ARCHITECTURE.md`, `docs/LANGUAGE_ARCHITECTURE.md`, `docs/v32/docs/09_FEDERATION_KRISTAL/`, `docs/v32/docs/13_DIK_INTEROP/00_REGISTRE_FEDERE_V59.md`.

[[Architecture-et-composants]] · [[Lecteur-Node-et-publication]]
