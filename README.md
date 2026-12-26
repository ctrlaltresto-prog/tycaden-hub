# Hub Ty Caden

Code du menu digital affiché sur https://tycaden.fr/hub

- `hub.html` : le hub complet. C'est ce fichier qu'on modifie.
- `lanceur-squarespace.html` : le petit bloc collé une seule fois dans la page /hub de Squarespace. Il charge `hub.html`.
- `borne.html` : l'accueil de la borne d'arcade (https://tycaden.fr/arcade).
- `lanceur-borne-squarespace.html` : le petit bloc de la page /arcade.
- `jeu-burger.html`, `jeu-donjon.html`, `jeu-quiz.html` : les 3 jeux de la borne, chacun avec son lanceur `lanceur-jeu-…-squarespace.html`.
- `lettre.html` : la page newsletter (https://tycaden.fr/lettre), lanceur `lanceur-lettre-squarespace.html`.
- `mon-repas.html` : le choix de menu des groupes (https://tycaden.fr/mon-repas), lanceur `lanceur-mon-repas-squarespace.html`.
- `logo-clair.png` : le logo crème posé sur les bandeaux de couleur.

## DA (reprise des cartes papier, déc. 2026)

Titres Young Serif, texte Hanken Grotesk, fond crème `#F5EEE2`, texte `#3A2A24`. Une couleur par univers : rouge `#9A1B22` (à manger), prune `#5E2A4C` (alcools, vins, cocktails), vert `#2F4F3F` (cafés, softs, page lettre), brun `#3A2A24` (avis, producteurs). Une frise par couleur. Dans le code : attribut `data-th` = rouge, prune, vert ou brun.

Une modification poussée sur `main` est visible en ligne en une dizaine de minutes.
Dépôt public : ne jamais y mettre de clé, de mot de passe ni de donnée client.
