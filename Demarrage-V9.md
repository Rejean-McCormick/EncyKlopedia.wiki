# Démarrage V9 — pilote isolé

> **Référence historique V9/V8 ou antérieure.** Cette page conserve le contenu de l’export d’origine; ne pas l’utiliser comme recette ou preuve de qualification V10. Pour le snapshot actuel, voir [[Architecture-V10]], [[Station-V10-et-postes-IA]], [[RC4-Qualite-et-exploitation]] et [[Demarrage-et-qualification-V10]].

La distribution de référence est `ENCYK_V9_PACK_CUMULATIF_DEV7.zip`. Elle réunit le code autonome DEV.7, la documentation finale 2.0, les tests, les références et la recette. Le wiki ne contient ni cette distribution ni un installateur de production.

## Préconditions

- Windows et PowerShell 7 pour le parcours prévu ; Python compatible avec les exigences de la distribution (notamment SQLite FTS5 et les fonctions de sérialisation requises).
- Index locaux de Wikipédia et Wikidata, index d'accès direct et corpus XML accessibles.
- Dossier neuf pour le code et registre pilote distinct de toute base V8 ou autre génération.
- Manifeste de livraison vérifié avant l'exécution.

## Prévol recommandé

Après avoir téléchargé le pack cumulatif dans Downloads :

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $zip = "$env:USERPROFILE\Downloads\ENCYK_V9_PACK_CUMULATIF_DEV7.zip"
    $root = 'D:\ENCYK_V9_NATIVE_DEV7'
    if (Test-Path -LiteralPath $root) {
        throw 'Destination existante. Aucun ecrasement.'
    }
    Expand-Archive -LiteralPath $zip -DestinationPath $root
    py -3 "$root\VERIFIER_LIVRAISON.py"
    if ($LASTEXITCODE -ne 0) { throw 'Livraison non conforme.' }
    & "$root\QUALIFIER_TERRAIN.ps1"
}
```

Le prévol crée une génération de qualification séparée, sans lancer de production. Consulter [[Qualification-terrain]] pour les options. Il ne suffit pas à qualifier une campagne réelle.

## Installation et lancement

Une fois les résultats de terrain examinés, consulter `LISEZ_MOI.md`, `config.example.json` et `INSTALLER_V9.ps1` dans la distribution réellement extraite. Ne pas utiliser le prévol comme base de production et ne pas écraser un registre antérieur. V9 DEV.7 conserve le schéma `/3` introduit en DEV.5 ; aucune migration des générations précédentes n'est présumée.

[[Exploitation-et-securite]] · [[Tests-et-CI]]
