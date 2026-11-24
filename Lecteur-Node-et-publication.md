# Lecteur Node.js et publication

Le dépôt contient une **surface de lecture Node.js** identifiée par `package.json` comme **`0.2.0-alpha.1`**, distincte du moteur Python privé.

## Fonctions présentes

- Serveur local `src/server.mjs`, catalogue et recherche (`src/catalog.mjs`).
- Vue web située dans `public/`.
- Mode de démonstration sur **données synthétiques**.
- Mode **recherche UNESCO privée non qualifiée** à partir d'un fichier local explicite (`src/research.mjs`).
- API HTTP en lecture seule, avec notamment `/healthz`, `/readyz`, `/api/v1/status`, `/api/v1/locales`, `/api/v1/search` et `/api/v1/articles/{slug}` ; `/api/v1/unesco/branch` est propre au mode recherche compatible.

## Exécuter la démonstration locale

Depuis le dépôt, avec **Node.js 22+** :

```powershell
npm run verify
npm start
```

Le serveur utilise par défaut une interface locale (`127.0.0.1`) et le port `8787`, sous réserve de disponibilité et de la configuration effective. L'URL de démonstration n'est **pas** une adresse de publication publique.

## Modes et interdictions

| Mode | État |
|---|---|
| `ENCYKLOPEDIA_MODE=demo` | Démonstration synthétique locale |
| `ENCYKLOPEDIA_MODE=research` | Recherche locale non qualifiée sur un fichier explicite |
| `ENCYKLOPEDIA_MODE=public` | **Refusé** dans l'alpha |

Le code bloque les connexions hors loopback et les méthodes de mutation. Il ne faut **pas** contourner ces protections pour publier un corpus réel.

## Conditions de publication (C1–C4)

1. **C1 — Contrats :** versions et signatures exactes du Framework/Integration Pack.
2. **C2 — Droits et contenu :** provenance, licences, vie privée, limites et autorisation d'exposition.
3. **C3 — Matérialisation :** artefacts immuables et contrôlables, intégrité et reprise.
4. **C4 — Autorisation indépendante :** accord explicite de publication des collections et projections.

Le document `docs/RELEASE_GATES.md` classe **tous les gates de production comme bloqués** dans cet état alpha. Un dérivé `read-view` n'autorise pas sa propre publication.

### Sources du snapshot

`package.json`, `src/server.mjs`, `src/research.mjs`, `docs/ARCHITECTURE.md`, `docs/RELEASE_GATES.md`, `.env.example`.

[[Federation-Kristal-et-diK]] · [[Tests-et-CI]]
