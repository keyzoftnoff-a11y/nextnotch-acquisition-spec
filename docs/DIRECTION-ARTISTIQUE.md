# Direction artistique V4

Tirée de 11 images choisies par Monsef le 30 décembre 2026. Elles fixent un niveau d'exigence, pas une maquette à copier. **À utiliser seulement quand Monsef lance le front-end.** Ce fichier passe avant [DESIGN.md](DESIGN.md) pour l'aspect ; les règles anti-TDAH de DESIGN.md restent obligatoires.

## L'idée
**Un poste de pilotage vivant, posé dans un lieu.** Le fond crée l'ambiance, le verre porte les outils, un noyau montre que l'IA travaille. On a envie de l'ouvrir, et on sait quoi faire en trois secondes.

Ordre de priorité en cas de conflit : lisible, puis clair sur l'action à faire, puis fluide, puis spectaculaire.

## Ce qu'on retient de chaque image
| Image | À garder | À éviter |
|---|---|---|
| 01 Jeux, bordeaux | Une carte principale avec un visuel qui déborde du cadre ; famille de rouges profonds ; jauge organique | Deux barres latérales, texte rouge sur rouge |
| 02 Portefeuille clair | Air, pilules noires, dégradés réservés à une ou deux cartes, chiffres nets | Un bouton sur chaque carte, cartes toutes de même poids |
| 03 Noir et blanc givré | Contraste fort, grand panneau noir au milieu du clair, une matière 3D dans une carte | Textes minuscules, texte posé sur un visuel |
| 04 Atelier OS | **Référence principale.** Fond d'architecture visible, verre à bord lumineux, salutation, navigation flottante | Texte illisible quand le fond est clair, 15 entrées de menu |
| 05 Employés IA | Organigramme : un chef, ses agents, une action par carte ; titres avec du caractère | Douze cartes identiques, faux intitulés de poste |
| 06 Noyau central | Noyau de points vivant, panneaux fins sur les côtés, choix de l'agent en haut | Texte de 9 px, coins techniques partout |
| 07 Carte | Vraie carte dans un cadre de verre, filtres en pilules, regroupement des points | Panneau qui cache un tiers de la carte |
| 08 Cerveau neuronal | L'énergie : chaque branche réagit à une activité | Néon bleu saturé, texte illisible, décor sans information |
| 09 Tableau sombre | Heure et salutation, chiffres calmes, anneaux à plusieurs couches | Gris uniforme, grille générique d'administration |
| 10 Clair et sombre | Clair et noir dans le même écran, auras de couleur qui classent, courbes fines | Portrait décoratif sans lien avec le travail |
| 11 Barre fine, toile | Barre de gauche très fine, éléments reliés sur une toile, une seule couleur vive | Texte gris sur gris |

## Structure
- **Barre gauche fine**, 64 à 72 px, en verre, détachée du bord. Icônes d'une seule famille, nom au survol et au clavier, version dépliable avec les noms. Cinq espaces, puis Pilotage et Réglages en bas.
- **Barre IA** en bas, dans le même verre. Elle ne recouvre jamais une action.
- **Trois niveaux seulement** : le fond, les panneaux, l'élément actif. Pas de carte dans une carte dans une carte.
- **Tailles inégales** : une carte principale nettement dominante, les autres plus discrètes. Une grille de cartes égales est refusée.
- Rayons concentriques : grand panneau 28 px, carte 20 px, contrôle 12 px ou pilule.
- Mobile : barre en bas, une colonne, fond simplifié.

## Écran par écran
- **Aujourd'hui** : salutation, heure, l'action du moment en très grand avec le visuel de l'entreprise (capture de son site quand elle existe), deux suivantes, bloc de 25 minutes en jauge organique. Le noyau apparaît discrètement.
- **Prospects** : liste et carte géographique au choix, filtres en pilules, points regroupés. Position approximative signalée.
- **Appel** : l'écran le plus calme. Numéro, phrase d'ouverture, résultat. Fond atténué, aucune animation décorative.
- **Vente** : étapes visibles d'un coup d'œil, montant et prochaine action. Couleur réservée à ce qui demande une décision.
- **Contenu** : visuels et vidéos en grand, calendrier clair.
- **Livraison** : le chemin des 90 jours comme une ligne qui avance, jamais comme un tableau de projet.
- **Pilotage** : un chiffre dominant, anneaux et courbes fines, détail à la demande.
- **Agents** : organigramme réel des chats, avec leur état en direct. Le noyau y prend toute sa place. Aucun agent ni compétence inventés.

## Matière : le verre
- Couches : flou de l'arrière-plan, teinte, léger dégradé interne, bord lumineux de 1 px plus clair en haut, ombre douce. Une légère déformation sur les bords est permise si elle reste fluide.
- Le verre sert à la navigation, aux panneaux flottants et à la barre IA. **Les zones de lecture, tableaux et formulaires ont un fond presque opaque.**
- Voile automatique selon la luminosité du fond choisi : texte lisible sur le pire endroit de l'image, contraste AA mesuré, pas estimé.
- Une seule épaisseur de flou empilée à la fois. Version opaque si le système demande moins de transparence ou si l'image devient saccadée.

## Couleur et ambiances
Quatre ambiances livrées, complètes et contrôlées, changeables en un clic :
1. **Nuit d'atelier**, par défaut : architecture sombre, verre fumé, accent bordeaux.
2. **Jour** : béton clair, blanc cassé et grand panneau noir, accent bordeaux.
3. **Crépuscule** : ciel naturel, prune et ambre.
4. **Bordeaux profond** : la famille de l'image 01, avec un crème pour le contraste.

- Fond personnel possible, avec cadrage et voile réglés automatiquement. Il reste sur la machine.
- Une couleur d'accent par ambiance. Vert, orange et rouge gardés pour les états, toujours avec un mot ou une icône.
- Auras et dégradés : deux par écran au maximum, avec un rôle.
- Fonds originaux ou sous licence claire, notée dans LICENCES.md. Ne jamais livrer les images d'inspiration.

## Texte
- Deux familles au plus : une pour les titres, avec du caractère, une très lisible pour le reste. Les choisir en comparant de vrais écrans, sans reprendre Geist ou Inter par habitude.
- Texte courant 15 px minimum, secondaire 13 px, rien en dessous. Chiffres alignés.
- Titres courts en français simple. Pas d'emoji, de petites majuscules techniques partout ni de faux jargon de science-fiction.

## Vie et mouvement
- **Le noyau** est une forme de points ou de lumière qui respire. Chaque changement a un sens : au repos, réfléchit, travaille, attend Monsef, terminé, en erreur. Il est lié aux vrais agents, avec l'état écrit à côté. Jamais une animation qui fait semblant de travailler.
- Changement d'écran : l'ancien panneau recule et s'efface, le nouveau arrive depuis l'endroit cliqué. 220 à 320 ms, interruptible. On peut cliquer sans attendre.
- Bouton : réaction en moins de 100 ms. Survol, appui, réussite et erreur sont distincts.
- Fond : mouvement presque imperceptible, arrêté pendant un appel, un formulaire et quand la fenêtre est cachée.
- Sons courts en option, coupés par défaut. Animations réduites respectées partout.
- Objectif : 60 images par seconde sur le Mac de Monsef. Le noyau se met en pause hors écran. Mesurer la fluidité, l'usage processeur et la mémoire avec le noyau actif, puis simplifier l'effet si l'application ralentit.

## Refusé
- Interface plate, grise et vide comme la v3. Tableau d'administration générique.
- Dégradé violet et bleu de démonstration IA, néon partout, particules sur le texte, icônes 3D, coins de HUD décoratifs.
- Chiffre, agent, activité ou graphique inventé pour remplir.
- Écran d'accueil transformé en mur de widgets. Animation à attendre avant d'agir.
- Copie reconnaissable d'une des 11 images.

## Méthode quand Monsef donne le départ
1. Regarder les 11 images, lire ce fichier et DESIGN.md, puis INTERFACE-A-FAIRE.md du projet.
2. Faire trois écrans réels avec de vraies données de démo : Aujourd'hui, Appel, Agents. Deux directions vraiment différentes. **Monsef choisit avant la suite.**
3. Poser les fondations : couleurs, verre, textes, mouvements et composants. Puis tous les écrans.
4. Skills : `design-master` pour diriger, `impeccable` pour l'interface, `emil-design-eng` pour le mouvement, `better-polish` pour les finitions. Pas de recette de page de vente.
5. Contrôle par un agent qui n'a pas codé : quatre ambiances, 1440 × 900 et 390 × 844, fond très clair et très sombre, clavier, vidéos des transitions, contrastes et fluidité mesurés.

## Accepté si
- Monsef sait quoi faire en trois secondes sur Aujourd'hui.
- Une capture se reconnaît sans le logo et ne ressemble à aucun modèle courant.
- Tout reste lisible dans les quatre ambiances et avec un fond personnel.
- L'écran d'appel est aussi rapide que dans la v3.
