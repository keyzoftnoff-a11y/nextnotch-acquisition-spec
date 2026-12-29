# NextNotch OS — V2
Cahier des charges public autonome pour la communauté de Nicola Trying. Ce dépôt n'est ni le logiciel, ni un accès au second cerveau. Il corrige la première livraison Acquisition OS V1. La V2 est **l'exigence de livraison, pas une affirmation de fonctionnement**.

## Résultat attendu
Un cockpit local de vente et d'opérations, piloté par les données, lié à un harness de code et Brain déjà existants. L'utilisateur doit pouvoir passer d'une recherche de vrais prospects à l'action, puis au suivi, à la livraison et au contenu, sans jongler entre logiciels. Pas de serveur cloud obligatoire, pas de faux KPI, pas de dépendance à un LLM pour calculer des chiffres.

Commence par [AGENTS.md](AGENTS.md), puis les documents qui y sont indexés. [AUDIT V1](docs/V1-DEFECTS.md), [CHECKLIST](docs/CHECKLIST.md) et [ACCEPTANCE](docs/ACCEPTANCE.md) sont incontournables. Travailler sur la copie autorisée de V1 dans un projet distinct; ne publier aucune donnée privée. Le concepteur final doit demander le ZIP V1 si absent, non supposer qu'il est dans ce dépôt public.

Aucun engagement de licence concernant un logiciel futur ne résulte de ces documents; les licences des sources tierces s'appliquent.

[Prompt à transmettre](PROMPT.md). Le prompt est un résumé; AGENTS.md et la checklist constituent les exigences.

La checklist principale contient 186 assertions; 251 sous-tests fournisseurs complètent la recette (437 IDs au total). Le JSON machine facilite la preuve de couverture.
