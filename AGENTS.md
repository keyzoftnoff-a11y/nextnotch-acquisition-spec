# Mandat de construction — Acquisition OS NextNotch

Contexte : projet proposé dans la communauté de Nicola Trying. Le brief est partagé pour permettre à un agent de développement de livrer un outil concret pour un membre de la communauté ; il ne prétend pas être un produit officiel ou approuvé par Nicola Trying.

Ce dépôt est un brief autonome. Lis README.md puis chaque fichier indiqué avant de concevoir. Si tu as de la capacité de calcul, investis-la dans la vérification, l'intégration et les tests, pas dans la génération de dizaines d'écrans ou d'agents non utilisés. Ton objectif n'est pas le maximum de fonctionnalités mais le minimum d'effort pour faire de vraies actions commerciales.

## Étape 1 — lire et arbitrer
Clone les sources publiques pertinentes de docs/SOURCES.md dans un répertoire temporaire, épingle les commits, lis leurs README, SKILL.md, références et scripts pertinents EN ENTIER (pas uniquement description et étoiles). Inspecte le vrai code, les schémas, UI et tests de LeadFactory OS, Jev SEO et intégrations. Ne charge pas chaque dépôt intégral dans le même contexte. ## Orchestration de construction — swarm obligatoire si disponible
Utilise Claude Opus 5.6 si réellement disponible dans le harness de construction ; haut effort pour architecture/intégration/revue, effort adapté (moyen ou faible) pour tâches bornées. Ne prétends pas utiliser un modèle ou un effort indisponible : note le choix réel. Mobilise **au moins 10 agents spécialisés distincts**, autant simultanément que le harness le permet, et passe à 15–20 (ou davantage si des lots indépendants l'exigent). Répartis les travaux en vagues si les slots sont limités. Aucun agent pour faire du nombre : chaque rôle a un contrat, des fichiers/projets assignés, des preuves et un résultat attendu.
1. Audit logiciel LeadFactory OS / CRM.
2. Audit Hippo, personnalité, scripts commerciaux, relance et offre.
3. Sources/registre français et qualification.
4. Treg, Jev, recherche, quotas et coûts.
5. Audit web, SEO/AEO/GEO, marketing et ads.
6. Content Engine, Monid, veille sociale et organique.
7. Architecture données/CLI/jobs et intégration T3.
8. Obsidian, graphe et échanges avec le second cerveau.
9. Design produit, ergonomie et anti-friction (le bureau virtuel doit réutiliser un projet public existant, pas être recodé) : un spécialiste dédié au Brain Galaxy, recherche visuelle et prototype de graphe interactif. Il consulte le vrai skill Impeccable (ou un meilleur outil argumenté) et fait relire le rendu par un agent de design indépendant. Voir DESIGN.md.
10. Sécurité, permissions, licences, conformité et tests de contrats.
Puis lance les agents de construction sur les lots disjoints et au moins un auditeur final indépendant. Le coordinateur arbitre, fige les interfaces entre lots et intègre les livrables. Chaque agent lit intégralement les fichiers pertinents, cite chemins et commits, et rend un rapport compact avec preuves. Planifie les dépendances avant les modifications; partage les artefacts versionnés/contrats, jamais les secrets. Si 20 agents apportent un avantage réel, swarm de 20. Si le harness n'offre pas autant de sous-agents, lance le maximum supporté et réalise séquentiellement les rôles restants en signalant la limite; n'invente aucune exécution. N'exécute pas de scripts tiers avant revue. Revue des licences avant réutilisation [voir SOURCES].
Produit un dossier RESEARCH/ avec un inventaire de capacités et décisions : déjà couvert, meilleur ailleurs, complément, doublon, conflit, rejet. Pour chaque : source fichier+commit, détail exact utile, où il s'intègre, raison. Ne généralise pas les chiffres marketing des auteurs.
- LeadFactory OS : base logicielle et acquisition, agency-kit ; ne copie pas une suite entière si un module suffit.
- Hippo : follow-up-master, offer-master/honesty-check, insta-audit, HOCS, acquisition/sales playbooks et conseillers sourcés. Transformer les bons principes en règles de workflow et critères testables, pas du roleplay, des centaines de fiches ou des agents permanents.
- Treg, Jev SEO, Jev, Tavily, Monid : fournisseurs et outils, pas nécessairement le coeur. Ne réécris pas leurs APIs, sélectionne et raccorde. Si un adaptateur est inutile localement, garde la capacité facultative.
- Content Engine/Shorts Factory : contrat d'échange et preuve de boucle de contenu; le produit ne refait pas un studio de montage, il lui livre les bons briefs.
- Existing orchestration : T3 et un second cerveau Obsidian sont déjà en place. Ne réécris jamais leurs fichiers ni ne demande leurs accès pour développer la démo : intégration via CLI/manifest JSON, files/jobs resumables, portes d'approbation et adaptateurs autonomes.

## Étape 2 — concevoir et livrer
Initialise un projet distinct. Priorise le scénario d'aujourd'hui (de l'ouverture à la vraie action), puis construis un logiciel réellement fonctionnel, frontend + backend local + CLI + tests. Rends la recherche et la qualification asynchrones, mais jamais un bouton « appeler » derrière dix écrans. Ne fais pas de faux CTA, faux intégration fournisseur, données ou chiffres inventés.

Favorise un mode guidé pour la personne qui procrastine (un prospect, une question, une action suivante, raccourcis et suggestions au bon moment), mais laisse la navigation libre et n'impose pas de friction artificielle. En plus du brief, propose des améliorations originales mesurables : bloc court, auto-remplissage des drafts sur preuves, reprise à l'endroit exact après interruption, suivi des tâches ouvertes, détection des doublons, notes très rapides, rappel daté et revue de fin de bloc. Ne crée ni notifications incessantes, ni culpabilisation, ni gamification vide.

## Étape 3 — validation indépendante
Un autre contexte vérifie les sources, contrats, sécurité, invariants et le produit : exécuter le scénario de docs/ACCEPTANCE.md dans un vrai navigateur, y compris les états d'erreur, local/demo et clavier. Comparer les capacités et la friction à LeadFactory OS et Agency B2B OS : ce qu'on a réellement prouvé, ce qui n'est pas testé, ce qui est couvert autrement. Pas de « meilleur OS du monde » tant que le benchmark ne le démontre pas. Corriger les défauts avant de remettre.
Livrer le code dans un dépôt distinct et un guide de démarrage. Aucun accès à des clients, credentials, comptes privés ou API payantes n'est nécessaire pour coder/tester. Aucun contact externe, publication, dépense ou accès aux systèmes du fondateur par défaut.

## Dernière consigne : intégration, pas réinvention
Le bureau virtuel 3D est une fonctionnalité d'intégration : lis [AGENT-OFFICE.md](docs/AGENT-OFFICE.md), choisis une base publique existante, réutilise/lance/embarque son rendu et raccorde les événements. Il est interdit de recoder un moteur 3D, un jeu, des avatars, des shaders ou un bureau complet pour le principe ; seules adaptation de données et intégration strictement nécessaires sont justifiées. Investis l'essentiel des efforts dans l'OS commercial, ses vrais parcours et les tests E2E. Hypo et Gauthier sont les deux références prioritaires à étudier en profondeur, mais aucune préférence ne dispense de comparer les règles, preuves et résultat. Vérifie les meilleurs outils de prospection B2B France, pas les stars seulement. La recette de validation est dans ACCEPTANCE.md ; aucun mock non déclaré ne compte comme une intégration réelle.
