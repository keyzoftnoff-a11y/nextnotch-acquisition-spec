# Mandat de construction — Acquisition OS NextNotch

Ce dépôt est un brief autonome. Lis README.md puis chaque fichier indiqué avant de concevoir. Si tu as de la capacité de calcul, investis-la dans la vérification, l'intégration et les tests, pas dans la génération de dizaines d'écrans ou d'agents non utilisés. Ton objectif n'est pas le maximum de fonctionnalités mais le minimum d'effort pour faire de vraies actions commerciales.

## Étape 1 — lire et arbitrer
Clone les sources publiques pertinentes de docs/SOURCES.md dans un répertoire temporaire, épingle les commits, lis leurs README, SKILL.md, références et scripts pertinents EN ENTIER (pas uniquement description et étoiles). Inspecte le vrai code, les schémas, UI et tests de LeadFactory OS, Jev SEO et intégrations. Ne charge pas chaque dépôt intégral dans le même contexte ; des sous-agents isolés peuvent auditer capacités indépendantes avec livrable court et evidence. N'exécute pas de scripts tiers avant revue. Revue des licences avant réutilisation [voir SOURCES].
Produit un dossier RESEARCH/ avec un inventaire de capacités et décisions : déjà couvert, meilleur ailleurs, complément, doublon, conflit, rejet. Pour chaque : source fichier+commit, détail exact utile, où il s'intègre, raison. Ne généralise pas les chiffres marketing des auteurs.
- LeadFactory OS : base logicielle et acquisition, agency-kit ; ne copie pas une suite entière si un module suffit.
- Hippo : follow-up-master, offer-master/honesty-check, insta-audit, HOCS, acquisition/sales playbooks et conseillers sourcés. Transformer les bons principes en règles de workflow et critères testables, pas du roleplay, des centaines de fiches ou des agents permanents.
- Treg, Jev SEO, Jev, Tavily, Monid : fournisseurs et outils, pas nécessairement le coeur. Ne réécris pas leurs APIs, sélectionne et raccorde. Si un adaptateur est inutile localement, garde la capacité facultative.
- Content Engine/Shorts Factory : contrat d'échange et preuve de boucle de contenu; le produit ne refait pas un studio de montage, il lui livre les bons briefs.
- Existing orchestration : T3 et un second cerveau sont déjà en place. Ne réécris jamais leurs fichiers ni ne demande leurs accès pour développer la démo : intégration via CLI/manifest JSON, files/jobs resumables, portes d'approbation et adaptateurs autonomes.

## Étape 2 — concevoir et livrer
Initialise un projet distinct. Priorise le scénario d'aujourd'hui (de l'ouverture à la vraie action), puis construis un logiciel réellement fonctionnel, frontend + backend local + CLI + tests. Rends la recherche et la qualification asynchrones, mais jamais un bouton « appeler » derrière dix écrans. Ne fais pas de faux CTA, faux intégration fournisseur, données ou chiffres inventés.

Favorise un mode guidé pour la personne qui procrastine (un prospect, une question, une action suivante, raccourcis et suggestions au bon moment), mais laisse la navigation libre et n'impose pas de friction artificielle. En plus du brief, propose des améliorations originales mesurables : bloc court, auto-remplissage des drafts sur preuves, reprise à l'endroit exact après interruption, suivi des tâches ouvertes, détection des doublons, notes très rapides, rappel daté et revue de fin de bloc. Ne crée ni notifications incessantes, ni culpabilisation, ni gamification vide.

## Étape 3 — validation indépendante
Un autre contexte vérifie les sources, contrats, sécurité, invariants et le produit : exécuter le scénario de docs/ACCEPTANCE.md dans un vrai navigateur, y compris les états d'erreur, local/demo et clavier. Comparer les capacités et la friction à LeadFactory OS et Agency B2B OS : ce qu'on a réellement prouvé, ce qui n'est pas testé, ce qui est couvert autrement. Pas de « meilleur OS du monde » tant que le benchmark ne le démontre pas. Corriger les défauts avant de remettre.
Livrer le code dans un dépôt distinct et un guide de démarrage. Aucun accès à des clients, credentials, comptes privés ou API payantes n'est nécessaire pour coder/tester. Aucun contact externe, publication, dépense ou accès aux systèmes du fondateur par défaut.
