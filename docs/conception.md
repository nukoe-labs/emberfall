# Cinderwick (dépôt `emberfall`) : dossier de conception, version 6

Jeu 3D en temps réel sous Godot 4, genre « survivors-like » en vue du dessus inclinée. Le joueur pilote un porteur de
lanterne et oriente lui-même un cône de lumière pour brûler les ombres de la forêt. Dépôt public sous licence MIT. Ce
dossier précède toute ligne de code (porte 1 de `METHODOLOGIE_JEUX.md`).

**Nom** : le 08/12/2026, la recherche Steam `storesearch?term=Emberfall` rend quatre titres dont « Emberfall » et « Ember
Fall » ; le nom est donc abandonné pour le jeu. Titre retenu : **Cinderwick** (la recherche Steam rend 0 résultat pour
« Cinderwick », « Emberwick », « Wickfall » ; « Lanternfall » est pris). Le 08/12/2026, `itch.io/search?q=Cinderwick` rend 11 résultats
dont aucun nommé « Cinderwick » ; le plus proche est « Cinderwake » (plusieurs fiches, jeux de rôle et icônes), un nom voisin à ne
pas confondre. L'App Store, Google Play et les registres de marques (EUIPO, USPTO) ne sont pas interrogeables d'ici : l'étude du Mac les
vérifie avant toute annonce, et le titre change si un conflit apparaît (aucune annonce avant `jeux/valides.txt`). `emberfall` reste le nom de code du dépôt
jusqu'à une PR de renommage dédiée.

## 1. Succès mondiaux, sources relevées le 08/12/2026

Les noms et identifiants viennent de `store.steampowered.com/api/appdetails` (relus ce jour) ; le classement vient de
`ISteamChartsService/GetMostPlayedGames` (100 premiers, réponse brute jointe : `docs/sources/steam_GetMostPlayedGames_2026-12-08.json`) ;
les reproches sont des évaluations Steam réelles, avec leur lien. Les évaluations totales du tableau sont **toutes langues** ;
les parts positives plus bas sont **en anglais seulement** (elles sont étiquetées comme telles).

| Succès (appid, sortie, évaluations totales) | Boucle | Ce qui retient | Reproche réel (lien) |
|---|---|---|---|
| Vampire Survivors (1794680, 20/10/2022, 254 636) | déplacement seul, tir automatique, une carte parmi trois | puissance qui explose, évolutions | « shallow manufactured addiction delivered through progression induced dopamine hits » https://steamcommunity.com/id/ckx78nt1/recommended/1794680/ |
| Brotato (1942280, 23/06/2023, 116 622 ; rang 96 des plus joués) | arène, vagues chronométrées, boutique | objets qui changent la partie | « Monsters scales too fast. It quickly become a game of "who gets one-shotted first" » https://steamcommunity.com/profiles/76561198060420984/recommended/1942280/ |
| Halls of Torment (2218750, 24/09/2024, 31 211) | vue 3/4, butin, classes | retour des coups, méta-progression | « once you get a couple levels the game borderline plays itself for 20-30 mins » https://steamcommunity.com/id/garethmagis/recommended/2218750/ |
| Soulstone Survivors (2066020, 17/06/2025, 25 960) | vue du dessus, sorts, classes | quantité de contenu | « an extremely game-breaking bug … will, basically, reset your save back to 0 » https://steamcommunity.com/profiles/76561198061544877/recommended/2066020/ |
| Deep Rock Galactic: Survivor (2321470, 17/09/2025, 47 070) | survivors-like 3D, classes | ambiance, cadence | « the grindy, slow, repetitiveness hit like a brick » https://steamcommunity.com/id/we3bus/recommended/2321470/ |

Part positive récente (pages Steam du 08/12/2026, évaluations en anglais, part positive des 30 derniers jours ; ce n'est pas
une mesure de rétention, que Steam ne publie pas, mais un indice de satisfaction actuelle) :
Vampire Survivors 98 % sur 1 902 évaluations ; Brotato 92 % sur 3 407 ; Halls of Torment 91 % sur 187 ; Soulstone 89 % sur 76 ;
Deep Rock Galactic: Survivor 83 % sur 457. Deux autres jeux du genre sont sortis du tableau parce que leurs reproches n'ont
pas pu être sourcés : Death Must Die (2334730, 72 % sur 51 évaluations anglaises récentes) et 20 Minutes Till Dawn (1966900,
visée manuelle, 67 % sur 80). Le 08/12/2026 l'adresse `store.steampowered.com/appreviews/<appid>` renvoie une redirection
(302, corps vide) depuis le serveur : aucun reproche n'est donc cité sans lien lu. La tâche « Étude » du jalon 0a lira leurs
évaluations sur le Mac et les ajoutera à l'issue. Les deux ont une part positive récente plus basse malgré une visée
manuelle ou des classes : la visée seule ne suffit pas, d'où l'abri derrière les troncs (§2). Slay the Spire est retiré
du tableau (hors genre).

(Soulstone Survivors : l'identifiant 1895410 de la version 2 était faux, corrigé en 2066020.)

**Classements web et mobile** (le jeu vise le navigateur et le téléphone) : la page `poki.com/en/survival` relevée le 08/12/2026
(liste brute dans `docs/sources/poki_survival_2026-12-08.txt`, ordre d'affichage de la page, pas un classement officiel) montre des
jeux de survie et de construction (survival-builder, ragdoll-king-survivor, fantasy-sandbox, blocky-universe) : le web
récompense la construction rapide plus que la horde seule, ce qui appuie les relais (§2, point 5). `crazygames.com/t/survival` renvoie 404 et
l'App Store comme Google Play ne sont pas lisibles depuis le serveur le 08/12/2026 : l'étude du Mac relève ces trois
classements et au moins 10 évaluations négatives par titre, puis écrit les reproches récurrents ; le dossier ne passe pas à la porte 2 sans cette note.
Le reproche cité par jeu est un exemple, pas une synthèse.

Ce que les reproches imposent à Cinderwick : fin de partie passive (Halls of Torment, Vampire Survivors) → l'attaque est
commandée et le cône doit être tourné en permanence ; difficulté qui monte trop vite (Brotato) → courbe mesurée par
simulation ; sauvegarde perdue (Soulstone) → sauvegarde versionnée, export/import, test de migration ; grind des
déblocages (Deep Rock Galactic: Survivor) → coût du dernier déblocage plafonné (voir §4), aucun palier à +1 %.

## 1 bis. Choix du genre, comparé à la survie et fabrication

Données Steam du 08/12/2026 (`GetMostPlayedGames`, réponse brute jointe) : Terraria rang 26 (pic du jour 32 858, 607 192
évaluations toutes langues, 97 % positifs), Valheim rang 54 (pic du jour 37 269, 277 174 évaluations, 94 %), Brotato rang 96 (pic
du jour 17 122). **Pourquoi le rang 54 a un pic plus haut que le rang 26** : la réponse a `rollup_date` 2026-12-07 et un champ
`last_week_rank` ; le champ `peak_in_game` est le pic d'une seule journée, alors que le rang résume la semaine. Dans les 100 lignes
jointes, 48 paires voisines ont un pic décroissant à l'envers du rang : le rang n'est pas trié par ce pic, ce qui explique
le cas sans contradiction de données. La survie et fabrication retient bien (grandes bases de joueurs, 94 à 97 % positifs),
et l'utilisateur cite Minecraft. **Arbitrage demandé à l'utilisateur (Q-600)** : la méthode dit que l'agent retient le
genre de plus forte rétention, mais Steam ne publie aucune rétention ; l'agent propose le survivors-like pour le premier jeu
et la survie et fabrication pour le second ; sans réponse, ce choix tient. Les raisons mesurables du choix : (1) un monde modifiable demande un maillage en blocs mis à jour en continu (`godot_voxel` utilise
des threads, indisponibles dans l'export web sans threads exigé par la méthode) ; (2) la boucle de partie de 2 à 3
minutes et la durée de 20 heures sont atteintes plus sûrement par une boucle d'arène que par un monde ouvert à
construire. Le genre survie et fabrication reste le candidat du **deuxième jeu**, qui ne démarre qu'après la publication
de celui-ci (méthode).

## 2. Concept, décision, originalité

**Concept** : le porteur d'une lanterne dont le rayon est sa vie. **Vocabulaire** : le « rayon de vie » est la distance en mètres
de lumière qui entoure le porteur (8 m au départ, 1 m = fin de partie) ; il est distinct de la portée du cône (8 m) et de son angle (50°).
Une lanterne comme « Lanterne pulsante » fait osciller le rayon de vie entre 5 et 11 m : les contacts d'ombres retirent 0,5 m
au rayon *courant*, donc l'oscillation change le moment du danger, pas la règle de fin. L'idée d'une lumière qui protège existe (Alan Wake,
Don't Starve) : ce qu'on ajoute, c'est ce qui suit.
1. **Cône orienté** (souris, stick droit, doigt) : le joueur vise, il ne subit pas un tir automatique.
2. **Éclat** (tenir le bouton) : le cône brûle quatre fois plus fort ; tant qu'on tient, le rayon de vie baisse de 1,0 m par
   seconde (une seconde d'Éclat coûte 1,0 m) ; le rayon ne se regagne qu'à 0,15 m par seconde et seulement hors contact et
   hors Éclat, soit 6,7 secondes de répit pour chaque seconde d'Éclat. Éclat ne se lance pas sous 2 m de rayon. Le coût est donc
   réel : trois secondes d'Éclat de suite retirent 3,0 m des 8 m de départ.
3. **Les arbres coupent la lumière** : derrière chaque tronc, une zone d'ombre où les ombres avancent sans être brûlées,
   et un abri où la lanterne ne baisse pas. Le placement par rapport au décor devient la décision. **Parade au
   campement, valable dès la nuit 1** : un abri protège 6 s d'occupation continue, puis le tronc se couvre de cendres et
   l'abri disparaît 15 s ; les ombres contournent un tronc occupé (elles prennent le côté éclairé) ; le rayon se regagne
   à 0,15 m/s partout, y compris à l'abri, donc rester ne rapporte rien.
4. **Fusions qui dépendent de l'ordre de prise**, affichées sur la carte (voir plus bas).
5. **Relais (mécanique signature : la lumière change la carte pour toute la nuit)**. Le joueur plante un relais contre un
   tronc pour 8 braises (6 au plus par nuit). Un relais éclaire un cercle de 4 m en permanence, où les ombres brûlent à 3 points
   par seconde sans que le joueur soit là, et il a 40 points de vie (les « rongeuses », 1 ombre sur 6 dès la vague 2,
   le visent en priorité). **Deux relais à moins de 6 m forment un fil de lumière** : toute ombre qui le traverse prend
   20 points. La carte de la nuit se construit donc : où planter, quels relais relier, quel tronc garder pour s'abriter.
   Le relais est aussi la parade au campement : le joueur n'a plus de raison de rester dans un abri, il doit aller poser,
   défendre et relier. Lien avec Alan Wake : lui brûle l'ombre avec un faisceau tenu à la main ; ici le faisceau est le moyen de
   gagner du temps pour construire une défense qui dure toute la nuit (famille « tower defense » à la « Dungeon Defenders » dans un
   survivors-like) ; aucun jeu de la liste du §1 ne mêle les deux (à vérifier sur le Mac dans l'étude).

Concurrents à visée manuelle : 20 Minutes Till Dawn (visée) et l'option de visée de Halls of Torment. Cinderwick s'en
distingue par l'abri (point 3) et par le rayon-vie (point 2) : ni l'un ni l'autre n'y existe.

**Boucle courte, chiffrée** (valeurs de départ, ajustées par la simulation) : le porteur marche à 4,0 m/s ; une ombre
simple a 24 points de vie et avance à 2,2 m/s ; le cône (angle 50°, portée 8 m) inflige 12 points par seconde, 48 avec
Éclat : une ombre brûle en 2,0 s, ou 0,5 s avec Éclat. Une ombre qui touche le porteur retire 0,5 m de rayon ; le rayon
regagne 0,15 m par seconde hors contact, démarre à 8 m, la partie finit à 1 m. Une ombre brûlée laisse une braise
(valeur 1) qui s'attire à 2 m. Une braise ramassée donne 1 point d'expérience ; la carte arrive à 12 points au début.

**Cartes (42)** : six marques (flamme, givre, vent, orage, floraison, os) × 7 cartes par marque : 3 améliorations
chiffrées (dégâts, portée, angle), 2 modificateurs d'Éclat, 1 aura passive, 1 compagnon (petite lueur qui brûle seule).
Chaque carte est un enregistrement de `data/cartes.json` (nom, marque, type, valeurs par niveau 1 à 3, texte court).
**18 cartes de départ** : les marques flamme, givre et vent, 6 cartes chacune (3 améliorations, 2 modificateurs
d'Éclat, 1 aura) ; leur compagnon (3 cartes) et les 3 autres marques (21 cartes) forment les 24 cartes des 12 paquets du
foyer. Dès la nuit 1, le joueur peut donc bâtir autour d'un feu qui se propage (flamme), d'un contrôle (givre) ou d'une
mobilité (vent) ; chaque marque a 3 améliorations et 2 modificateurs d'Éclat, donc 3 axes différents de build. Test de
données : les 18 cartes de départ forment au moins 3 builds qui diffèrent d'au moins 4 cartes.
**Fusions** : 15 paires de marques ; une fusion a un effet de base identique dans les deux ordres et un bonus qui
dépend de l'ordre (30 bonus), affiché par deux icônes et une flèche (« flamme puis vent : le feu se propage » ; « vent
puis flamme : le feu dure plus longtemps »). Chaque bonus a un test qui prend les deux cartes dans l'ordre.

## 2 bis. Les 30 premières secondes et le tutoriel jouable

Aucun texte avant la première action. 0 à 3 s : le porteur est déjà dans la forêt, la lanterne allumée, une ombre simple entre
dans le cône à 6 m ; le seul texte est une icône de souris (ou de stick, ou de doigt) qui tourne le cône. 3 à 10 s : l'ombre
brûle en 2,0 s, 12 points par seconde (§2), éclats et son de brûlure ; une braise vole vers le porteur. 10 à 20 s : trois ombres
arrivent de côtés différents ; un tronc est mis en valeur par une lueur ambre sur l'abri. 20 à 30 s : le bouton d'Éclat
apparaît quand 3 ombres sont dans le cône, avec le coût (1,0 m) montré sur le rayon ; la première carte (parmi trois) arrive à
12 braises, vers 40 s. Le tutoriel est cette première nuit de la région 1, jouable, sans écran de règles. La capture
« en jeu » prise 5 s après le départ montre déjà une ombre dans le cône. Mesure : temps avant la première action du joueur
≤ 3 s, relevé par le mode essai.

## 3. Boucles, modes, rendez-vous

- **Courte** : voir §2.
- **De partie (2 à 3 minutes)** : une **vague** ; une nuit = quatre vagues + un boss, environ 10 à 12 minutes. Carte à
  chaque fin de vague ; fin de nuit : lever du jour ou lanterne éteinte, avec « presque réussi ».
- **Longue (semaines)** : le foyer (braises gardées → déblocages), Veilles, défi du jour, série, succès.
- **Trois modes** : **Campagne** (18 nuits) ; **Nuit sans fin** (vagues qui montent sans limite, record personnel,
  une graine par partie) ; **Défi du jour** (même graine pour tous, calculée sur la date UTC).
- **Objectif visible à tout instant** : barre de braises vers la prochaine carte (haut) ; prochain déblocage du foyer et
  braises manquantes (bas).
- **Rendez-vous de la semaine** : la graine de la semaine (numéro de semaine ISO) donne la même nuit à tous ; le code de
  partage contient la graine et le journal des entrées, et se **vérifie en le rejouant** (rejeu identique à graine
  égale) : un code truqué ne se rejoue pas.
- **Classement hebdomadaire sans serveur et sans triche** (porte 3) : le joueur copie son code de partage (graine de la
  semaine + journal des entrées) dans une issue « Classement <semaine> » du dépôt ; un workflow GitHub rejoue chaque code avec le
  même moteur de règles, sans écran, refuse un code qui ne se rejoue pas à l'identique ou dont le score ne correspond pas, et
  ajoute les 100 meilleurs (pseudonyme choisi, aucune donnée personnelle) à `data/classement/<semaine>.json`, publié par
  GitHub Pages et lu par le jeu. Un score local falsifié est donc refusé par le rejeu. Le bouton « Envoyer au classement » du jeu ouvre l'issue
  déjà remplie (adresse `issues/new` avec titre et code préremplis) : un clic pour un joueur connecté à GitHub, et sinon le
  joueur garde le texte de partage. Livré au jalon 6d ; test : un code modifié d'un octet ne se rejoue pas.
  **Déterminisme, prouvé dès le jalon 0b** : les règles de `scripts/rules/` n'utilisent que des entiers (positions en
  millimètres, angles en centièmes de degré avec table de sinus entière, temps en images fixes de 1/60 s) et aucune
  fonction de flottants ; un test rejoue 1 000 parties enregistrées et compare le hachage de l'état final sur Godot sans écran
  (CI) et sur l'export web (Mac) ; un hachage différent bloque le jalon 0b. Le joueur partage aussi un texte « Cinderwick 2026-12-08 : nuit 3, 41 braises, code XXXX ».
- **Série de jours sans pression** : +1 par jour où une nuit est finie ; **2 jours de grâce par semaine glissante**
  (ils sont consommés tout seuls) ; au-delà, la série retombe d'un palier (3, 7, 14, 30), jamais à zéro ; le record de
  série reste affiché. Aucune notification, aucun message d'urgence.
- **Succès (30)** : 8 de campagne, 8 de fusions, 6 de lanternes, 4 de Veilles, 4 de maîtrise ; liste dans
  `data/succes.json` avant le jalon 5.

## 4. Durée de vie : contenu listé, tableau calculé, objectif 20 heures

**Définitions.**
- **Lanterne héritée (12)** : la lanterne choisie au départ d'une nuit ; chacune change une règle (« Lanterne pulsante » :
  rayon qui oscille entre 5 et 11 m ; « Lanterne jumelle » : deux cônes de 30° ; « Lanterne lente » : portée 12 m, vitesse
  du porteur 3,0 m/s, etc.). Une est offerte, 11 se débloquent.
- **Épreuve de lanterne (12)** : un défi écrit, un par lanterne, avec une règle et un objectif chiffré (« survivre 4
  minutes avec un cône de 20° »), jouable après le déblocage de la lanterne.
- **Veille (20)** : un niveau de difficulté choisi après une victoire ; la Veille k ajoute UNE règle écrite et garde celles
  des Veilles 1 à k-1 (ombres plus rapides, braises plus rares, abris qui s'effritent…) : les Veilles s'empilent, donc
  une nuit rejouée en Veille 10 se joue autrement qu'en Veille 1.
- **Variantes de nuit** : chacune des 18 nuits a 3 variantes (événement de nuit parmi 14 écrits : procession, pluie de
  cendres, brume épaisse…) : 54 nuits jouables distinctes.

**Défis écrits, sans graines ni Veilles : 50** = 18 nuits + 6 boss (trois phases) + 12 épreuves de lanterne + 14 défis
d'événement. Un défi d'événement n'est pas le simple modificateur de nuit : c'est un objectif chiffré à part, avec sa
récompense (« traverser la procession sans perdre plus de 2 m de rayon », « brûler 40 ombres pendant la brume épaisse
sans Éclat »), jouable depuis le foyer après avoir vu l'événement ; les 14 événements de nuit restent des modificateurs
dans les 54 variantes, et les 14 défis sont écrits en plus dans `data/defis.json`. Le jalon 6 vérifie par test qu'il y a 50
entrées distinctes, chacune avec un objectif chiffré.
Avec les 54 variantes, les 20 Veilles empilables, le sans fin et le défi du jour, une nuit rejouée n'est jamais « à
l'identique » : les builds changent aussi (42 cartes, 30 bonus de fusion). Variété du sans fin et du défi du jour :
métrique du jalon 0c, au moins 90 % de configurations de vague distinctes sur 1 000 graines.

**Les 45 déblocages du foyer** (le k-ième coûte 40 + 5k braises, soit 45 × 40 + 5 × 1 035 = 6 975 au total ; dernier :
265 braises, soit environ 2 nuits de victoire de la région 6 (130 braises chacune) : jamais de palier à +1 %, jamais de grind sans nouveauté) : 11 lanternes (rangs 1 à 11) ; 12 paquets de 2 cartes, soit 24 cartes qui entrent dans le tirage (rangs 12 à 23) ;
5 régions 2 à 6 (rangs 24 à 28) ; 4 règles de jeu : Éclat long, abri renforcé, second emplacement de compagnon, relance de
carte (rangs 29 à 32) ; 5 décors du foyer (rangs 33 à 37) et 8 relais spéciaux (miroir, ressort, braise lente, cloche, etc.,
rangs 38 à 45), chacun avec sa règle écrite. **40 sur 45 changent la façon de jouer** (lanternes, cartes, régions,
règles, relais) ; les 5 décors du foyer sont les seuls cosmétiques.

Braises par nuit : victoire 60 à 130 selon la région, défaite environ 45 % de la victoire ; taux de victoire visé 85 %
(nuits 1 à 3), 60 % (4 à 9), 40 % (10 à 18) ; défaite 7 minutes, victoire 12 minutes.

| Tranche | Somme des coûts | Braises moyennes par nuit | Nuits | Durée moyenne par nuit | Heures |
|---|---|---|---|---|---|
| Déblocages 1 à 10 | 675 | 55 | 12 | 11 min | 2,2 |
| 11 à 30 | 2 850 | 75 | 38 | 10 min | 6,3 |
| 31 à 45 | 3 450 | 85 | 41 | 9,5 min | 6,5 |
| Total campagne | 6 975 | | 91 | | 15,0 |

Environ 40 % de ces nuits sont des nuits rejouées (la durée vient alors des Veilles empilées et d'autres lanternes, pas de
la répétition à l'identique : une règle de plus à chaque Veille). Ces 91 nuits se jouent sur 54 variantes et à des Veilles croissantes (les déblocages de lanternes et de régions les
ouvrent au fil du temps, donc environ 1,7 passage par variante, chacun avec une lanterne ou un build différents). À quoi
s'ajoutent 12 épreuves × 10 min = 2 h et 20 Veilles × 12 min = 4 h : total 21 heures. Ces chiffres sont des cibles ; la
PR d'équilibrage du jalon 0c les mesure sur 1 000 parties par stratégie et publie l'écart.

## 4 bis. Les six régions

| Région | Environnement et palette | Ennemis propres | Événement signature | Musique (candidate à écouter au jalon 1b) |
|---|---|---|---|---|
| 1 Forêt | troncs serrés, brume bleue | ombres simples, rôdeurs | procession | « Dark Forest Theme » (cynicmusic, CC0) https://opengameart.org/content/dark-forest-theme |
| 2 Marais | eau basse, lueurs vertes | ombres qui glissent dans l'eau | brume épaisse | « Swamp Theme Loop » (beardalaxy, CC0) https://opengameart.org/content/swamp-theme-loop |
| 3 Cimetière | stèles, lueur pâle | revenants (se relèvent une fois) | cloche (étourdit le cône 1 s) | « Haunted Graveyard » (tamesu, CC0) https://opengameart.org/content/haunted-graveyard |
| 4 Falaises | roche, vent, abris rares | ombres volantes | rafales (poussent le porteur) | « Winter Wind » (wipics, CC0) https://opengameart.org/content/winter-wind (nappe de vent) ; « Battle! (Rocky Cliffs) » (umplix, CC0) https://opengameart.org/content/battle-rocky-cliffs sert de couche de tension |
| 5 Ruines | murs bas, braises au sol | ombres blindées (cône de côté) | effondrement d'un abri | « Ruined City Theme » (cleytonkauffman, CC0) https://opengameart.org/content/ruined-city-theme ; repli « Village Ruins » (isaiah658, CC0) https://opengameart.org/content/village-ruins |
| 6 Glacier | glace, aurore froide | ombres qui gèlent le rayon | pluie de cendres | « Icy Realm - (Seven and Eight) » (cynicmusic, CC0) https://opengameart.org/content/icy-realm-seven-and-eight ; repli « Fields of Ice » (jonathan-so, CC0) https://opengameart.org/content/fields-of-ice |

Les six pistes sont choisies et leur licence est lue sur la page de chacune le 08/12/2026 (mention « CC0 » présente sur les
six pages ; la recherche était filtrée sur la licence CC0). **Ce qui n'a pas pu être fait ici : les écouter** (aucune sortie
audio sur le serveur) ; la tâche « Étude » du jalon 0a les fait écouter sur le Mac, et l'utilisateur les valide au jalon 1b
(`jeux/valides.txt`). Une piste refusée à l'écoute est remplacée par son repli, ou par une autre piste CC0 d'artiste
identifié (Kenney « Music Jingles » pour les jingles) ; **couche de boss** : « Boss Battle Music » (subspaceaudio, CC0)
https://opengameart.org/content/boss-battle-music ; **couche de percussion** (vague 3 et plus) : « Battle! (Rocky Cliffs) »
(CC0). « Battle Theme A » (cynicmusic) est écartée : sa page cite plusieurs licences (CC-BY, CC-BY-SA, CC0), donc ambiguë. Un
repli CC0 par région (« Creepy Forest (F) » est écartée pour la même raison : CC0 et OGA-BY) reste à choisir à l'écoute sur le Mac ; **aucune musique n'est synthétisée par script** : l'ambiance vient de
vraies compositions. Aucune piste n'entre dans le jeu sans titre, auteur, lien et licence dans `CREDITS.md`.

## 5. Éthique

Interdits : argent réel, énergie ou attente forcée, fausse urgence, publicité, collecte de données personnelles.

## 5 bis. Accessibilité (porte 4)

- Contraste d'au moins 4,5:1 pour chaque texte et chaque icône d'interface, en thème clair et en thème sombre des menus, vérifié
  par un test sur les couleurs du thème et par la vérification du Mac.
- **L'information ne passe jamais par la couleur seule** : chacune des six marques de carte a une forme d'icône et un nom
  écrit (flamme, givre, vent, orage, floraison, os) en plus de sa teinte ; les abris sont signalés par un contour en plus de la lueur.
- **Mouvement réduit** (`prefers-reduced-motion` relayé par `JavaScriptBridge`, option dans les menus) : plus de tremblement de
  caméra, brume et particules réduites de moitié, aucun clignotement au-dessus de 3 Hz.
- **Pause** à tout moment (touche, bouton, perte de focus de la page), tous les sons coupés ; reprise en un geste.
- **Tactile** : à gauche un joystick virtuel de déplacement ; à droite une zone de visée qui oriente le cône par glisser ; le
  bouton d'Éclat est un grand bouton (au moins 64 px) sous le pouce droit, **tenu** pendant la visée. Option « visée assistée » :
  le cône se tourne seul vers l'ombre la plus proche dans 120°, ce qui laisse un seul pouce pour viser à qui ne peut pas
  tenir deux commandes ; l'assistance est notée dans le code de partage et séparée au classement.
- Français et anglais dès la première version ; taille du texte réglable (100, 125, 150 %).

## 5 ter. Chargement et hors ligne (porte 4)

Un export web de Godot dépasse 2 s à froid : la porte 4 (« chargement initial sous 2 secondes ») ne peut pas être tenue
au premier chargement. **Dérogation demandée (Q-602)** : premier chargement à froid de 15 s au plus sur une connexion 4G
rapide, avec un écran de chargement qui joue déjà (la lanterne s'allume et suit le pointeur) ; les chargements suivants sous 2 s
depuis le cache d'un service worker, et le jeu est jouable hors ligne après la première visite. Mesure au jalon 0a : taille compressée
(brotli) du `.wasm` et du `.pck`, relevée sur le Mac et écrite dans l'issue ; **cible : moteur et données de jeu de
25 Mo compressés au plus pour la première nuit**, les autres régions se téléchargent à l'entrée de la région. Sans réponse de l'utilisateur,
les mesures décident et le plan est mis à jour.

## 6. Immersion, rendu, art, son, performance

**Rendu** : moteur de rendu **Compatibilité** (le seul des trois rendus de Godot 4 que l'export web accepte, avec ou sans threads). Donc : brouillard de profondeur
(`Environment.fog`) et non volumétrique, `CPUParticles3D` pour braises et brume, une seule lumière avec ombres (la
lanterne, ombre à 1 024 px), les autres lumières sans ombre ni plus de 4 visibles.

**Ennemis** : 150 au plus à l'écran, dans un `MultiMeshInstance3D` ; l'animation est un balancement dans le shader de
sommets (sinus décalé par instance), sans squelette ni texture d'animation, ce qui convient à des **ombres sans membres** ;
les ennemis à membres (rôdeurs, revenants, boss) ont un squelette et des animations réelles (Quaternius ou Kenney, CC0),
au plus 12 à l'écran. Repli mesuré : sous 45 images par seconde pendant 5 s, ombres coupées, puis plafond à 80 ennemis.

**Porteur** : modèle **squelettique** avec animations de marche, de course, de coup reçu et de lanterne levée, cherché d'abord
chez Kenney (« Animated Characters », CC0) puis Quaternius (CC0), licence lue sur la page avant ajout ; si aucun modèle
convient dans le noir, le porteur est modélisé pour le jeu avec un squelette réel (importé de Blender), jamais un balancement de shader.
**Éclairage** : la lanterne est l'unique lumière à ombre (1 024 px) ; troncs et abris reçoivent en plus jusqu'à 8
`OmniLight3D` sans ombre (braises au sol, lueurs d'abri), plus un éclairage cuit (`LightmapGI`) pour les décors fixes de
chaque région, mesuré en images par seconde au jalon 0b.

**Direction artistique** : palette braise #FF7A1A, ambre #FFC266, nuit #0B0F1A, brume #1B2A3A ; formes low-poly de Kenney
(Nature Kit, Graveyard Kit, Survival Kit) teintées ; ennemis dessinés pour le jeu (formes simples, yeux ambre).
**Lisibilité dans le noir, critère chiffré** : sur la capture « en jeu », le contraste de luminance entre une ombre et le sol
derrière elle est d'au moins 3:1 (mesuré en pixels) et le cône reste distinct du sol à 8 m ; la capture est mise à côté d'une
capture de Halls of Torment et de Deep Rock Galactic: Survivor, prises sur le Mac, avant le jalon 1a.
**Capture de contrôle avant le jalon 1a** : une scène d'essai (arbres Kenney, lumière, brume) en 390 × 844 et 1440 × 900 ;
si le style ne lit pas dans le noir, bascule vers Quaternius (CC0) pour les modèles.

**Son** : effets Kenney « Impact Sounds », « Interface Sounds » et « RPG Audio » (CC0), un par action : coup de cône,
brûlure d'ombre, Éclat (début, boucle, fin), braise ramassée, carte choisie, fusion, niveau, dégât reçu, boss, fin de
nuit. **Musique adaptative** : une base (nappe) par région plus deux couches (percussion à partir de la vague 3, boss)
mélangées par `AudioStreamSynchronized`, donc la musique suit la tension. Chaque morceau CC0 d'OpenGameArt est inscrit
dans `CREDITS.md` (titre, auteur, lien, licence) **avant** d'être ajouté ; aucun morceau n'est cité ici tant qu'il n'a
pas été écouté et sa licence lue sur sa page.

**Commandes** : clavier-souris, manette, tactile (joystick virtuel à gauche, zone de visée à droite, bouton Éclat),
portrait et paysage.

## 7. Bases libres (sorties brutes de l'API GitHub, 08/12/2026)

| Base | spdx_id | pushed_at | archived | Apport au genre | Décision |
|---|---|---|---|---|---|
| KenneyNL/Starter-Kit-3D-Platformer | MIT | 2026-03-12 | false | contrôleur, sons, particules, assets | Assets et réglages de contrôleur seulement (pas de horde ni de vue du dessus) |
| KenneyNL/Starter-Kit-FPS | MIT | 2026-03-12 | false | ennemis, projectiles | Étudiée pour la structure des ennemis, non retenue |
| ramokz/phantom-camera | MIT | 2026-12-06 | false | caméra à suivi doux | Retenue |
| Maaack/Godot-Game-Template | MIT | 2026-12-04 | false | menus, options, pause, crédits | Retenue |
| godot-gdunit-labs/gdUnit4 | MIT | 2026-12-07 | false | tests sans écran | Retenue |
| abarichello/godot-ci | MIT | 2026-10-20 | false | export web | Retenue |
| godotengine/godot-demo-projects | MIT | 2026-11-25 | false | références de rendu et d'instances | Référence |
| gdquest-demos/godot-4-3D-Characters | NOASSERTION | 2026-11-12 | false | personnages | Écartée (licence indéterminée) |

**Recherche de bases de horde et de vue du dessus sous Godot (08/12/2026)** : `github_quotidien.py recherche search/repositories`
(`topic:godot topic:survivors-like`, `topic:godot4 survivors`, `topic:godot topic:roguelike topic:3d license:mit`) ; sorties brutes dans
`docs/sources/github_depots_2026-12-08.json`. Candidats sous licence MIT, non archivés, poussés depuis moins de 5 mois :

| Candidat | spdx_id | Étoiles | Poussé | Ce qu'il apporte | Décision |
|---|---|---|---|---|---|
| Mocas-12/no-survivor-game | MIT | 35 | 2026-11-09 | survivor Godot 4 exporté pour le web (démo jouable en ligne), 54 cartes, mode sans fin, tests automatiques (632 assertions), 115 fichiers .tscn et .gd ; 2D en vaisseaux | Étude de structure (export web, cartes, pause, tactile) ; mise en garde : son README annonce environ 77 Mo de données plus 40 Mo de moteur au premier chargement, contre notre cible de chargement sous 2 s (porte 4), donc nous mesurons notre export avant de copier une habitude |
| skytek-dotcom/godot-4-survivors-like-workbooks | MIT (art dans LICENSE-ART.md) | 0 | 2026-11-04 | projets finis pour 11 chapitres de deux cours de survivors-like, 292 fichiers | Référence d'écriture de la horde ; licence de l'art lue fichier par fichier avant tout emprunt |
| Unwin41/shiftborn | MIT | 0 | 2026-11-08 | survivors-like Godot 4.7 avec CI, tests, CREDITS.md | Référence de la CI et des tests gdUnit4 |
| wnsrn3436/open-game-works-game-iso-survivors | NOASSERTION | 0 | 2026-11-09 | horde isométrique 3D (564 fichiers) | Écarté : licence indéterminée |

Aucune de ces bases n'est une horde 3D vue du dessus sous licence claire et prête à reprendre : la horde 3D reste écrite pour le jeu à partir
des exemples officiels d'instances de `godot-demo-projects`. **Essai réel de trois démos, avant tout code** (méthode, issue
« Conception ») : impossible depuis le serveur (aucun navigateur, aucun moteur) ; la tâche « Étude » de l'issue de conception, sur
le Mac, essaie la démo en ligne de no-survivor-game, `Starter-Kit-3D-Platformer` et une démo 3D de `godot-demo-projects`, et note
dans l'issue ce qui a été ressenti. **Exception écrite à la porte 0 « partir d'une base » (Q-603, à faire accepter par l'utilisateur)** : le cœur du jeu (cône, occlusion
par les troncs, relais) n'existe dans aucune base libre trouvée ; sont repris : le menu, les options et la pause (Maaack/Godot-Game-Template), la caméra
(phantom-camera), les tests (gdUnit4), l'export (godot-ci), les assets (Kenney, Quaternius) ; la horde et les règles sont écrites
pour le jeu. **Le dossier ne passe pas à la porte 2 sans cette note** ; la méthode demande l'essai
avant le choix, donc le choix de la base de la horde reste ouvert jusqu'à elle (décision actée par une PR de plan).

## 8. Écart avec la porte 6

Jeu Godot exporté par la CI GitHub : la section « Un seul grand jeu, avec Godot 4 » de la méthode prévaut sur « HTML/CSS/JS
sans construction ». Le contrat de partie (`data-action="commencer"`, `jouer`, `rejouer`, `data-etat="fin"`) est posé
en mode `?essai=1` par `JavaScriptBridge` (méthode, « Contrat d'essai »).

## 9. Qualité et couverture (hors chemin critique)

Règles pures dans `scripts/rules/*.gd`. **Chemin critique** : un test gdUnit4 (`tests/test_couverture_fonctions.gd`) liste par
réflexion chaque fonction publique de `scripts/rules/` et exige un test qui la nomme (couverture de fonctions) ; il est
posé au jalon 0a. **Hors chemin critique** : `tools/couverture.py` (un compteur par ligne dans une copie, gdUnit4 sans
écran, échec sous 100 %), avec ses propres tests (`tests/test_couverture.py` : un script dont une ligne n'est pas
couverte doit échouer), livré au jalon 0c ; tant qu'il n'est pas validé, le README ne promet que la couverture de
fonctions. Autres contrôles : `gdlint`, `gdformat --check`, intégrité des données, parties simulées (1 000 par
stratégie), rejeu identique à graine égale, clés de traduction identiques FR/EN, export web sans threads.

## 10. Jalons (chacun jouable ou vérifiable ; durées en passages de travail)

Correspondance avec les jalons de la méthode : 0a à 0c = prototype (porte 2) ; 1a à 1c = jalon 1 ; 2 = jalon 2 ; 3 à 5 =
jalon 3 ; 6 = jalon 4 ; 7 = jalon 5.

- **0a Squelette et CI** (4 passages) : projet Godot, CI (gdlint, gdformat, gdUnit4 sans écran), couverture de fonctions,
  essai des démos sur le Mac, capture de contrôle du style.
- **0b Prototype en formes simples** (6 passages) : porteur, cône orienté, Éclat, ombres, braises, une carte parmi trois ;
  **horde mesurée sur l'export web dès ce jalon** : 150 ennemis en `MultiMeshInstance3D`, collisions par grille spatiale
  (cellules de 2 m, aucun moteur physique pour les ombres), occlusion par les troncs calculée sur cercles (test d'angle
  et de distance contre les troncs de la cellule, jamais de rayon physique) ; images par seconde mesurées sur le Mac
  (390 × 844 et 1440 × 900) **et sous un étranglement du processeur de 6 fois (outils de développement du navigateur du Mac),
  qui sert d'appareil d'entrée de gamme tant que l'utilisateur ne donne pas un vrai téléphone (Q-601)** ; critère : 60 images par
  seconde avec l'étranglement et 150 ennemis (porte 4), sinon le plafond du §6 baisse (80, puis 50, puis 30 ennemis) et
  le plan est mis à jour.
- **0c Simulation et équilibrage** (5 passages) : 1 000 parties par stratégie, variété des graines, instrumenteur de
  couverture par ligne.
- **1a Première nuit habillée** (5 passages) : forêt, personnage, caméra, ciel, brouillard, lumière.
- **1b Son, menus, textes** (5 passages) : musique, effets, menus, pause, français et anglais.
- **1c Tactile et export** (4 passages) : joystick, portrait/paysage, export web sans threads, GitHub Pages, mode essai.
- **2 Boucle de nuit complète et relais** (19 passages, dont 4 pour les relais et les rongeuses) : quatre vagues, fin de nuit, boss de la région 1 (5 passages, chaque phase a son comportement, son équilibrage et
  sa musique).
- **3 Foyer et sauvegarde** (8 passages) : braises gardées, 10 déblocages, sauvegarde versionnée, export, import, migration.
- **4 Régions 2 et 3** (20, dont 2 boss à 5 passages) ; **5 Régions 4 à 6** (29, dont 3 boss à 5 passages) ; **6a Lanternes et épreuves** (10) ; **6b Veilles empilables** (8) ;
  **6c Défi du jour, série, graine de la semaine, code de partage vérifié par rejeu** (8) ; **6d Classement hebdomadaire
  par workflow de rejeu** (6) ; **6e Succès (30) et défis d'événement (14)** (8) ; **6f Nuit sans fin et variété des graines** (8) ;
  **7 Finition** (8). Les jalons 6a à 6f valent ensemble 48 passages au lieu des 12 d'avant, jugés irréalistes.

Un jalon n'est pas annoncé et le suivant ne commence pas avec un défaut ouvert. Seul l'utilisateur valide un jalon
(`jeux/valides.txt`).

## 11. Circuit

Plan par jalon (`docs/plans/jalon-<n>.md`) relu par Opus, une tâche du plan par PR, 8/10 exigé, aucune décision de
conception en codant.
