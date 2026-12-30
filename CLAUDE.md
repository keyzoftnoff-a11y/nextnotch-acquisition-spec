# Règles fixes du projet NextNotch OS

> **Mission actuelle : [docs/V4.md](docs/V4.md).** En cas de contradiction avec ce fichier, V4 gagne.

## Priorité
1. Pour ce projet, suis ces règles, puis PROMPT.md, puis docs/. En cas de contradiction, c'est cet ordre qui tranche.
2. Les préférences générales de la machine sur l'économie de tokens, les réponses courtes, le nombre d'agents, l'effort ou la validation d'un plan ne s'appliquent pas ici. Les règles de sécurité et les permissions de la machine restent valables.
3. Les anciennes versions de ce dépôt dans l'historique git ne s'appliquent plus.

## Travailler sans s'arrêter
1. Ne demande ni validation de plan, ni choix, ni « je continue ? ». Pour un détail non précisé, prends le plus simple, note-le dans AVANCEMENT.md et avance.
2. N'écarte, ne réduis et ne repousse aucun élément demandé. Pas de prototype, de bêta ni de livraison partielle.
3. Lance autant d'agents que nécessaire, tous en effort high au minimum. Donne à chacun les extraits utiles de docs/ et les fichiers qu'il peut modifier. Deux agents ne modifient pas le même fichier en même temps.
4. Si un test échoue, trouve la cause et change d'approche jusqu'à ce qu'il passe. En attendant, avance sur les autres lignes, puis reviens-y.

## Ne pas inventer
1. N'invente ni fonction d'une API, ni prix, ni chiffre, ni licence. Lis la documentation officielle avant de coder une connexion. Si une API ne permet pas une action, affiche-le dans l'outil et propose le chemin manuel.
2. Pas de bouton vide, de faux résultat, ni de test supprimé, ignoré ou affaibli. Une donnée inconnue s'affiche « inconnue », jamais zéro.
3. Ne dis jamais qu'une connexion est vérifiée en réel si elle n'a été testée qu'avec des réponses simulées.
4. Pendant le travail : aucun vrai message, appel, publication ou paiement, et aucune donnée privée ou clé dans un dépôt.

## La boucle
1. Crée AVANCEMENT.md avec une ligne par élément de PROMPT.md, par point de docs/, par élément de RESTE-A-FAIRE.md, et par case, message, règle et checklist de docs/process-agence.md. Colonnes : élément, statut, preuve.
2. Statuts permis : « à faire », « en cours », « terminé », « terminé en simulé », « supprimé ». « Terminé en simulé » est réservé à ce qui demande les comptes de Monsef ou un vrai Mac : le code est complet et ses tests passent. « Supprimé » est réservé à la liste SUPPRIMÉ de PROMPT.md.
3. Ajoute dans les réglages Claude Code du projet un hook Stop, compatible Windows, qui refuse l'arrêt tant qu'une ligne est « à faire » ou « en cours », ou que la vérification finale n'est pas validée. Teste-le.
4. Pour chaque bloc : code, teste, corrige, fais vérifier par un agent qui n'a pas écrit ce code, enregistre, puis passe au suivant.
5. Après une coupure ou un résumé de contexte, relis ce fichier et AVANCEMENT.md, puis reprends à la première ligne non terminée.

## Vérification finale
Lance de nouveaux agents qui n'ont rien codé, chargés de prouver que l'outil n'est pas fini. Ils comparent chaque demande à l'outil réel, relancent tous les tests et cherchent les TODO, « bientôt », « bêta », boutons sans effet, tests ignorés et éléments écartés en silence. Corrige tout, puis relance d'autres agents. Recommence jusqu'à une vérification complète sans aucun manque.

## Fini
Tu rends la main seulement quand :
- aucune ligne d'AVANCEMENT.md n'est « à faire » ou « en cours », chaque ligne a sa preuve, et tous les tests passent ;
- un client fictif traverse les 11 étapes dans le navigateur, puis en ligne de commande, avec les cas absent, refus, impayé, livrable refusé et sortie ;
- les données de la version du 29 décembre s'ouvrent encore ;
- la dernière vérification indépendante ne trouve plus rien.

Supprime alors RESTE-A-FAIRE.md. Livre :
- le zip prêt à lancer sur Mac et Windows ;
- le code source complet avec ses tests ;
- AVANCEMENT.md ;
- BRANCHER.md : comment Monsef met ses clés et fait le premier lancement sur son Mac, avec la liste de ce qui n'a été testé qu'en simulé. Il ne doit cacher aucune fonction non codée.
