# Démarrage et qualification V10

**RC4, qualification terrain non établie.** Utiliser un dépôt cumulatif vérifié et une collection d'essai neuve; ne pas installer V10 avec les scripts V9 ou GitSink.bat. Conserver l'ancien dépôt et les données en sauvegarde. Ne pas démarrer une production massive avant le premier passage borné.

## Préparer

- PowerShell 7; Python 3.11+ et SQLite FTS5 selon la recette terrain (la recette RC4-POSTES-1 utilise Python 3.13).
- Renseigner une configuration V10 réelle à partir de `docs/v10/config.v10.example.json` : racines `skope`, `kristalizer`, `arketype`, `kit`, `framework`; fichiers `index`, `dump`, `wiki`, `direct`, `xml`; `legacy_db` facultatif.
- Choisir `$collection` et `$config` comme chemins locaux réels, distincts de la production.

```powershell
python ENCYK_V10.py --collection $collection terrain-check --config $config
if ($LASTEXITCODE -ne 0) { throw 'Précontrôle en échec' }
python -m unittest discover -s tests -p 'test_v10*.py' -v
if ($LASTEXITCODE -ne 0) { throw 'Tests en échec' }
.\DEMARRER_ENCYK_V10.ps1 -Collection $collection -Config $config
```

Le lanceur `QUALIFIER_ENCYK_V10.ps1` accepte également `-Collection` et `-Config`. Les tests partenaires synthétiques requièrent les vrais chemins via `SKOPE_TEST_REPO`, `KRISTALIZER_TEST_REPO`, `ARKETYPE_TEST_REPO`, `KIT_TEST_REPO`, `FRAMEWORK_TEST_REPO`. Un scénario ignoré n'est pas un succès.

## Passage réel borné

Créer l'ossature MESH, examiner des définitions intellectuellement différentes, sélectionner explicitement modèles et sources et exécuter le pilote sur une petite sélection. Vérifier les reçus et manifestes natifs; les données et configurations privées sont nécessaires. Les résultats V9 et les tests de préparation ne remplacent pas cette recette. Consulter la procédure complète dans le dépôt avant toute opération.

Voir [[Architecture-V10]] et [[Station-V10-et-postes-IA]].

## Sources du snapshot

- `LISEZ_MOI_V10.md`
- `docs/v10/QUALIFICATION_TERRAIN_V10.md`
- `docs/v10/MISE_A_JOUR_POSTES_V1.md`
- `DEMARRER_ENCYK_V10.ps1`
- `QUALIFIER_ENCYK_V10.ps1`
