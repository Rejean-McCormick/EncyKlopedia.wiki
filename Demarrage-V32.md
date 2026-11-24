# Démarrage du noyau V32.2

> **Ce guide concerne le dépôt Python V32.2**, pas le lanceur autonome de la station V8. Ne pas utiliser ces commandes pour « réinstaller » ou « réparer » un workspace V8 existant.

## Prérequis

- Python **3.10 ou plus récent**, avec Tkinter pour l'interface graphique.
- Index externes UNESCO/Wikidata/Wikipédia accessibles sur le poste cible.
- Espace de travail **distinct** pour un pilote neuf, sur disque local.
- Configuration dérivée de `config/settings.example.json`.

Le noyau Python V32 utilise la bibliothèque standard. Le lecteur web est un autre composant, sous Node.js 22+.

## Configuration prudente

1. Consulter `MISE_A_JOUR_V32_2.md` et `README.md`.
2. Copier `config/settings.example.json` vers `config/settings.json` **sur une installation de test**.
3. Adapter les chemins des index à la machine; les chemins `D:\...` du fichier d'exemple ne sont pas des exigences universelles.
4. Choisir un `work_root` **neuf** pour le pilote, sans pointer sur la base V8 vivante.
5. Vérifier l'état des index avant toute commande préparant des tâches.

## Vérification avant production

Depuis la racine du dépôt :

```powershell
python encyk_cli.py doctor
python -m unittest discover -s tests_v32 -v
python -m compileall -q encyk_v32
```

Le fichier `EncyKlopedia.pyw` lance l'interface graphique V32. Le CLI propose notamment `index-unesco`, `discover`, `prepare`, `import`, `recover`, `retry`, `cancel-job`, `export`, `islands-scan` et `read-view`. **Ces commandes peuvent modifier le registre de travail** : ne les lancer que dans un workspace qualifié.

Exemples documentaires **sur une base de test expressément préparée** :

```powershell
python encyk_cli.py index-unesco
python encyk_cli.py discover --branch unesco.mt1.05 --budget 10000
python encyk_cli.py prepare --branch unesco.mt1.05
python encyk_cli.py jobs
```

## Attention à la migration

La version V32.2 emploie le schéma `encyk.local-manager.v32/2`. Le document `MISE_A_JOUR_V32_2.md` décrit une **migration de /1 vers /2 avec sauvegarde** avant ouverture. Une ancienne application peut ne pas reconnaître le nouveau schéma. Ne pas ouvrir une base d'archives ou le registre V8 réel avec un gestionnaire non vérifié.

## Si vous utilisez la station V8

Consulter [[Station-V8-et-campagnes]] et le code **de sa distribution autonome**. Le présent snapshot n'est pas un installateur V8.

### Sources du snapshot

`README.md`, `MISE_A_JOUR_V32_2.md`, `encyk_v32/cli.py`, `config/settings.example.json`.
