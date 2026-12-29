# Post-mortem V1 (1/100 — JETÉE) : liste noire d'anti-patterns interdits
**INTERDICTION ABSOLUE DE REPRENDRE LE CODE V1.** La V1 (« Acquisition-OS-apercu.zip ») est notée **1/100** et jetée intégralement (backend, UI brute, architecture, tests). **Tout est recodé à 100 % de zéro en V2.** Ce document n'est PAS une base à patcher : c'est la **liste noire des défauts et raccourcis V1** que la V2 doit rendre impossibles dès la conception et verrouiller par des tests de non-régression écrits from scratch. (Seule la lib open source MIT `Agent Floor` est réutilisable en tant que dépendance tierce dans Immersion.)

## 10 anti-patterns V1 interdits (à verrouiller par tests neufs from scratch)
Écrire pour chacun un test automatisé indépendant sur la V2 neuve afin de prouver qu'aucun de ces bugs ne peut exister. Les noms de fichiers ci-dessous sont uniquement indicatifs de ce qui avait cassé en V1.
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