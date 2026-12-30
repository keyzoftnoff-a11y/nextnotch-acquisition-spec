# NextNotch OS : finir la version complète

**Ce que Monsef veut créer.** Monsef a un TDAH et repousse tout, surtout la prospection. L'outil l'aide à trouver des clients et le guide pas à pas : qui appeler, quoi dire, quand relancer, puis le rendez-vous, la proposition, le paiement, la livraison et le suivi pendant 90 jours. À l'ouverture, il voit une seule chose à faire, déjà préparée. Il peut aussi piloter l'outil avec Claude Code, Codex ou Antigravity.

**Où on en est.** La v3 du 30 décembre 2026 couvre le parcours complet. La suite est dans [docs/V4.md](docs/V4.md) : 27 corrections, 10 ajouts, puis le design. **Ce fichier passe avant les autres.**

## Pour lancer
1. Ouvre Claude Code dans le projet source de cette version, sans le mode plan, et autorise les actions du projet. Sinon il s'arrêtera pour demander.
2. Envoie : « Clone ou mets à jour https://github.com/keyzoftnoff-a11y/nextnotch-acquisition-spec, lis docs/V4.md, puis PROMPT.md pour le contexte, et exécute docs/V4.md jusqu'au bout. »
3. Après une coupure, envoie : « Relis CLAUDE.md et AVANCEMENT.md, reprends à la première ligne non terminée et continue jusqu'à la fin. »

Ce sera long et ça peut consommer beaucoup de quota. Les règles de ce projet passent avant tes préférences habituelles d'économie de tokens. Elles ne changent rien à tes réglages globaux, ni à tes règles de sécurité.

## Les fichiers
- [docs/V4.md](docs/V4.md) : **la mission actuelle, prioritaire.**
- [PROMPT.md](PROMPT.md) : la mission précédente (v3), pour le contexte.
- [CLAUDE.md](CLAUDE.md) : les règles fixes, la boucle et la définition de « fini ». [AGENTS.md](AGENTS.md) y renvoie.
- [docs/process-agence.md](docs/process-agence.md) : les 11 étapes que l'outil doit couvrir, avec tous les messages.
- [docs/MISSION.md](docs/MISSION.md) : ce que fait chaque partie de l'outil.
- [docs/DIRECTION-ARTISTIQUE.md](docs/DIRECTION-ARTISTIQUE.md) : l'aspect de la nouvelle interface.
- [docs/DESIGN.md](docs/DESIGN.md) : écrans et règles anti-TDAH.
- [docs/PROVIDERS.md](docs/PROVIDERS.md) : connexions, sources et licences.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) : données, sécurité et ligne de commande.
- [docs/CHECKLIST.md](docs/CHECKLIST.md) : contrôles à passer.

Dépôt public : aucune donnée privée ni clé ici.
