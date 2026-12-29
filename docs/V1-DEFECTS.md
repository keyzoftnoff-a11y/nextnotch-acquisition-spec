# Audit de la V1 — base de réparation (29/12/2026)
Observations sur le ZIP V1 « Acquisition-OS-apercu.zip ». 193 entrées, Node 24, TypeScript + SQLite + HTML/JS, sans runtime dependency ni Electron. Les 15 tests originaux passaient; serveur et assets Agent Floor répondaient HTTP 200; démo 12 entreprises fictives, bloc de suivi, export et graphe opérationnels. Ce n'est pas zéro : conserve et étends. Test de registre officiel FR a trouvé trois SIREN, aucun contact sur cet échantillon. Visuel navigateur non vérifié (Playwright présent, téléchargement navigateur bloqué). Aucune garantie de tracking, vitesse UI ou branchement live.
 
## 10 régressions constatées (indépendantes, échecs V1)
Écrire pour chacune un test reproductible, vérifier sur V1 si accessible, corriger puis tester V2. Ne supprimer aucun test original pour obtenir du vert. Noms des fichiers indicatifs du ZIP d'origine, retrouver l'équivalent si changé.
- R01 `exchange.ts` : restaurer un ancien backup après suppression/opposition ressuscite le lead. Test : sauvegarde → suppression/opt-out → restore → aucune réapparition comme contactable. Tombstone durable et contrôle post-restore.
- R02 `queue.ts` : numéro non sourcé gagne +25 comme contact publié. Test : contact sans URL/provenance/état vérifiable ne reçoit aucun score contactable.
- R03 `queue.ts` : relance due contourne review_flag. Test : rejet/opposition/inconnu/review restent hors file même en retard.
- R04 : preuve manuelle « vérifiée » acceptée sans source. Test : refuser ou marquer inconnue; provenance obligatoire.
- R05 `registry.ts` : diffusion/opposition inconnue considérée éligible. Test : statut ambigu, masqué, cessation ou opposition ne passent jamais automatiquement contact/enrichissement.
- R06 `jobs.ts` : annuler une requête en cours puis réponse tardive remet done et écrit des lignes. Test : réponse injectée après cancel ne modifie ni statut terminal ni data.
- R07 : meta description HTML avec ordre des attributs inversé faussement absente. Test : parser standards/DOM robuste sur permutations de fixtures.
- R08 : export CSV réel contient des sociétés demo en .example. Test : base mixte demo/réel → aucun ID/donnée demo dans export réel.
- R09 : idée de contenu fuite d'un nom prospect malgré anonymized=true. Test : audience, titre, metadata, payload et texte ne contiennent ni PII ni identifiant client quand anonymisation activée; validation avant export.
- R10 : CLI `--confirmed false` truthy consigne appel. Test : parse bool strict, faux/absent ne crée aucun événement confirmé.

## Lacunes spécifiques additionnelles
- `src/app.ts` indicateurs Treg, Jev SEO et Monid non raccordés : pas seulement absence de clés. Implémenter les vrais adaptateurs, tests contractuels et écran de configuration. Basculer OFF si absent; pas de mock « connecté ».
- Recherche pagine après exclusions et remplit réellement la limite si résultats disponibles; audit failed ne devient pas done/exit 0. Distinction complete/partial/blocked/failed/cancelled.
- Obsidian allowlist vide interdit lecture (pas lecture totale), consentement présente tous les chemins (pas aperçu tronqué de 12), symlink/path escape, notes modifiées conflit et vrai graphe CRM/vault.
- T3 manifest générique ≠ bridge réel. Content Engine JSON export ≠ intégration complète. Analytics organique, AEO/GEO, ads et onboarding/livraison à achever.
- Document d'état référencé mais absent, pas de preuves navigateur, pas de manifeste de swarm. Exiger tous artefacts, non une promesse.
- Aucun test E2E navigateur prouvé lors du premier audit. Refaire sur un environnement où Chromium/Playwright est réellement disponible. L'absence de navigateur reste BLOQUÉ, non PASS.

Les tests d'audit sources déjà transmis séparément au propriétaire peuvent être fournis par lui à l'agent. Le présent document suffit pour recréer 10 tests indépendants sans accès privé.