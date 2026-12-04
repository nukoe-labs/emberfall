# Emberfall : dossier de conception

Jeu 3D en temps réel sous Godot 4, genre « survivors-like roguelite » : le joueur pilote un porteur de lanterne dans une
forêt qui s'assombrit, survit à des nuits de plus en plus longues et construit, carte après carte, une combinaison qui
casse le jeu. Dépôt public sous licence MIT. Ce dossier est écrit avant toute ligne de code (porte 1 de
`METHODOLOGIE_JEUX.md`).

## 1. Succès mondiaux étudiés (genre : survie en arène, construction de combinaison)

| Succès | Lien | Boucle de jeu | Ce qui retient | Ce que les joueurs lui reprochent |
|---|---|---|---|---|
| Vampire Survivors | https://store.steampowered.com/app/1794680/ | Se déplacer seul, les armes tirent automatiquement ; à chaque niveau, une carte parmi trois ; survivre 30 minutes | Puissance qui explose en dix minutes ; évolutions d'armes par combinaison ; déblocages sans fin | Partie qui devient passive vers la fin ; peu de décisions dans les premières minutes ; 2D |
| Brotato | https://store.steampowered.com/app/1942280/ | Arène fixe, vagues chronométrées, boutique entre les vagues, objets qui se combinent | Choix d'objets qui change toute la partie ; personnages aux règles différentes ; parties courtes | Hasard de la boutique qui ruine une partie ; peu de variété de décors |
| Halls of Torment | https://store.steampowered.com/app/2218750/ | Survivors-like en vue 3/4 avec butin, armes à compétences, personnages à débloquer | Sensation de coups et sons très marqués ; progression méta par classes | Longueur des parties tardives ; répétition des ennemis |
| Slay the Spire (référence de la combinaison) | https://store.steampowered.com/app/646570/ | Un choix de carte à chaque étape, des synergies qui se multiplient | Chaque carte vaut selon les autres ; maîtrise longue | Peu d'action en temps réel |

Les raisons du retour des joueurs viennent de la présentation de chaque jeu et de la méthode de la porte 1 ; les
reproches sont à vérifier sur les commentaires de joueurs Steam lors de la tâche « Étude » du jalon 1 (l'issue « Conception » les liste
avec leur lien exact).

## 2. Concept, décision et originalité

**Concept en une phrase** : le joueur est le porteur d'une lanterne dont la lumière est à la fois sa vie, sa vue et
son arme, et il doit décider à chaque instant s'il avance dans le noir pour ramasser des braises ou s'il recule pour
garder son cercle de lumière.

**Décision à chaque tour** (toutes les 1 à 2 secondes) : aller vers les braises, dans l'ombre où la lanterne baisse, ou
tenir la lumière là où l'on est. Au niveau supérieur : une carte parmi trois, jugée selon les cartes déjà prises.

**Ce qui le rend original** (la méthode des succès est reprise, jamais leur contenu) :
- la lumière remplace la barre de vie : rayon de la lanterne = points de vie = zone où les ennemis sont visibles et
  brûlés ; un ennemi hors de la lumière est une ombre qui frappe sans être vue ;
- six « marques » de cartes (flamme, givre, vent, orage, floraison, os) dont les paires donnent quinze fusions, avec un
  ordre de prise qui change l'effet (une carte de vent prise avant la flamme propage le feu, après elle l'éteint) ;
- chaque nuit est une carte différente de la forêt (forêt, marais, cimetière, falaises, ruines, glacier), générée par
  graine, avec sa musique et son éclairage ;
- un défi du jour identique pour tous, fondé sur la date.

Aucun nom, visuel, son, niveau ou texte d'un autre jeu n'est repris.

## 3. Les trois boucles

- **Courte (quelques secondes)** : déplacer la lanterne, frapper les ombres avec la lumière, ramasser une braise
  (son, éclat, léger tremblement de caméra de 80 ms).
- **De partie (10 à 20 minutes)** : trois phases de nuit (crépuscule, minuit, aube), un boss à la fin de la nuit ; une
  carte toutes les 40 secondes environ au début, puis plus espacées ; la partie se termine par le lever du jour ou
  l'extinction de la lanterne, avec l'écran « presque réussi » (secondes manquantes, boss à X %).
- **Longue (semaines)** : le foyer du village, où les braises gardées débloquent des lanternes héritées, des cartes,
  des régions et des niveaux d'Ascension ; défi du jour, série de jours, classement hebdomadaire sans compte (score
  signé localement, partagé en texte) ; succès à collectionner.

## 4. Durée de vie (objectif : 20 heures avant d'avoir tout vu)

| Élément | Quantité | Remarque |
|---|---|---|
| Nuits de la campagne | 18 | 6 régions × 3 nuits, difficulté croissante |
| Boss | 6 | un par région, chacun avec trois phases |
| Cartes | 42 | sept par marque |
| Fusions de cartes | 15 | une par paire de marques |
| Lanternes héritées (personnages) | 12 | règles différentes (ex. rayon fixe, lumière qui pulse) |
| Niveaux d'Ascension | 20 | choisis après la victoire, ajoutent des règles |
| Épreuves de lanterne | 12 | défis écrits à la main |
| Modes | 3 | campagne, nuit sans fin, défi du jour |
| Déblocages | au moins 45 | lanternes, cartes, régions, ascensions, décors du foyer |

Total de défis distincts : 18 nuits + 20 Ascensions + 12 épreuves = 50. Estimation : une partie de 15 minutes, environ
80 parties pour tout débloquer, soit 20 heures ; un test simule la progression et calcule la durée (porte 3).
Sauvegarde locale versionnée, export et import, test de migration à chaque changement de format.

## 5. Rétention et éthique

Rétention : objectif proche toujours visible (prochaine carte, prochain déblocage du foyer), objectif lointain
(Ascension 20), variété qui se multiplie (fusions), maîtrise (records, défi du jour). Interdits (porte 5) : argent réel,
énergie ou attente forcée, fausse urgence, publicité, collecte de données personnelles.

## 6. Immersion 3D, musique et décors

Monde en 3D temps réel, caméra de troisième personne qui suit le porteur (inclinaison à 55 degrés, zoom doux), animation
de marche, lumière dynamique de la lanterne (OmniLight3D) avec ombres, particules de braises et de brume, ciel et
brouillard par région, six décors distincts. Musique par région en boucle, effets sonores sur chaque action (coup,
braise, niveau, boss). Menus, pause, options et crédits habillés (modèle Maaack). Écran d'accueil et tutoriel jouable :
la première nuit se joue sans lire, un texte de trois mots à la fois.

## 7. Base libre choisie et licences

Vérifié le 05/12/2026 par l'API GitHub (licence, activité, archivage) ; les démos n'ont pas été jouées sur le serveur
(aucun Godot ni navigateur ici) : elles sont essayées sur le Mac dans la tâche « Étude » du jalon 1, avant d'écrire du
code qui en dépend.

| Base | Licence | Dernière mise à jour | Ce qu'elle apporte | Décision |
|---|---|---|---|---|
| `KenneyNL/Starter-Kit-3D-Platformer` | MIT | 12/03/2026 | contrôleur de personnage à la troisième personne, caméra, sons, particules, assets Kenney (CC0) | **Retenue** : base du déplacement, des assets et de la présentation |
| `KenneyNL/Starter-Kit-FPS` | MIT | 12/03/2026 | ennemis, projectiles, interface | Étudiée pour les ennemis ; vue à la première personne, non retenue |
| `Maaack/Godot-Game-Template` | MIT | 04/12/2026 | menus, options, pause, crédits, chargement | **Retenue** pour l'habillage des menus |
| `godotengine/godot-demo-projects` | MIT | 25/11/2026 | références officielles d'éclairage, d'export web, de physique | Référence, rien de copié sans note |
| `godot-gdunit-labs/gdUnit4` | MIT | 04/12/2026 | tests unitaires et de scène, sans écran (`--headless`) | **Retenue** pour les tests |
| `abarichello/godot-ci` | MIT | 20/10/2026 | export web, construit par la CI GitHub | **Retenue** pour l'export (sans threads) |

Médias : modèles, sons et textures de Kenney (CC0), musique CC0 d'OpenGameArt ; licence vérifiée fichier par fichier et
notée dans `CREDITS.md` avant chaque ajout. Aucune base sous GPL ni sans licence. Aucun contenu d'un jeu commercial.

## 8. Faisabilité par jalons (chacun jouable)

1. **Se déplacer dans une forêt habillée** : porteur, caméra, lanterne qui éclaire, forêt, ciel, musique, pause ; CI
   avec tests sans écran, export web, GitHub Pages.
2. **La boucle centrale** : ennemis dans l'ombre, braises, niveau, trois cartes, première fin de nuit.
3. **Progression et dangers** : 18 nuits, six régions, boss, foyer et sauvegarde.
4. **Contenu et durée de vie** : cartes, fusions, lanternes, Ascensions, défi du jour.
5. **Finition** : équilibrage mesuré, traductions, accessibilité, performances sur mobile.

Un jalon n'est pas annoncé et le suivant ne commence pas avec un défaut ouvert. Seul l'utilisateur valide un jalon
(`jeux/valides.txt`).

## 9. Qualité : tests et couverture à 100 %

Aucun outil de couverture de lignes n'existe pour GDScript sous Godot 4 (gdUnit4 produit des résultats de tests, pas de
couverture). Décision : toutes les règles (dégâts, rayon de la lanterne, cartes, fusions, vagues, progression,
sauvegarde) vivent dans des scripts purs sans nœud (`scripts/rules/*.gd`, une instruction par ligne), et la tâche 3 du
jalon 1 écrit `tools/couverture.py`, qui insère un point de comptage à chaque ligne de ces scripts dans une copie, lance
gdUnit4 sans écran sur cette copie et échoue sous 100 % des lignes. Les scènes et l'interface sont couvertes par des
tests de scène (instanciation, signaux) et par la vérification du Mac (captures, partie jouée, démo cinq minutes) ;
ce qui n'est pas mesuré par l'instrumenteur est listé dans `docs/couverture.md`, jamais caché.

Autres contrôles bloquants : `gdlint` et `gdformat --check`, test d'intégrité des données (chaque carte, fusion et
déblocage est atteignable), parties simulées à graines fixes (au moins 1 000 par stratégie), rejeu identique à graine
égale, export web sans threads, clés de traduction identiques en français et en anglais, mode d'essai `?essai=1` avec
`window.etatDuJeu` (porte 7).

## 10. Circuit de travail

Plan par jalon (`docs/plans/jalon-<n>.md`) relu par Opus, une tâche du plan par PR, 8/10 exigé, aucune décision de
conception en codant.
