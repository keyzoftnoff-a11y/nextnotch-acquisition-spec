# Écrans et règles anti-TDAH

Garde l'interface React, Tailwind et la police Geist de la version livrée. Améliore-la et complète-la, sans la refaire de zéro.

## Règles sur tous les écrans
- Une action principale visible. Deux suivantes au maximum.
- Chaque action terminée propose la suivante, déjà préparée. Chaque dossier actif a une prochaine action datée ; un dossier clos indique pourquoi.
- Première action prête en moins de 30 secondes, résultat noté en moins de 5 secondes, reprise après interruption en 2 clics au maximum, sans rien perdre. Mesure-le dans le navigateur.
- Sous-onglets courts, détails repliés, textes simples en français. Pas de mur de widgets.
- Retour visible après chaque clic. Possibilité d'annuler quand l'action le permet.
- Après 48 h sans action : un rappel doux avec une seule petite action. Pas de culpabilisation, de fausse urgence ni de compteur artificiel. L'outil ne se présente pas comme un outil médical.

## Navigation
- Cinq espaces : Aujourd'hui, Prospects, Vente, Contenu, Livraison. Pilotage et Réglages restent accessibles sans prendre plus de place.
- `Alt+1` à `Alt+5`, et ⌘K ou Ctrl+K. Jamais ⌘1 à ⌘5, déjà pris par le navigateur.
- Le retour et le rechargement gardent le dossier, les filtres et le brouillon.

## Appel et rendez-vous
- Tout sur le même écran : numéro, preuve, script, objections, notes, résultat.
- Garde les touches 1 à 8 de la version livrée. Elles sont inactives dans un champ de texte. Refus et opposition demandent une confirmation.

## Aspect
- Sombre par défaut, clair en un clic. Moderne, net et agréable, avec une vraie hiérarchie. Pas de copie d'une interface existante.
- Contrastes WCAG AA, navigation au clavier, animations réduites si le système le demande.
- États distincts : démo, vide, hors ligne, partiel, bloqué, échec, ancien, à valider, quota atteint, clé absente.

## Contrôle visuel
Un agent qui n'a pas codé l'interface ouvre tous les écrans avec Playwright, en 1440 × 900 sombre et clair, puis en 390 × 844. Il regarde les captures, signale les défauts, et contrôle de nouveau après correction.
