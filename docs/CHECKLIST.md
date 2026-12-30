# Contrôles
Reporte chaque point dans AVANCEMENT.md avec sa preuve. Ne coche rien par anticipation. Les numéros ne se suivent pas : les points supprimés ont été retirés.

## R — Erreurs à ne jamais laisser revenir
- [ ] R01 Restaurer backup antérieur après opt-out/suppression : aucun lead réactivé; tombstone durable.
- [ ] R02 Contact sans provenance : aucun bonus de contact publié.
- [ ] R03 Relance due + review/opposition : exclue de la file.
- [ ] R04 Preuve manuelle sans URL/source : impossible statut vérifié.
- [ ] R05 Registre diffusion/opposition inconnue/masquée/fermée : non éligible automatiquement.
- [ ] R06 Cancel avant réponse tardive : état terminal et DB inchangés.
- [ ] R07 HTML meta description attributs inversés : même résultat que ordre standard.
- [ ] R08 Export réel CSV/JSON ne contient aucun enregistrement demo.
- [ ] R09 Contenu anonymisé : nom, identifiants, metadata et texte prospect absents de l'export.
- [ ] R10 --confirmed false ou absent : aucun appel confirmé enregistré.

## F — Fondation / fiabilité
- [ ] F02 Installation vierge sans clé ni réseau après deps disponibles : init demo + serve + CLI démarrent.
- [ ] F04 UI et CLI lisent/écrivent la même couche métier (même receipt après action).
- [ ] F05 CLI : codes de sortie distincts et documentés pour échec, partiel, annulé et bloqué ; un audit échoué n'est jamais « terminé ».
- [ ] F06 Auth locale, bind loopback, contrôle Origin/Host/CSRF : requête étrangère rejetée.
- [ ] F07 Job paginé/checkpoint reprend après crash sans doublons.
- [ ] F08 Claim concurrent : un job/effet par idempotency key.
- [ ] F12 Approbation modifiée/périmètre ou version changé : invalidée; action inconnue rejetée.
- [ ] F13 Backup puis replay restore conserve suppression et exclusions, événements et timestamps.
- [ ] F14 Keychain/secret store : clé non présente dans logs, URL, stockage web/exports/git.
- [ ] F15 URLs SSRF, DNS privé/redirect metadata/dns rebinding : refus avant requête.
- [ ] F16 Page hostile (script/prompt injection), XSS/shell/CSV formula : neutralisation, aucune action.
- [ ] F17 Retention/suppression/export : suppression autorisée et ledger minimal opposition persistent.
- [ ] F18 Dataset demo/réel strictement isolé de l'agrégat, pas de faux portefeuille réel.
- [ ] F19 Ouverture au démarrage activable et désactivable sur Mac et Windows, arrêt propre, désinstallation propre. Ce qui demande un vrai Mac est testé en simulé et noté dans BRANCHER.md.
- [ ] F20 Aucun achat/service payant/autosend/publish ou modification de compte lors des tests.

## A — Acquisition & audit
- [ ] A01 Registre français : SIREN, activité, source, date et identité exactes, sur réponses simulées puis sur un petit lot public réel.
- [ ] A02 Filtre activité/NAF, commune/rayon/département, niche/taille configurable : résultat cohérent et paramètres conservés; replay same garage 45.20A (NAF 2008), dual-code, 95.31G (NAF 2025), préserver vintage et SIRET, partial/unknown si filtre non établi.
- [ ] A03 Pagination après exclusions : remplit limite disponible, indique partiel si nécessaire.
- [ ] A04 Import CSV et JSON répété ainsi que trois réponses NAF 2008/dual/2025 A02 : dédup SIREN, mêmes IDs, historique CRM et preuve SIRET préservés.
- [ ] A05 Homonymes et multiples établissements : ne pas fusionner à tort.
- [ ] A06 Site officiel : concordance et preuve; tiers/homonyme/inconnu explicites.
- [ ] A07 Nom, site, contact pro, source/fraîcheur par champ; CA documenté exercice ou null.
- [ ] A08 Contact privé/inféré/opposé/masqué : jamais enrichi ni contactable.
- [ ] A09 Score explicable : les composantes montrent preuves, fraîcheur et incertitude.
- [ ] A10 Sélection d'un dossier → audit asynchrone, preuve stockée et statut correct.
- [ ] A11 Sélection d'un lot configurable → un rapport par entreprise, annulation et partial visibles.
- [ ] A12 Audit HTML titres/meta/schema/liens/CTA/formulaire : DOM/source, pas regex seule.
- [ ] A13 Audit mobile navigateur réel 390px : capture horodatée, finding cliquable.
- [ ] A14 Audit desktop/perf : métriques lab vs terrain distinctes; timeout/bloqué = inconnu.
- [ ] A15 SEO local : requête/zone/date/device, résultat & limites, pas de rang universel.
- [ ] A16 AEO/GEO : question exacte/moteur/locale/time/citation, aucun résultat fabriqué.
- [ ] A17 Public ads/avis/visibilité : source/coverage, absence non assimilée à absence business.
- [ ] A18 Audit interne : manque de widget → question métier, jamais besoin/logiciel déduit.
- [ ] A19 Rapport trois priorités : preuve → question → hypothèse → offre (sites, SaaS métier, auto, IA, marketing/hybride) sans ROI inventé.
- [ ] A20 Teaser/rapport export HTML imprimable + JSON, preuve, relecture avant éventuel partage.
- [ ] A21 10 PME fictives, puis au moins 10 PME réelles en lecture publique gratuite : champs inconnus marqués, aucun contact.

## P — Connecteurs (fonctionnels hors clés via replay, live séparé)
- [ ] P01 Réglages état, capability, clé sécurisée, dernière vérification, quota/cost, test/déconnexion.
- [ ] P02 Registre public : succès, limite atteinte, réseau coupé et réponse inconnue, en simulé, puis lecture réelle gratuite.
- [ ] P03 Treg : véritable client selon API/CLI, requête lookup free + parse preuve; disabled sans clé.
- [ ] P04 Treg : suffixe free/limite budget vérifié, réservation atomique en concurrence, aucun BYOK fallback paid; refus sinon.
- [ ] P05 Jev/TypeSafe : classe des faits, score expliqué, abstention possible et coût affiché ; aucun faux score.
- [ ] P06 Jev SEO : vrai CLI/API et audit.json parsé, evidence mapping, mode paid explicit.
- [ ] P07 Search/SEO providers autorisés : quote, cache, SERP/AEO data provenance; aucun paid fallback.
- [ ] P08 Monid/FreeAPI : vrai endpoint + replay Reddit.
- [ ] P09 Monid/FreeAPI : vrai endpoint + replay TikTok, unsupported si docs ne le proposent pas.
- [ ] P10 Monid/FreeAPI : quota partagé/cost/cancel/cache, no data fallback.
- [ ] P11 Compte Meta : connexion en lecture seule ; droit refusé = non connecté.
- [ ] P12 Meta Instagram media insights : mapping supported metrics et périodes, null unsupported.
- [ ] P14 Compte TikTok : liste des vidéos, mesures publiques et privées séparées, publication seulement après un clic de Monsef, jamais en démo.
- [ ] P16 Gmail draft réel (endpoint mock contract test; pas send), compte absent = local.
- [ ] P19 Pour chaque connexion, toute la suite de tests de PROVIDERS.md passe.
- [ ] P20 Coûts estimés/réels par run et session, quote et consentement avant paid; dry-run 0.
- [ ] P21 Chaque connexion : vérifiée en réel, ou notée « testée en simulé » avec l'étape exacte à faire dans BRANCHER.md.
- [ ] P23 Monid/FreeAPI : vrai endpoint + replay YouTube, unsupported si docs ne le proposent pas.
- [ ] P26 Test connexion sans autorisation : aucun appel facturable même si provider configuré.
- [ ] P27 L'interface distingue « non connecté », « clé enregistrée » et « vérifié en réel » ; aucun résultat simulé n'est présenté comme réel.

## S — Vente / CRM
- [ ] S01 Mode liste/kanban, recherche et filtres enregistrés persistent.
- [ ] S02 Statut inconnu vs jamais contacté connu; pas de contacté faux.
- [ ] S03 Bloc de calls : dossier + numéro publié + preuve + opener prêt.
- [ ] S04 Copier/appeler ouvre canal sur geste humain explicite; pas de dial auto.
- [ ] S05 Script de découverte et objections adaptés aux faits du dossier, modifiables.
- [ ] S06 4 appels fictifs : issues différentes et événements datés confirmés, next lead.
- [ ] S07 Relance due, date et source du dernier échange visibles; refus stop.
- [ ] S08 Refus/rejet/opposition bloque DM/email/call et toute relance après restauration.
- [ ] S09 Cold DM brouillon + copie manuelle + ouvre profil, pas d'auto envoi.
- [ ] S10 Cold email brouillon versionné, pas d'envoi ni de faux nom, sans compte mail.
- [ ] S11 Follow-up selon vrai échange; revue et réponse pertinente, aucun contact imaginaire.
- [ ] S12 RDV local et export ICS, calendrier externe seulement autorisé.
- [ ] S13 Proposition : scope, options, hypothèses prix/coût/marge, preuve et limites, version.
- [ ] S14 RDV→proposition→négociation→gagné/perdu : historique, raison, vraie validation humaine.
- [ ] S15 Gagné uniquement preuve signature validée, montant saisi et confirmé.
- [ ] S16 Dashboard formule SQL : signé, MRR, facturé et encaissé séparés; demo exclue.
- [ ] S17 Reprise après reload, retour au même dossier/action et draft sans perte.

## C — Contenu et mesure
- [ ] C01 Observation publique source/date anonymisée nourrit backlog, pas nom client.
- [ ] C02 Idée → audience/angle → Triple Hook visuel/texte/parlé → script 30–45 s + CTA.
- [ ] C03 Draft post LinkedIn/X, captions IG/TikTok, versions et revue.
- [ ] C04 Content Engine/Shorts Factory : vrai contrat CLI/manifest, job + reçu et résultat sur fixture.
- [ ] C05 Asset/preview média, état production/erreur et export utilisable (pas faux « publié »).
- [ ] C06 Calendrier idée/brief/script/production/revue/prêt/publication confirmée.
- [ ] C07 Public observation concurrence ≠ private owned analytics; null unknown.
- [ ] C08 Post organique per media metrics, date/source/denom, CTR/watchtime si disponible.
- [ ] C09 UTM/content ID → CRM lead/RDV attribution seulement observée; inconnu sinon.
- [ ] C11 Outlier format/hook → proposition de test, source et métrique (pas causalité inventée).
- [ ] C12 Learning loop : règle candidate versionnée, approval, validation/rollback; pas d'auto-édit skill.
- [ ] C13 Aucune publication ou message en démo; confidentialité des clients validée.

## L — Livraison / finance / rétention
- [ ] L01 Gagné confirmé déclenche onboarding une fois; perdu/refus jamais.
- [ ] L02 Questionnaire scope/access invitation/livrables, aucune clé mot de passe dans notes.
- [ ] L03 Dossier projet versionné + décision + critères de recette, persistance.
- [ ] L07 Aperçu de site et remarques reliés à la bonne version du livrable.
- [ ] L08 Livraison et mise en prod seulement accord humain et preuve.
- [ ] L09 Facture/échéance/montant/encaissement séparés; aucun paiement réel automatique.
- [ ] L10 Support/maintenance, suivi satisfaction et renouvellement, feedback réel.
- [ ] L11 Upsell/referral suggérés selon preuve et permission, jamais envoyés automatiquement.
- [ ] L12 Client fictif complet : appel, setting, préparation, rendez-vous, proposition, signature, paiement, accueil 72 h, production, livrable validé, lancement, rapport du lundi, J30, J45, J75, J85, fin des 90 jours. Vérifier aussi absent, refus, impayé, livrable refusé, sortie et reprise après arrêt.

## U — Écrans et confort
- [ ] U01 5 espaces principaux et sous-onglets, une seule action principale à l'ouverture.
- [ ] U02 1+2 tâches prioritaires et éligibilité urgence livraison, cause affichée, pas de faux score.
- [ ] U03 Chrono 25 min ajustable + pause/reprise et temps réel non invasif.
- [ ] U04 Première action prête en <30s (mesurer) ; résultat note <5s (mesurer), resume ≤2 clics.
- [ ] U05 Rappels datés configurables, pause et batch, 48h sans action vraie, pas d'interruption forcée.
- [ ] U06 Fiche call : preuve, script, objection, notes sans changement d'onglet.
- [ ] U07 Etat vide/offline/partial/quota/failed/waiting/stale/demo/conflict visuellement distinct.
- [ ] U08 1440px et 390px, clavier focus/tab, réduction motion, contrastes et label textuels.
- [ ] U09 Cmd+K, filtres, panneaux resize/collapse et Back/reload restaurent état.
- [ ] U10 Preview locale autorisée desktop/mobile; fullscreen et retour conserve dossier.
- [ ] U11 Preview externe interdite CSP ouvre onglet; pas bypass, iframe isolée.
- [ ] U12 Une remarque faite sur l'aperçu est enregistrée sur la bonne version du livrable.
- [ ] U13 Interface revue par un agent qui ne l'a pas codée, captures avant et après.
- [ ] U23 Démo locale browser/Playwright réel, trace/captures, étapes clavier et retour après interruption.
- [ ] U30 Design moderne et cohérent sur tous les écrans, sombre par défaut et clair en un clic, raccourcis sans conflit, touches 1 à 8 inactives dans un champ de texte, contrastes WCAG AA.
- [ ] U31 Tous les écrans contrôlés avec Playwright (1440 sombre et clair, 390 mobile), captures livrées, défauts corrigés puis recontrôlés.

## Q — recherche, livraison, audit
- [ ] Q04 Chaque composant ou extrait repris : licence lue, source notée, aucun code à licence ambiguë.
- [ ] Q07 Tous les tests lancés, commandes et résultats notés, aucun test ignoré.
- [ ] Q08 E2E navigateur sur entrypoint réellement utilisé, traces/captures, aucun PASS sans browser.

## D — Données existantes et parcours complet
- [ ] D01 Les données de la version livrée le 29 décembre s'ouvrent encore, avec une sauvegarde faite avant la mise à jour.
- [ ] D02 Chaque case, message, règle et checklist de process-agence.md a sa réponse dans l'outil, avec sa preuve.
- [ ] D03 Tous les modèles de messages existent, sont modifiables et bloquent l'envoi si une variable manque.
- [ ] D04 Cadences du process : bonne heure, arrêt après réponse, refus, STOP ou mot-clé reçu, limites légales respectées.
- [ ] D05 Seul, Monsef peut tenir les trois rôles sans message incohérent.
- [ ] D06 Toute action de l'interface existe en ligne de commande avec `--json`, sauf l'accord donné par Monsef.
- [ ] D07 Un parcours complet fait par la ligne de commande est visible dans l'interface.
- [ ] D08 Le zip fonctionne après extraction sur Windows ; `start.command` a des fins de ligne Mac et le droit d'exécution.
- [ ] D09 Chaque dossier actif a une prochaine action datée, chaque dossier clos a une raison.
