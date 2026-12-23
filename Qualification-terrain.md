# Qualification sur les ressources réelles

<!-- koa-wiki-source-review-20261223:topic -->
> **Complément du 23 décembre 2026.** Les sources et index sont des ressources de garde/consultation ; diK possède les représentations lexicales, Skope les accès structurés. Aucun test terrain, admission ou migration de production ne découle de ce rapprochement. [État vérifié du snapshot — 23 décembre 2026](Etat-du-snapshot-2026-12-23).


> **Référence historique V9/V8 ou antérieure.** Cette page conserve le contenu de l’export d’origine; ne pas l’utiliser comme recette ou preuve de qualification V10. Pour le snapshot actuel, voir [[Architecture-V10]], [[Station-V10-et-postes-IA]], [[RC4-Qualite-et-exploitation]] et [[Demarrage-et-qualification-V10]].

La recette terrain V9 DEV.7 permet de sortir des seules validations synthétiques, sans modifier le registre de production. Le script `QUALIFIER_TERRAIN.ps1` vérifie la livraison et lance `tools/qualify_environment.py` dans une génération séparée.

## Prévol standard

Le parcours vérifie les quatre ressources documentaires et des plans d'accès, amorce une identité humaine vérifiée, effectue deux fenêtres bornées de découverte Éducation, échantillonne les révisions XML, compile la bibliothèque et tente une lecture Wikidata intégrale. Aucun fait, mission ou réservation ne doit être créé dans le registre de qualification. Le dossier de qualification est conservé séparément.

Depuis le dossier extrait et vérifié :

```powershell
& .\QUALIFIER_TERRAIN.ps1
```

Avec les options explicitement choisies :

```powershell
& .\QUALIFIER_TERRAIN.ps1 -Browser -Load -Clipboard
```

| Option | Conditions et portée |
|---|---|
| `-Config` | Fichier de configuration spécifique si les chemins diffèrent |
| `-Browser` | Playwright déjà disponible ; Chromium, Chrome ou Edge compatible ; scénario synthétique isolé |
| `-Load` | Benchmark synthétique 400 000 + 10 000 assertions ; plusieurs Gio temporaires libres |
| `-Clipboard` | Test natif Win32 sur fichier factice ; remplace le presse-papiers actuel |

Aucune dépendance n'est installée automatiquement. Une politique administrateur n'est pas contournée. Le test Win32 ne prouve pas le collage réel dans ChatGPT.

## Rapport et suite

Le ZIP `ENCYK_V9_TERRAIN_*.zip` contient un rapport terrain, un SmartAudit ciblé et un manifeste. Un ZIP produit n'implique pas que tous les contrôles soient OK : lire les statuts individuels (ERROR, PARTIAL, UNAVAILABLE, NOT_EXECUTED, etc.). Les contenus de diagnostic sont privés.

Après le prévol, qualifier un SEL/ENR Éducation authentique, puis plusieurs vagues de dix conversations distribuées, avec retours désordonnés, affectations stables et vérification des preuves. La qualification matérielle et les intégrations partenaires demeurent distinctes. Voir [[Limites-et-feuille-de-route]].
