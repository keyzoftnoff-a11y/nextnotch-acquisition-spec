# Checklist atomique V2 (190 assertions)
**Ne coche rien par anticipation.** Cette liste principale est complétée par [PROVIDER-CHECKS.md](PROVIDER-CHECKS.md), les 256 sous-tests fournisseurs. [CHECKLIST-MANIFEST.json](CHECKLIST-MANIFEST.json) est le registre machine à parser par script de couverture, pas à précharger dans le contexte des agents. Chaque ligne est un identifiant stable avec une assertion observable; produire RELEASE/VERIFICATION.md avec une ligne par ID (y compris les BLOQUÉ). Statuts PASS / FAIL / BLOQUÉ / NON VÉRIFIÉ / N/A (seulement option explicitement facultative et justification). Exécution réelle, référence test et artefact/trace + commit exact. Mock/fixture = preuve du contrat, pas du live. Tous les connecteurs obligatoires ont du code et des tests contractuels même sans clés. Les sous-tests des cases regroupant des variantes doivent être énumérés dans la preuve et tous passer. Voir ACCEPTANCE.md pour la boucle de correction.
 
Gates par défaut `portable`. Exceptions :
- `optional-contract` : P13, P15, P17, P18, P22, P24, P25, U15.
- `portable+live-conditional` : F19, A01, A21, P02, P21, B01, B04, B18, B19, U19, U20, U28. Le contrat doit passer, le live est consigné séparément.

## R — Régressions V1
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
- [ ] F01 Suite de tests socle V2 écrite from scratch (couvrant toutes les capacités de base sans réutiliser le code V1) passe à 100 %.
- [ ] F02 Installation vierge sans clé ni réseau après deps disponibles : init demo + serve + CLI démarrent.
- [ ] F03 Migration d'une base V1 fixture vers schema V2 conserve historique/IDs; rollback/backups contrôlés.
- [ ] F04 UI et CLI lisent/écrivent la même couche métier (même receipt après action).
- [ ] F05 CLI codes sortie failed/partial/cancel/blocked nonzero documentés; audit failed n'est jamais done.
- [ ] F06 Auth locale, bind loopback, contrôle Origin/Host/CSRF : requête étrangère rejetée.
- [ ] F07 Job paginé/checkpoint reprend après crash sans doublons.
- [ ] F08 Claim concurrent : un job/effet par idempotency key.
- [ ] F09 Deux échecs même étape : stop et escalade avec diagnostic.
- [ ] F10 Version workflow : run en cours conserve révision; nouveau run utilise nouvelle révision.
- [ ] F11 Rollback crée version historisée, sans effacer décisions et run actif.
- [ ] F12 Approbation modifiée/périmètre ou version changé : invalidée; action inconnue rejetée.
- [ ] F13 Backup puis replay restore conserve suppression et exclusions, événements et timestamps.
- [ ] F14 Keychain/secret store : clé non présente dans logs, URL, stockage web/exports/git.
- [ ] F15 URLs SSRF, DNS privé/redirect metadata/dns rebinding : refus avant requête.
- [ ] F16 Page hostile (script/prompt injection), XSS/shell/CSV formula : neutralisation, aucune action.
- [ ] F17 Retention/suppression/export : suppression autorisée et ledger minimal opposition persistent.
- [ ] F18 Dataset demo/réel strictement isolé de l'agrégat, pas de faux portefeuille réel.
- [ ] F19 Dossier d'installation/désinstallation Mac service utilisateur, démarre au login si choisi, arrêt propre; smoke CLI hors Mac et état réel honnête.
- [ ] F20 Aucun achat/service payant/autosend/publish ou modification de compte lors des tests.

## A — Acquisition & audit
- [ ] A01 Registre FR : contrat portable sur fixture (SIREN, activité, source, date et identité exacte), puis petit lot public réel autorisé en live conditionnel (BLOQUÉ si réseau inaccessible, commande de reprise).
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
- [ ] A21 Contrat portable sur 10 PME FR fictives, champs inconnus marqués et revue indépendante, aucun contact. Live conditionnel sur au moins 10 PME FR en lecture publique gratuite limitée, mêmes contrôles, BLOQUÉ si réseau inaccessible avec commande de reprise.

## P — Connecteurs (fonctionnels hors clés via replay, live séparé)
- [ ] P01 Réglages état, capability, clé sécurisée, dernière vérification, quota/cost, test/déconnexion.
- [ ] P02 Registre public : contrat portable de succès, 429, timeout et unknown. Live gratuit conditionnel selon A01/A21, BLOQUÉ si réseau inaccessible avec commande de reprise.
- [ ] P03 Treg : véritable client selon API/CLI, requête lookup free + parse preuve; disabled sans clé.
- [ ] P04 Treg : suffixe free/limite budget vérifié, réservation atomique en concurrence, aucun BYOK fallback paid; refus sinon.
- [ ] P05 Jev/TypeSafe : classify sur facts, typed choice/score/abstention et coût; no fake score.
- [ ] P06 Jev SEO : vrai CLI/API et audit.json parsé, evidence mapping, mode paid explicit.
- [ ] P07 Search/SEO providers autorisés : quote, cache, SERP/AEO data provenance; aucun paid fallback.
- [ ] P08 Monid/FreeAPI : vrai endpoint + replay Reddit.
- [ ] P09 Monid/FreeAPI : vrai endpoint + replay TikTok, unsupported si docs ne le proposent pas.
- [ ] P10 Monid/FreeAPI : quota partagé/cost/cancel/cache, no data fallback.
- [ ] P11 Meta owned OAuth read-only, scope refusé non connecté.
- [ ] P12 Meta Instagram media insights : mapping supported metrics et périodes, null unsupported.
- [ ] P13 Meta Ads Insights uniquement (optional-contract), lecture seule sans mutation de campagne. Meta Ad Library est vérifiée séparément par les contrats obligatoires PC-ADLIB.
- [ ] P14 TikTok propre compte : endpoint video list + scope et metrics publiques/privées distinctes + option Content Posting API sur clic de validation humaine T3 (jamais auto ni en démo).
- [ ] P15 GA4 read-only adaptateur et erreur scope/test fixture.
- [ ] P16 Gmail draft réel (endpoint mock contract test; pas send), compte absent = local.
- [ ] P17 Graph draft réel (endpoint mock contract test; pas Mail.Send), compte absent = local.
- [ ] P18 SMTP/IMAP opt-in : validation DNS, caps, aucun envoi auto et suppression refus.
- [ ] P19 Pour chaque adaptateur, toutes lignes applicables de PROVIDER-CHECKS.md vérifiées (aucun mocked READY).
- [ ] P20 Coûts estimés/réels par run et session, quote et consentement avant paid; dry-run 0.
- [ ] P21 Test de connexion live autorisé ou explicitement NON VÉRIFIÉ + commande exacte à faire chez utilisateur.

- [ ] P22 Google Ads option : accès reporting autorisé, read-only et jamais de mutation (N/A si option non retenue).

- [ ] P23 Monid/FreeAPI : vrai endpoint + replay YouTube, unsupported si docs ne le proposent pas.
- [ ] P24 Search Console read-only adaptateur + erreur scope/test fixture.
- [ ] P25 Business Profile read-only adaptateur + erreur scope/test fixture.
- [ ] P26 Test connexion sans autorisation : aucun appel facturable même si provider configuré.
- [ ] P27 Interface distingue pour chaque fournisseur contrat PASS/config état/live vérifié, aucune preuve simulée affichée live.

## S — Vente / CRM
- [ ] S01 Mode liste/kanban, recherche et filtres enregistrés persistent.
- [ ] S02 Statut inconnu vs jamais contacté connu; pas de contacté faux.
- [ ] S03 Bloc de calls : dossier + numéro publié + preuve + opener prêt.
- [ ] S04 Copier/appeler ouvre canal sur geste humain explicite; pas de dial auto.
- [ ] S05 Script découverte et objections personnalisés aux faits et aux skills disponibles.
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
- [ ] S18 Export rapport/script/dossier et handoff à ORCH Acquisition avec receipt.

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
- [ ] C10 Ads spend/ROAS seulement compte/attribution autorisés; campagne PAUSED.
- [ ] C11 Outlier format/hook → proposition de test, source et métrique (pas causalité inventée).
- [ ] C12 Learning loop : règle candidate versionnée, approval, validation/rollback; pas d'auto-édit skill.
- [ ] C13 Aucune publication ou message en démo; confidentialité des clients validée.

## L — Livraison / finance / rétention
- [ ] L01 Gagné confirmé déclenche onboarding une fois; perdu/refus jamais.
- [ ] L02 Questionnaire scope/access invitation/livrables, aucune clé mot de passe dans notes.
- [ ] L03 Dossier projet versionné + décision + critères de recette, persistance.
- [ ] L04 Handoff exact ORCH Design ou Livraison/Dev : mission, refs et receipt; pas de CEO automatique.
- [ ] L05 Job T3 ack/running/failed/complete distincts; resultat et artifacts vérifiés.
- [ ] L06 Recette indépendante alignée version/commit; correction invalide ancien GO.
- [ ] L07 Preview Studio et observations reliées à la bonne révision.
- [ ] L08 Livraison et mise en prod seulement accord humain et preuve.
- [ ] L09 Facture/échéance/montant/encaissement séparés; aucun paiement réel automatique.
- [ ] L10 Support/maintenance, suivi satisfaction et renouvellement, feedback réel.
- [ ] L11 Upsell/referral suggérés selon preuve et permission, jamais envoyés automatiquement.
- [ ] L12 E2E fictif qualification → appel → setting et pré-RDV anti no-show → R1 → suivi post-RDV → proposition → signature → onboarding 72h → production/T3/Preview → QA → livraison → rapport du lundi → bilans J30/J45/J75 → fin de cycle à 90 jours → facture → paiement/support. Vérifier aussi échec, relance et reprise.

## B — Brain/T3 : contrats et synchronisation
- [ ] B01 Inventaire capacités, paths autorisés localement, CEO/3 ORCH/Dev IDs; aucun privé dans artefact public.
- [ ] B02 Bridge OFF par défaut, manual et auto interne T1-T2 opt-in; T3 approval séparée.
- [ ] B03 Mock harness indépendant parle le vrai protocole supporté, CLI/JSON schema validé.
- [ ] B04 Live T3 smoke T1 sur fixture quand autorisé, sinon NON VÉRIFIÉ avec procédure Mac.
- [ ] B05 Route acquisition/design/delivery/Dev exacts, skill allowlist; pas de second harness/CEO.
- [ ] B06 ACK != done, run_id/thread link et résultat vrai; retransmission idempotente et cancel.
- [ ] B07 États d'agents à partir events autorisés, stale/unknown, pas transcript/secret.
- [ ] B08 Lecture Brain scope vide = accès zéro; liste de tous chemins avant approval.
- [ ] B09 Path traversal/symlink/secret/raw/private excluded; aucune exécution note.
- [ ] B10 Vault Markdown fixture frontmatter/id/wikilinks réels, lecture CLI brief/search/pulse.
- [ ] B11 Une action confirmée crée événement DB et projection compacte note canonique/cadence après accord.
- [ ] B12 Projection hash conflict préserve édition humaine, pas de doublon ni note raw écrasée.
- [ ] B13 Lint notes/links/status/max longueur; rollback et receipt si fail.
- [ ] B14 Relecture pulse après action reflète vraie cadence, aucun chiffre inventé.
- [ ] B15 Import 4 briefs/artefacts Friday id date+routine+sha : dédup, statut contact réel.
- [ ] B16 OS renvoie receipt/résultats via flux privé autorisé, aucun push main Brain ni crons dupliqués.
- [ ] B17 Boucle apprentissage /done et 3–5 faits, human approval/version/rollback, aucune pollution.
- [ ] B18 E2E OS→T3→Brain→OS/Friday sur fixture, restart, duplicate, permission, failure et recovery.
- [ ] B19 Documentation du branchement local et doctor : liste résultat vérifié, non vérifié, chemin de résolution.

- [ ] B20 Skills locaux utiles inventoriés, mapping/fixture et chargement ciblé; Apex uniquement si pertinent.
- [ ] B21 Composeur contextuel : ouvre ou sollicite le thread prévu, montre job/receipt, sans nouveau harness ni appel LLM automatique.

- [ ] B22 Crash entre event DB/outbox et écriture note : reprise conserve événement sans doublon.
- [ ] B23 Crash après note avant receipt : reconciliation par hash/id, aucune double écriture.
- [ ] B24 Conflit writer concurrent : pending/conflict visible, pas de false sync.

## U — UX, Mac et immersion
- [ ] U01 5 espaces principaux et sous-onglets secondaires, une CTA dominante à l'ouverture.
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
- [ ] U12 Preview note/correction au bon thread révisé avec receipt.
- [ ] U13 Design original futuriste contrôlé, Impeccable ciblé produit, reviewer indépendant et captures avant/après.
- [ ] U14 Brain mode demo 100+ nodes/links et connecté fixture réel, modes distincts.
- [ ] U15 4 layouts réels + couleurs, même données/edges, prefs persistantes/zoom/inspect/filtres.
- [ ] U16 Agent Floor réutilisé/licence, 10/20 agents test event stream start/working/wait/done/failed/cancel/reconnect.
- [ ] U17 Immersion seulement à la demande : arrêt render boucle/worker/3D en mode Focus.
- [ ] U18 Liste fallback accessible, reduced motion, vrai état stale/inactif, pas de faux agent.
- [ ] U19 Push-to-talk local option, transcript modifiable, pas écoute continue.
- [ ] U20 TTS local lit template/SQL résultat avec 0 appels Claude/Codex; absence voix = texte.
- [ ] U21 Voice intent déterministe ouvre dossier/brief, note appel prévisualisée puis confirmation.
- [ ] U22 Voix ne peut contourner T3 approval ni lancer dépense/action irréversible; route LLM seulement tâche sémantique voulue.
- [ ] U23 Démo locale browser/Playwright réel, trace/captures, étapes clavier et retour après interruption.
- [ ] U24 Mesurer cold/warm startup, RSS/CPU idle et p95 queue+fiches (100/1k/10k), 100/1k graph; comparer V1 si disponible.
- [ ] U25 Aucune migration lourde sans mesure, service local/onglet navigateur fonctionnels, PWA facultative.
- [ ] U26 Vérification indépendante du temps avant première action, erreurs et friction vs bases V1/alternatives sur cas communs.

- [ ] U27 Quitter immersion stoppe réellement render loop/worker 3D; mesure CPU/RSS idle documentée.
- [ ] U28 Smoke TTS/STT local Mac ou fixture contract; compter egress et appels LLM nuls pour commande déterministe; live Mac non vérifié si inaccessible.
- [ ] U29 Stack frontend moderne (React + TypeScript + Vite + Tailwind + composants accessibles Radix/shadcn, TanStack Table, cmdk, Lucide) compilée en `ui-dist/` servie par le backend local ; zéro survivance du CSS brut V1 (`#0f766e` / DOM vanilla manuel).
- [ ] U30 Design moderne, cohérent et anti-friction sur tous les écrans (Geist/Geist Mono locales, dark par défaut + light toggle, sous-onglets guidés, raccourcis non-conflictuels `Alt+1..5`/`G+lettre`/`⌘K`, touches cold call `1`–`8` désactivées dans les champs texte, contrastes WCAG AA, zéro CSS brut V1).
- [ ] U31 Vérification visuelle Playwright indépendante des écrans clés (desktop 1440 dark + light, mobile 390) avec captures PNG livrées dans `RELEASE/screenshots/` et correction ciblée de tout défaut visuel/UX majeur.
- [ ] U32 Mode faible RAM vérifié : utilisable en 1 onglet `localhost`/PWA sans Electron ; 3D totalement démontée hors onglet Immersion (coquille Tauri v2 Rust optionnelle hors gate portable).

## Q — recherche, livraison, audit
- [ ] Q01 LeadFactory + Gauthier agency kit : vrais fichiers/commit/licence, décisions par capacité.
- [ ] Q02 Hippo HOCS/acquisition/relance/retention : vrais docs et verdict par règle.
- [ ] Q03 Recouper les favoris et abonnements publics pertinents de gquthier et hippovlt uniquement, sans classement par étoiles ni audit d’autres OS.
- [ ] Q04 Chaque import/extrait : licence par dossier, preuve source et décision, aucun code à licence ambiguë.
- [ ] Q05 Rapports RESEARCH, contrats, docs d'installation et exemple config sans clé existent.
- [ ] Q06 Manifeste du swarm réel : ≥10 rôles effectifs ou limitation documentée, dépendances/owners/effort/runs/preuves.
- [ ] Q07 Tous tests unit/intégration et E2E fixtures lancés, commandes/code exit, pas de skip critique non déclaré.
- [ ] Q08 E2E navigateur sur entrypoint réellement utilisé, traces/captures, aucun PASS sans browser.
- [ ] Q09 Comparatif même cas/mesures/coût/coverage, hypothèses distinctes de fait; pas « meilleur mondial ».
- [ ] Q10 Auditeur indépendant a vérifié chaque ID de CHECKLIST.md et PROVIDER-CHECKS.md sur la révision exacte, evidence/test/result et statut.
- [ ] Q11 Chaque FAIL a owner, correction et nouveau test indépendant + suite transversale.
- [ ] Q12 PORTABLE-READY et COMMISSIONED-MAC gates distincts selon ACCEPTANCE; aucune fausse connexion ni contrat requis absent.
- [ ] Q13 Release archive/source distinct, README install/demo/doctor, migration et backup, known limits et ETAT complet.