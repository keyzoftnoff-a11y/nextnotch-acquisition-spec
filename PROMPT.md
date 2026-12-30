# Mission : livrer NextNotch OS complet

> **Mission actuelle : [docs/V4.md](docs/V4.md).** En cas de contradiction avec ce fichier, V4 gagne.

Monsef a un TDAH et repousse tout, surtout la prospection. Il veut un outil qui l'aide à trouver des clients et le guide jusqu'à la fin des 90 jours de suivi, avec une seule chose à faire à la fois, déjà préparée.

## Commencer
1. Lis [CLAUDE.md](CLAUDE.md) et place ses règles au début du CLAUDE.md du projet de l'application, sans toucher aux réglages globaux de la machine. Copie aussi le dossier docs/ dans ce projet, sous `cahier-des-charges/`.
2. Lis en entier [docs/process-agence.md](docs/process-agence.md) jusqu'à « FIN DU PROCESS », puis tous les autres fichiers de docs/ et RESTE-A-FAIRE.md de la version livrée.
3. Pars du code source de la version livrée le 29 décembre 2026 (`nextnotch-os-v2`) et garde ce qui marche : recherche, audit, appels, Aujourd'hui, sauvegardes. Ne repars pas de zéro. Si ce code source est introuvable sur la machine, recrée-le en prenant l'application livrée comme référence.
4. Crée AVANCEMENT.md et le hook Stop, puis code les blocs dans l'ordre.

## SUPPRIMÉ, ne pas coder
Voix, immersion 3D, pont avec le second cerveau, T3 et Friday, affichage des agents, campagnes Google Ads et Meta Ads, Outlook, envoi SMTP/IMAP, GA4, Search Console, Business Profile, chiffrement du disque.

Le pilotage de l'outil en ligne de commande n'est pas supprimé : il est obligatoire.

## Choix déjà faits
- Garde Node.js, SQLite et l'interface web React actuelle. Pas de Swift, Rust, Tauri ni Electron.
- Le développement se fait sur Windows et l'utilisation sur Mac : le code doit marcher sur les deux, avec `start.command` exécutable dans le zip. La RAM n'est pas un critère.
- Monsef travaille seul et tient tous les rôles du process. Noms, offre, prix, garantie, liens et textes se règlent dans Réglages. Si une valeur manque, l'outil affiche laquelle.
- Aucun envoi ni paiement automatique. Quand le process dit « automatique », l'outil crée la tâche à la bonne heure avec le message rempli. Monsef relit, ouvre le bon canal et confirme l'envoi.

## À coder, dans cet ordre
1. **Demandes et rendez-vous** : saisie, import CSV, sources, opposition, cadence de rappel sur 7 jours, trame de setting, agenda avec export ICS, préparation, confirmations, rappels, absents.
2. **Vente** : pipeline en colonnes et en liste, filtres enregistrés, écran de rendez-vous avec trame de 30 minutes et objections, récap, proposition imprimable, devis, suivi du contrat et de la signature, factures, encaissements, relances de paiement, perdu avec rappel à 3 mois.
3. **Messages** : tous les modèles du process (e-mail, SMS, WhatsApp, Slack), variables remplies, historique, arrêt des relances après une réponse, un refus ou un STOP, brouillons Gmail.
4. **Livraison** : accueil en 72 h, formulaire client, accès et ressources manquants, plan d'action, livrables avec versions et statut validé ou refusé, aperçu de site ordinateur et mobile, tests avant lancement, support.
5. **Suivi des 90 jours** : rapport du lundi, score de santé, bilans J30, J45, J75 et J85, garantie, témoignage, recommandation, renouvellement ou sortie propre.
6. **Pilotage** : chiffres calculés sur les vraies données, de la demande à l'encaissement. Signé, facturé et encaissé restent séparés.
7. **Contenu** : tendances, triple accroche, scripts, calendrier, lien avec Shorts Factory, mesures Instagram et TikTok, publicités des concurrents, publication TikTok seulement après un clic de Monsef.
8. **Confort** : ⌘K sur Mac et Ctrl+K sur Windows, bloc de 25 minutes, audit de plusieurs sites, recherche de l'adresse du site, ouverture au démarrage, installation comme application, codes NAF 2008 et 2025 selon ce que l'API accepte.

En même temps que chaque bloc : les règles anti-TDAH de [docs/DESIGN.md](docs/DESIGN.md) et les commandes de [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). Les connexions sont décrites dans [docs/PROVIDERS.md](docs/PROVIDERS.md).

Continue jusqu'à remplir toutes les conditions « Fini » de CLAUDE.md.
