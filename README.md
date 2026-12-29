# NextNotch OS — V2
Cahier des charges public autonome pour la communauté de Nicola Trying. Ce dépôt n'est ni le logiciel, ni un accès au second cerveau. **Reconstruction complète from scratch (clean-slate absolu)** : la V1 est considérée comme jetée (1/100) et aucune ligne de son code maison ne doit être reprise. La V2 vise un standard **100/100** avec audit critique intransigeant — c'est **l'exigence de livraison, pas une affirmation de fonctionnement**.

## Résultat attendu
Un cockpit local de vente, de contenu et d'opérations, **beau, rapide et faible en RAM** (mode 1 onglet `localhost`/PWA par défaut + coquille Tauri v2 Rust optionnelle, jamais Electron), qui relie le **contexte (Brain)**, toute la **data métier** et **l'exécution des agents (T3/ORCH)**. L'utilisateur passe de la recherche de vrais prospects à l'appel, au suivi, au contenu et à la livraison/Preview Studio sans friction ni jonglage entre 10 outils. Pas de serveur cloud obligatoire, pas de faux KPI, pas de LLM pour calculer des chiffres.

Commence par [START_HERE.md](START_HERE.md) puis [AGENTS.md](AGENTS.md) (mode **100 % autonome, 5 vagues auto-enchaînées, table de routage subagents, zéro blocage humain**), puis les documents indexés — en particulier [AUDIT V1](docs/V1-DEFECTS.md), [DESIGN & DA](docs/DESIGN.md), [CHECKLIST](docs/CHECKLIST.md) et [ACCEPTANCE](docs/ACCEPTANCE.md). Ne publier aucune donnée privée.

Aucun engagement de licence concernant un logiciel futur ne résulte de ces documents ; les licences des sources tierces s'appliquent.

[Prompt final prêt à copier-coller](PROMPT.md). Le prompt est le point d'entrée autonome ; `AGENTS.md`, `docs/DESIGN.md` et la checklist constituent les exigences complètes.

La checklist principale contient 190 assertions (dont les gates bloquants Design/Stack/RAM `U29`–`U32`) ; 256 sous-tests fournisseurs (exécutés via 1 matrice paramétrée, avec distinction explicite `portable` vs `optional-contract`) complètent la recette (**446 IDs au total**). Le JSON machine (`docs/CHECKLIST-MANIFEST.json`) facilite la vérification de couverture par script.
