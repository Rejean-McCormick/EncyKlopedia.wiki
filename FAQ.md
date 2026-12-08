# FAQ et diagnostics — V10 RC4

**Quel état est documenté ?** Le snapshot contient V10 RC4. C'est un candidat cumulatif de développement ; la recette terrain, les partenaires réels, la publication et les droits restent distincts. L'ancienne V9 DEV.7 est conservée comme référence historique.

**Quel parcours choisir ?** Commencer par [Démarrage et qualification V10](Demarrage-et-qualification-V10). Configurer une collection d'essai et les sources réelles avant toute production massive. Ne pas employer un installateur V9 pour V10.

**Que distinguent FOUNDATION, MESH et MASSIVE ?** Le parcours V10 distingue les bases de connaissance, l'organisation en maillage et les acquisitions massives. Les missions et ensembles de QID sont sélectionnés explicitement. Le MESH n'est pas une approbation d'assertions. Voir [Architecture V10](Architecture-V10).

**Le Human Mesh est-il une preuve ?** Non. Le fichier `human_mesh.json` fourni aux nouveaux ENR dérive des relations indexées de lots FOUNDATION achevés ; il est borné et signale les troncatures. Il ne crée pas une nouvelle identité autorisée et ne remplace pas une preuve source.

**NOISE peut-il exclure automatiquement des sujets ?** Non. RC4 distingue calibration, simulation, témoins, activation explicite et désactivation. Le profil est épinglé au lot et ne s'applique pas arbitrairement à d'autres sélections.

**Comment réapprovisionner ?** Utiliser `refill-review` : examiner les pistes non acquises, déjà acquises et non résolues ; sélectionner les QID explicitement. La sélection MASSIVE épinglée doit correspondre à celle transmise au partenaire.

**Quand faut-il une dérogation ?** Après deux compléments terminés avec mêmes réserves et sans nouveau couple proposition/preuve exact, le troisième nécessite une justification. Ce signal n'est pas une mesure de la qualité intellectuelle ou de l'épuisement du sujet.

**Un reçu SmartAudit manquant signifie-t-il que le lot a échoué ?** Pas nécessairement. Une action peut être en cours. Examiner les reçus et états du lot ; les mesures historiques absentes ne sont pas transformées en durées. L'archive d'audit fournit un manifeste SHA-256 sans corpus ni logs bruts.

**Une citation exacte ou un checksum prouve-t-il la vérité scientifique ?** Non. Ils soutiennent la traçabilité et l'intégrité. L'interprétation, les droits, l'admission canonique et la publication relèvent d'autorités distinctes.

**Les anciens corpus sont-ils automatiquement migrés ?** Non. Préserver les données historiques et tester la nouvelle collection séparément. Le ZIP du wiki ne contient pas le pack applicatif ni les sources de production.

Pour les commandes et les preuves à collecter : [Station V10 et postes IA](Station-V10-et-postes-IA), [RC4 — qualité et exploitation](RC4-Qualite-et-exploitation), [Démarrage V10](Demarrage-et-qualification-V10). Les anciens détails restent dans [Démarrage V9](Demarrage-V9) et [Qualification terrain](Qualification-terrain).

Sources : `docs/v10/RC4_CUMULATIVE.md`, `docs/v10/QUALIFICATION_TERRAIN_V10.md`, `LISEZ_MOI_V10.md`. Aucune recette terrain réexécutée ici.
