# Tests, CI et niveaux de vérification

Le dépôt contient **deux filières de vérification** qu'il ne faut pas mélanger : le lecteur Node.js et le noyau Python V32.2.

## Lecteur Node.js (0.2-alpha)

```powershell
npm run verify
```

Cette commande exécute les contrôles de syntaxe (`npm run check`) et la suite Node (`npm test`). Le workflow `.github/workflows/ci.yml` configure un job Ubuntu/Node 22, incluant un contrôle de refus du mode `public`.

## Noyau Python V32.2

```powershell
python -m unittest discover -s tests_v32 -v
python -m compileall -q encyk_v32
```

Le workflow `.github/workflows/v32-python.yml` définit une matrice **Ubuntu/Windows × Python 3.10/3.12**. **La présence d'un fichier CI n'est pas une preuve que tous ses jobs ont réussi sur le GitHub distant.**

## Niveau de preuve

| Niveau | Signification |
|---|---|
| Source présente | Le code/document existe dans le snapshot |
| Test unitaire local | Un comportement a été exercé sur fixture |
| Test d'intégration Windows | Une distribution précise a été exécutée sur Windows |
| Qualification des index vivants | Le vrai corpus et les chemins du poste ont été audités |
| Autorisation canonique | Un processus d'autorité indépendant a approuvé les états |
| Publication | Les gates C1–C4 et opérations de production sont satisfaits |

Les notes de `MISE_A_JOUR_V32_2.md` rapportent **30 tests V32 et 15 tests historiques ciblés** sur fixtures Linux. Ce sont des résultats **de cette livraison décrite**, et non des résultats CI ou Windows vérifiés par ce wiki.

## Avant une modification

- Identifier le module propriétaire et le snapshot du code.
- Ajouter des tests de non-régression dans la filière adéquate.
- Vérifier contrats de formats, IDs, états, cas partiels et défaillances.
- Conserver des copies des données réelles avant toute migration volontaire.
- Ne pas confondre **documentation** avec modification d'un moteur ou installation d'un overlay.

### Sources du snapshot

`package.json`, `tests_v32/`, `tests/`, `.github/workflows/ci.yml`, `.github/workflows/v32-python.yml`, `MISE_A_JOUR_V32_2.md`.

[[Demarrage-V32]] · [[Exploitation-et-securite]]
