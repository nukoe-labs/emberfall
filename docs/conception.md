# Cinderwick (dépôt `emberfall`) : dossier de conception, version 7

Jeu 3D en temps réel sous Godot 4, genre **survie et fabrication dans un monde de blocs, à la Minecraft**. Le joueur
pilote un porteur de lanterne : il récolte, fabrique, construit un refuge et des chaînes de lumière, et traverse six
biomes dont les nuits laissent sortir des ombres que seule la lumière arrête. Dépôt public sous licence MIT. Ce dossier
précède toute ligne de code (porte 1 de `METHODOLOGIE_JEUX.md`).

**Décision de l'utilisateur du 14/12/2026** (`FAIT.md`, ligne 3 : « emberfall: ok », choix (b)) : le genre est « survie et
fabrication, à la Minecraft ». Les versions 1 à 6 (survivors-like, puis survivors-like avec la fabrication reportée au
second jeu) sont abandonnées ; elles restent dans l'historique de la branche `docs/conception-v6`. La question Q-600
(genre) est donc tranchée par l'utilisateur ; les questions Q-609 (chargement) et Q-610 (export sans threads) ne le
sont pas : ce sont des **risques** traités en §8, avec parade et plan B.

**Nom** : titre de travail **Cinderwick**, nom de code du dépôt `emberfall`. Le 08/12/2026 la recherche Steam sur
« Emberfall » rendait quatre titres, la recherche « Cinderwick » aucun. Les registres de marques, l'App Store et Google
Play ne sont pas consultables d'ici : voir « Points en attente ». Aucune annonce avant `jeux/valides.txt`.

## 1. Succès mondiaux du genre, sources relevées

Source du classement : `ISteamChartsService/GetMostPlayedGames`, réponse brute jointe
(`docs/sources/steam_GetMostPlayedGames_2026-12-08.json`, `rollup_date` 2026-12-07). Le `rang` résume la semaine ; le
`pic du jour` (`peak_in_game`) est celui d'une seule journée : les deux ne sont pas triés dans le même ordre, ce qui
explique qu'un rang plus bas ait un pic plus haut. Aucune rétention n'est publiée par Steam : le rang et le pic sont
des indices de popularité, pas de rétention.

| Succès (appid) | Rang / rang la semaine d'avant / pic du jour | Boucle (description du genre, non sourcée par lien) |
|---|---|---|
| Rust (252490) | 21 / 29 / 116 048 | récolter, bâtir, survivre à d'autres joueurs |
| Terraria (105600) | 26 / 27 / 32 858 | creuser, fabriquer, bâtir, boss par paliers |
| Don't Starve Together (322330) | 37 / 39 / 50 250 | survie sous menace de l'obscurité, fabrication, saisons |
| Project Zomboid (108600) | 42 / 45 / 35 204 | survie lente, base fortifiée, mort définitive |
| Valheim (892970) | 54 / 50 / 37 269 | récolter, bâtir, boss par biome qui ouvrent les outils suivants |
| Enshrouded (1203620) | 88 / 77 / 28 716 | monde de blocs, zone sûre étendue par des autels de flamme, brume mortelle sous minuterie |
| Palworld (1623730) | 64 / 72 / 38 768 | capturer, fabriquer, bâtir une base |
| Minecraft | hors Steam : pas de rang relevé | monde de blocs modifiable, outils par paliers, nuit dangereuse |

Poki, page « survival » relevée le 08/12/2026 (`docs/sources/poki_survival_2026-12-08.txt`, 75 jeux, ordre d'affichage, pas un
classement officiel) : au nom seulement (aucun n'a été joué), 4 sont de la construction en blocs ou en bac à sable
(survival-builder, fantasy-sandbox, blocky-universe, cube-builder) et une vingtaine sont des survies d'arène ou de
horde (par exemple survival-island, survivor-z, duo-survival, zombie-outbreak-arena, horde-archer-survivor) : la page
mêle les deux genres. Le web
récompense bien la construction rapide en blocs.

Ce que les succès montrent (lecture de conception, à confirmer par l'étude du Mac, « Points en attente ») :
(1) les jeux de la liste qui durent le plus ordonnent la progression par **paliers d'outils et de biomes** (Terraria,
Valheim, Minecraft) ; (2) l'obscurité comme menace est éprouvée (Don't Starve Together) ; (3) la construction est une
expression personnelle (porte 0 : « construire, décorer »). **Les reproches des joueurs de ces titres n'ont pas été
sourcés** : l'adresse des retours de joueurs Steam renvoie un corps vide depuis le serveur le 15/12/2026, et la recherche
d'originalité sur Steam est bloquée par le garde-fou d'envoi de données. Aucun reproche n'est donc inventé ; l'étude du
Mac (§12) relève au moins 10 retours négatifs par titre, avec le lien de chacun, et le jalon 0a ne se clôt pas sans elle.

Étude conservée de la version 6 (genre voisin, la horde de nuit) : Vampire Survivors (1794680), Brotato (1942280),
Halls of Torment (2218750), Soulstone Survivors (2066020), Deep Rock Galactic: Survivor (2321470), reproches sourcés
dans la version 6 du dossier. Retenu pour la nuit seulement : **la fin passive d'une partie gagnée d'avance, la difficulté
qui monte trop vite, la sauvegarde perdue et le grind des déblocages sont les quatre reproches à éviter**.

Conséquences de conception : difficulté mesurée par simulation (§9) ; sauvegarde versionnée, export, import, test de
migration (§7) ; aucun déblocage à coût démesuré (§6) ; la nuit est une décision (où poser la lumière), jamais une
attente.

## 2. Concept, décision, originalité

**Concept** : un monde de blocs de 1 m, modifiable bloc par bloc, où la **lumière est la ressource centrale**. De jour
tout est sûr ; la nuit et dans les cavernes, des **ombres** apparaissent seulement dans les zones sans lumière et brûlent
dans la lumière. Le joueur étend ainsi sa zone sûre en posant des sources de lumière, et décide à chaque minute : où
poser la prochaine lumière, quoi récolter avant que la lanterne ne s'épuise, et quand rentrer.

**Vocabulaire exact.**
- **Source de lumière** : torche, lanterne du porteur, phare, Grand Feu. Une position est **éclairée** si la distance
  (en mètres, de centre à centre) à une source est inférieure ou égale à son rayon **et** qu'aucun bloc plein ne se trouve
  sur le segment entre les deux. Sinon elle est **dans le noir**. Pour l'huile et la naissance des ombres, **la lanterne du porteur ne compte pas comme
  source** : le porteur est « dans le noir » si aucune torche, aucun phare, aucun Grand Feu ni le jour ne l'éclaire ; sa lanterne
  lui donne son rayon visible et sa brûlure, pas la sécurité. Le jour, tout l'extérieur à ciel ouvert est éclairé.
- **Fil de lumière** : deux sources fixes (torche, phare ou Grand Feu) à 8 m ou moins, en ligne dégagée, forment un fil.
  Toute ombre qui traverse le segment perd 20 points de vie, au plus une fois toutes les 2 s par ombre.
- **Huile** : réserve de la lanterne, en unités ; 1 unité = 1 seconde passée dans le noir.

**Formules (entiers ; les divisions sont entières, arrondies vers le bas).**
- Capacité de la lanterne : `150 + 45 × n` unités, `n` = niveau d'amélioration (0 à 3), donc 150, 195, 240, 285.
- Consommation : −1 unité par seconde si le porteur est dans le noir ; 0 sinon.
- **Rayon de la lanterne** (m) : `3 + (5 × huile) / capacité` : 8 m pleine, 3 m à 0 huile. À 0 huile le rayon reste 3 m
  (la lanterne ne s'éteint jamais) mais le porteur perd 2 points de vie par seconde passée dans le noir.
- Brûlure d'une ombre éclairée, points de vie par seconde : torche 4, lanterne 8, phare 10, Grand Feu 16 ; si plusieurs
  sources l'éclairent, **la plus forte seule** compte (pas d'addition).
- Rayons : torche 4 m, phare 8 m, Grand Feu 14 m.
- Une ombre n'apparaît **que** sur un bloc dans le noir, à 12 à 24 m du porteur, hors vue directe d'une source ; une ombre
  qui entre dans une zone éclairée brûle, elle ne s'arrête pas : la lumière se **gagne** par l'arme et par la pose.

**Concurrent le plus proche : Enshrouded** (monde de blocs, zone sûre qu'on étend avec des flammes, zone hostile
parcourue sous minuterie). Différences de conception, à confirmer en jouant (Mac) : ici la minuterie est une **ressource
fabriquée** (l'huile, que le joueur produit et dépense), non une jauge qui se vide ; la lumière est aussi une **arme** (elle
brûle) et un **réseau** (le fil de lumière) ; la boucle de partie est une sortie de 2 à 5 minutes ; et ce sont les ombres qui
visent la lumière elle-même (Voile, Brute, §3). Elle diffère de Don't Starve par le monde de blocs modifiable et la
construction libre.

**Ce que le jeu ajoute à Minecraft, Terraria, Valheim, Don't Starve et Enshrouded** (il ne prétend à aucune première mondiale) :
1. la lumière est à la fois la **vie** (la lanterne protège), le **carburant** (huile limitée hors lumière) et le **mur**
   (le fil de lumière blesse sans que le joueur soit là) ;
2. la **boucle de partie est une sortie** limitée par l'huile (150 s dans le noir au départ, soit moins que les 180 s d'une nuit : il faut rentrer ou poser des lumières) : on part, on revient ;
3. une nuit se **prépare** en construisant le réseau de lumière, pas en se cachant : rester dans un abri sans lumière
   n'est jamais sûr (les Brutes cassent les blocs non éclairés et les torches, les Voiles éteignent les lumières, §3).

**Recherche d'originalité (ce qui a pu être fait ici le 15/12/2026).** Faits connus des jeux cités, à confirmer au Mac
par la recherche Steam, Poki, CrazyGames et GitHub : Minecraft lie l'apparition des monstres au niveau de lumière ;
Don't Starve punit l'obscurité ; Valheim et Terraria règlent la menace par biome et boss. La combinaison « lumière =
vie = carburant = mur + sortie de 2 à 5 minutes » n'est **pas prouvée inédite** ; Core Keeper (appid 1621690, mine et bâtit dans l'obscurité à la lumière des torches) en est aussi voisin : la recherche d'un jeu équivalent est une
tâche du Mac (« Points en attente ») ; le dossier ne l'affirme pas.

## 3. Boucle courte, boucle de partie, boucle longue

**Boucle courte (quelques secondes), chiffrée.** Casser un bloc : le temps de casse est
`dureté × 500 ms / multiplicateur d'outil` (mains 1, bois 2, pierre 4, fer 6, éclat 8), avec les duretés et le **palier d'outil minimal** : terre 1, sable 1, bûche 2, laine 1 (mains, palier 0) ; pierre 4 et
charbon 4 (bois, palier 1) ; minerai de fer 6 (pierre, palier 2) ; cristal d'Éclat 8 (fer, palier 3) ; fer rouge des
Cendres 10 (éclat, palier 4). Un outil de palier trop bas casse ×5 plus lentement et **ne donne rien**. Le bloc se fissure sur 4 images visibles, un son par matière, des éclats, l'objet vole vers le porteur
en 0,3 s, tremblement de caméra de 80 ms (supprimé en mouvement réduit). Poser un bloc : 0,25 s, son et éclat.

**Combat** : l'attaque est **commandée** (un bouton ou un clic ; pas de tir automatique). Dégâts : mains 4, épée de bois
8, de pierre 12, de fer 18, d'éclat 26 ; délai entre deux coups 0,6 s. L'arc (3 paliers) tire à 25 m/s, 10, 14, 20 dégâts.
**Ombres (4 types, comportements)** :

| Type | PV de base | Vitesse | Dégâts (délai 1 s) | Comportement | Premier jour |
|---|---|---|---|---|---|
| Rôdeur | 20 | 3,0 m/s | 8 | marche droit vers le porteur | nuit 1 |
| Rampant | 12 | 4,5 m/s | 5 | contourne les lumières, vise l'arrière | nuit 3 |
| Brute | 60 | 2,2 m/s | 20 | **casse les blocs non éclairés et la torche la plus proche** (1 s par bloc) | nuit 6 |
| Voile | 16 | 3,5 m/s, vole | 0 mais −10 huile par touche | ignore le sol ; vise la source fixe la plus proche (torche, phare) et l'**éteint 30 s** après 3 s de contact, sinon la lanterne | nuit 10 |

**Réponse à « une ombre qui frappe sans être vue »** : une ombre dans le noir est **visible par un contour ambre**
jusqu'à 10 m (information donnée par la forme du contour et un bruit d'approche stéréo, pas par la couleur seule) ; un
Rampant venant de l'arrière fait un bruit de pas à 6 m ; aucun coup n'est reçu sans l'un des deux avertissements.
Test : à vitesse maximale, le temps entre l'avertissement et le premier coup est d'au moins 0,8 s pour chaque type.

**Vague de nuit.** Nuit 1 : exception, 2 Rôdeurs seulement. Nuit `k` (k ≥ 2) : budget `B(k) = 6 + 4k` ombres, plafonné à 80 par la parade de performance (§8),
réparties en trois vagues égales à 20 s, 80 s et 140 s du début de la nuit ; points de vie d'une ombre
`base × (20 + k) / 20`. Le type apparaît à partir de la nuit du tableau, en mélangeant ceux déjà ouverts à parts égales. **Nuits 1 à 5 : l'enjeu est de construire** ; dès la nuit 6, les Brutes cassent les torches et, dès la nuit 10, les Voiles éteignent les sources, donc un abri éclairé doit être défendu et rallumé : la nuit n'est jamais passive.

**Boucle de partie (1 à 5 minutes)** : une **sortie** est une durée dans le noir bornée par l'huile : 150 s avec la
lanterne de départ (285 s au niveau 3), que l'on dépense en nuit ou en caverne, puis retour à une lumière. Une sortie dure
de 2,5 à 4,75 minutes, dans la fourchette de la porte 1 ; **la nuit entière (180 s) ne se passe dehors qu'avec une
lanterne améliorée ou des lumières posées**, c'est la tension de « quand rentrer ». Le **jour** dure 600 s (10 min) : 420 s de jour et 180 s de nuit. Le temps ne s'écoule pas pendant les menus.

**Boucle longue (semaines)** : les six Grands Feux (un par biome), les Ascensions (§6), les défis écrits (§6), le défi
du jour, la série, les succès, la maison et le réseau de lumière qu'on a bâtis.

**Économie, sans ambiguïté.** Il n'existe **aucune monnaie** : les « braises » des versions précédentes n'existent plus. Tout
ce que le joueur possède est un objet de l'inventaire (36 emplacements ; piles de 64 pour les matériaux, outils non
empilables). Poser un fil de lumière ne retarde aucune progression : la progression ne dépend d'aucun compteur
d'expérience ; elle dépend d'**objets** (outils par palier) et de **découvertes** (§6). À la mort, le porteur perd son
inventaire dans un **sac** laissé sur place 300 s ; il renaît au dernier lit ou foyer posé et peut reprendre son sac. Recettes de
départ (toutes écrites dans `data/recettes.json`) :

| Objet | Recette | Remarque |
|---|---|---|
| Planches | 1 bûche → 4 | |
| Bâtons | 2 planches → 4 | |
| Établi | 4 planches | nécessaire pour toute recette d'outil |
| Four | 8 pierres | recette de départ ; cuit sable en verre, minerai en lingot, bûche en charbon de bois (1 → 1) |
| Torche | 1 charbon + 1 bâton → 4 | rayon 4 m, pas de carburant |
| Bocal d'huile | 3 résine → 1 | +60 unités ; un arbre résineux (1 sur 5 en forêt) donne 3 résine |
| Pioche, hache, épée, arc (bois) | 3 planches + 2 bâtons (arc : + 2 laines) | palier 1, recettes de départ |
| Mêmes outils (pierre) | 3 pierres + 2 bâtons | palier 2, déblocage |
| Mêmes outils (fer) | 3 lingots de fer + 2 bâtons | palier 3, déblocage |
| Mêmes outils (éclat) | 3 cristaux d'Éclat + 2 bâtons | palier 4, déblocage |
| Phare | 4 lingots de fer + 2 charbons | rayon 8 m, consomme 1 charbon par 90 s de nuit ; déblocage |
| Chaudière d'huile | 8 pierres + 4 résine + 1 lingot de fer | 2 résine → 1 bocal sans arbre résineux ; déblocage |
| Lit | 3 planches + 3 laines | recette de départ ; pose le point de renaissance, ne saute pas la nuit |

Sources : laine = mouton de la forêt et des falaises (1 à 2) ; résine = arbre résineux (forêt, 3), roseau gras (marais, 1),
racine (cavernes, 2) ; **fer = veines rares en forêt (falaises basses) et abondantes en cavernes**, donc la forêt suffit
pour le phare et les outils de fer. Les recettes de départ sont : planches, bâtons, établi, four, torche, bocal, lit, outils
de bois ; **tout le reste est un déblocage (§6)**.

**Sac de départ** : 4 torches, 1 bocal d'huile.

## 4. Les 30 premières secondes et le tutoriel jouable

Aucun texte avant la première action. 0 à 3 s : le porteur est déjà dans une clairière au petit matin, un arbre à 5 m, la
main déjà levée ; seule une icône de souris, de stick ou de doigt montre où viser. 3 à 12 s : le premier bloc de bûche se
casse (2 × 0,5 s sans outil), l'objet vole vers le porteur. 12 à 25 s : un établi se fabrique d'un geste (la recette est
proposée dès qu'on a 4 planches) ; 25 à 30 s : première torche posée (du sac de départ), bruit de crépitement. Le tutoriel est la **première
journée**, jouable ; la première nuit arrive à 7 min, avec deux Rôdeurs seulement. Mesure : temps avant la première
action du joueur ≤ 3 s, relevé par le mode essai.

## 5. Modes, rendez-vous, rétention

- **Trois modes** : **Campagne** (un monde persistant par partie, graine choisie ou tirée, six Grands Feux à allumer) ;
  **Monde sans fin** (même monde sans Grands Feux obligatoires, nuits qui montent, Ascension choisie) ; **Défi du jour**
  (graine calculée sur la date UTC, **une sortie chronométrée de 4 minutes** avec un objectif chiffré, pour un retour quotidien court sur
  téléphone).
- **Série de jours sans pression** : +1 par jour où une sortie ou un défi est terminé ; **2 jours de grâce par semaine
  glissante**, consommés tout seuls ; au-delà, la série retombe d'un palier (3, 7, 14, 30), jamais à zéro ; le record
  reste affiché. Aucune notification, aucun message d'urgence.
- **Graine de la semaine** (numéro de semaine ISO) : même monde pour tous.
- **Classement, sans compte et sans donnée personnelle** : le score du défi du jour est un **code de partage** (graine,
  journal des entrées, score) affiché en texte. Un **vérificateur intégré au jeu** rejoue le code localement (règles
  déterministes, §8) et affiche « valide » ou « refusé » : un code modifié d'un octet est refusé. On compare ses codes
  avec ses amis en les collant ; aucun serveur, aucun compte, aucun pseudonyme n'est collecté. Un classement public
  n'existe pas dans cette version. **Voie facultative, jamais requise** (ajoutée seulement si l'utilisateur l'accepte,
  « Points en attente ») : poster son code dans une issue du dépôt ; cela **expose le compte GitHub** de celui qui poste,
  et le jeu le dit avant d'ouvrir l'issue.
- **Objectif visible à tout instant** : le prochain palier (outil, Grand Feu, déblocage) et ce qu'il manque pour l'avoir.
- **Succès (30)** : 8 de campagne, 8 de construction, 6 de lumière, 4 d'Ascension, 4 de maîtrise ; liste dans
  `data/succes.json` avant le jalon 5a.

**Pas de multijoueur ni de classement public dans cette version** (Rust, Valheim, Terraria et Palworld tirent une part de
leur rétention du jeu à plusieurs) : cela demanderait un serveur, des comptes et des données personnelles, que la porte 5
interdit ; il est remplacé par le défi du jour, la graine de la semaine et les codes de partage vérifiés. Un coopératif en
écran partagé ou en échange de monde exporté est noté comme idée du jalon 7, non promise.

## 6. Durée de vie : contenu listé, calcul avec taux d'échec, objectif 20 heures

**Biomes (6)**, un Grand Feu par biome (le Grand Feu coûte 2 phares + 64 pierres + 8 lingots de fer, plus 8 cristaux d'Éclat pour les
biomes 5 et 6 ; il éclaire 14 m et brûle à 16 par seconde) : 1 Forêt (arbres résineux, laine), 2 Marais (eau basse, roseaux, ombres qui glissent dans
l'eau), 3 Falaises (roche, vent, abris rares, Rampants plus nombreux), 4 Cavernes (minerai de fer, noir permanent, Voiles),
5 Glacier (premiers cristaux d'Éclat, ombres qui gèlent la lanterne : la capacité baisse de 60 pendant 30 s), 6 Cendres (lave, fer
rouge). Un **boss de palier** garde chaque Grand Feu (6 boss, trois phases chacun) ; il n'est pas répétable avant la nuit
suivante.

**Déblocages (36)**, tous écrits, chacun avec sa condition de découverte (jamais un compteur) : 12 plans d'outils
(3 paliers pierre, fer, éclat × pioche, hache, épée, arc), 6 plans de lumière (lanterne niveaux 1 à 3, phare, Grand Feu,
fil), 6 plans de construction (porte, échelle, coffre, fenêtre, chaudière d'huile, pont), 6 biomes (ouverts par le boss du
précédent), 4 règles (Ascension, monde sans fin, défi du jour, graine libre), 2 montures (planeur, barque). **Aucun
déblocage ne coûte plus que le précédent plus un quart** ; le dernier demande un boss et une construction, jamais un
grind : le test de données vérifie la monotonie.

**Défis écrits (50, distincts)** : 6 nuits de boss + 12 cahiers de construction (« bâtir un pont de 40 m éclairé »,
« tenir 3 nuits avec 0 torche ») + 14 expéditions de 4 minutes avec objectif chiffré dans un biome + 10 nuits à règle
imposée (pas d'épée, pas de phare…) + 8 collections. **Les Ascensions ne sont pas comptées parmi les 50** : elles
forment un mode à part (8 niveaux : l'Ascension `a` ajoute `a` règles écrites qui s'empilent ; un monde neuf, un sac garni
d'outils du palier choisi, 45 min de préparation puis la nuit du boss de ce palier, tirée par la graine). Test : 50 entrées de `data/defis.json` distinctes, chacune avec un objectif chiffré.

**Calcul de la durée** (minutes ; le chiffre « minutes nominales » est une cible de conception, le taux d'échec est une
cible : **aucune partie n'a encore été jouée ni simulée**). Une reprise après échec coûte les minutes de la colonne
« reprise ». Durée attendue d'un palier = nominal + reprise × p/(1−p), où p est la probabilité d'échec.

| Palier de campagne | Nominal | p d'échec du boss | Reprise | Attendue |
|---|---|---|---|---|
| 1 Forêt | 70 | 0,15 | 25 | 74,4 |
| 2 Marais | 80 | 0,25 | 25 | 88,3 |
| 3 Falaises | 85 | 0,30 | 30 | 97,9 |
| 4 Cavernes | 90 | 0,35 | 30 | 106,2 |
| 5 Glacier | 95 | 0,40 | 35 | 118,3 |
| 6 Cendres | 100 | 0,45 | 35 | 128,6 |
| Total campagne | | | | 613,7 min = 10,2 h |

Défis : 50 × 9 min nominales avec p = 0,30 par tentative, soit 50 × 9 / 0,70 = 643 min = 10,7 h. Ascensions : 8 niveaux de
45 min nominales avec p = 0,10 × `a` : somme de 45/(1−0,1a) pour a = 1 à 8 = 823 min = 13,7 h. **Total attendu : 34,7 h.**

**Sensibilité** (les mêmes calculs avec tous les taux d'échec ×0,5, un joueur très fort) : campagne 9,3 h, défis 8,8 h,
Ascensions 7,9 h : **26,0 h, au-dessus de 20 h avec 30 % de marge** ; avec tous les taux ×1,5 (joueur lent, **p borné à 0,9** : les Ascensions 7 et 8 sont calculées à 0,9 et non à 1,05 et 1,2) : 12,1 + 13,6 +
30,7 = 56,4 h. Aucune nuit rejouée à l'identique n'est comptée : les Ascensions changent les règles et le monde, les défis
sont tous distincts. Les 20 heures sont **une cible** : la porte 3 exige que le test de progression simulée mesure ce total
(parties à graines fixes, 1 000 par stratégie) et publie l'écart ; si le total mesuré passe sous 22 h, le jalon n'est pas clos.

**Courbe de déblocage** (cible, temps de jeu cumulé jusqu'au k-ième déblocage) : 1 à 6 en 40 min, 7 à 18 en 3 h, 19 à 30
en 8 h, 31 à 36 en 14 h ; le plus long intervalle sans nouveau déblocage est de 90 min.

## 7. Sauvegarde

Le monde est la **graine plus la liste des blocs modifiés par chunk** (jamais le monde entier) : dossier `user://` de
Godot, persistant dans le navigateur (stockage local du navigateur, sans réseau). Format versionné par un entier
`version` en tête ; chaque changement de format a une fonction de migration et un test qui charge une sauvegarde de
chaque version précédente. **Export et import** en un texte compressé. Une mise à jour n'efface jamais une sauvegarde ; un test
vérifie qu'une sauvegarde corrompue est refusée sans écraser la précédente (deux emplacements en alternance).

## 8. Risques et parades

Ces risques sont **non levés** ; aucun prototype n'existe. Ils sont mesurés dans l'ordre aux jalons 0b, 0c et 0d.

**R1. Export web sans threads (Q-610, non tranchée).** `Zylann/godot_voxel` (MIT, version 1.7 du 20/08/2026, poussée le
11/12/2026) est un module C++ : il demande un moteur reconstruit. Sa documentation dit qu'il fonctionne « sur les
plateformes où les threads sont disponibles », que les threads « peuvent ne pas marcher » dans tous les navigateurs, et
que l'export web demande de compiler soi-même avec Emscripten à la version exacte du modèle d'export de Godot ; les
archives de la version 1.7 ne contiennent aucun modèle web. La méthode exige un export web par la CI. Parades, dans l'ordre :
(a) **jalon 0b** : construire le moteur avec le module pour le web, sans threads, dans la CI, et charger un monde de
16 × 16 chunks ; (b) forcer un seul thread dans les réglages du module et couper la génération en tranches ; (c) si (a)
ou (b) échoue : **Plan B nommé « Blocs maison »**, un mailleur de chunks écrit pour le jeu en GDScript (`ArrayMesh` par
chunk de 16 × 16 × 16, faces masquées entre blocs pleins, un chunk reconstruit par image sous 2 ms), sans module ni
thread ; `Godot-by-Farber/godotcraft` (MIT) et `Godot-Templates/Godotcraft` (MIT), non essayés, servent de lecture. Le
plan B coûte environ 8 passages de plus et renonce aux mondes à distance de vue longue.

**R2. Chargement (Q-609, non tranchée).** Un export web de Godot avec module dépasse très probablement 2 s à froid ;
aucune taille n'est mesurée. Parades : écran de chargement qui joue déjà (la lanterne s'allume) ; génération progressive
(3 × 3 chunks avant de laisser jouer, le reste par tranches) ; service worker pour les visites suivantes sous 2 s ;
mesure de la taille compressée du `.wasm` et du `.pck` au jalon 0a. **Plan B nommé « Moteur allégé »** : templates
d'export construits par la CI avec les modules inutiles désactivés. La dérogation « 15 s au premier chargement à froid » est une
demande à l'utilisateur, pas une décision (« Points en attente »).

**R3. Performance (60 images par seconde sur téléphone d'entrée de gamme, §10).** Budgets de départ (cibles) : au plus
300 appels de dessin ; distance de vue de 6 chunks (96 m) sur ordinateur, 3 chunks (48 m) sur téléphone ; 80 ombres au
plus à l'écran (tout `MultiMeshInstance3D`) ; maillage d'un chunk sous 2 ms par image. **Seuil d'étranglement mesuré**
(processeur ralenti ×6 dans les outils du navigateur, en attendant un vrai téléphone, Q-601) : sous 45 i/s pendant 5 s,
ombres coupées, plafond 50 puis 30 ombres, distance de vue réduite. **Ce qui reste amusant au plancher de 30 ombres** :
la nuit est conduite par les types, pas par le nombre ; 30 Brutes qui cassent les blocs et des Rampants qui contournent
les lumières tiennent la tension, ce que le jalon 0e vérifie par une partie mesurée avant tout habillage.

**R4. Déterminisme entre la CI et le web.** Les règles (casse, fabrication, huile, lumière, apparitions, dégâts, cycle)
et la **génération du terrain** n'utilisent que des entiers (positions en millimètres, temps en images fixes de 1/60 s,
bruit par hachage entier et interpolation entière) : aucun flottant dans `scripts/rules/`. Un test rejoue 1 000 parties
enregistrées et compare le hachage de l'état final entre Godot sans écran (CI) et l'export web (Mac). **Plan B nommé
« Règles seules »** : si le hachage diffère à cause du porteur (physique, navigation), les règles sont rejouées dans un
module sans moteur physique, le porteur ne compte que par ses entrées ; sinon le défi du jour est limité au
vérificateur intégré (§5), sans comparaison entre plateformes.

**R5. Rendu Compatibilité** (le seul rendu que l'export web accepte) : brouillard de profondeur (pas volumétrique),
`CPUParticles3D`, **une seule lumière avec ombres** (la lanterne ; ombre à 1 024 px), les autres lumières sans ombre ; la
lumière des torches et phares est portée par une **lumière propagée dans les blocs** (valeur de 0 à 15 par bloc, calculée
à la pose, teinte dans le maillage) plutôt que par des lumières dynamiques. Capture de contrôle avant le jalon 1a.

**R6. Caméra et commandes en portrait (390 × 844).** Caméra à la troisième personne, 6 m derrière le porteur à
hauteur 2,5 m ; visibilité d'une ombre à 10 m et du contour ambre vérifiée par capture (« Points en attente »).

## 9. Équilibrage et simulation (porte 2)

Parties simulées sans écran, graines fixes, 1 000 par stratégie (stratégies : hasard, minerai d'abord, lumière d'abord,
équilibrée). Prouver : la stratégie équilibrée bat le hasard d'au moins 3 paliers de campagne en moyenne ; aucune
stratégie ne gagne toujours ; chaque partie finit ; le taux d'échec des boss est mesuré et remplace les taux du §6.
**Variété** : au moins 90 % de mondes distincts sur 1 000 graines (comparaison du profil de hauteurs et des gisements).

## 10. Accessibilité, éthique, chargement (portes 4 et 5)

- **Éthique** : aucun argent réel, aucun butin payant, aucune énergie ni attente forcée, aucune fausse urgence,
  aucune publicité, aucune collecte de donnée personnelle, aucun compte.
- Contraste d'au moins 4,5:1 pour chaque texte et icône, thèmes clair et sombre des menus, vérifié par test sur les couleurs.
- **Aucune information par la couleur seule** : chaque matière et chaque ombre a une forme d'icône et un nom écrit ;
  les ombres ont un contour, les zones éclairées une bordure de bloc.
- **Mouvement réduit** (`prefers-reduced-motion` relayé par `JavaScriptBridge` et option) : pas de tremblement de caméra,
  particules réduites de moitié, aucun clignotement au-dessus de 3 Hz. **Pause** à tout moment (touche, bouton, perte de focus).
- **Tactile** : joystick virtuel à gauche, glisser à droite pour tourner la caméra, boutons « casser » et « poser » d'au
  moins 64 px sous le pouce droit, barre de six emplacements ; option « casse assistée » (le bloc visé est cassé tant
  que le bouton est tenu).
- Français et anglais dès la première version, taille du texte réglable (100, 125, 150 %), hors ligne après la première visite.

## 11. Immersion : décors, musique, son

**Décors** : les modèles viennent des kits Kenney (Nature Kit, Survival Kit, Graveyard Kit) et Quaternius, à licence
vérifiée page par page avant ajout ; les blocs eux-mêmes sont des textures de 16 × 16 créées pour le jeu (palette braise
#FF7A1A, ambre #FFC266, nuit #0B0F1A, brume #1B2A3A). Les ombres sont dessinées pour le jeu : formes simples, yeux ambre.

**Musique : candidates non écoutées, aucune n'est choisie.** Elles sont listées avec lien et licence dans `CREDITS.md`
(sans tenir pour acquis le choix) : Forêt (« Dark Forest Theme », cynicmusic), Marais (« Swamp Theme Loop », beardalaxy), Falaises (« Winter
Wind », wipics, nappe de vent), Cavernes (« Haunted Graveyard », tamesu), Glacier (« Icy Realm - (Seven and Eight) », cynicmusic), Cendres (« Ruined
City Theme », cleytonkauffman), couche de boss (« Boss Battle Music », subspaceaudio), couche de tension (« Battle! (Rocky Cliffs) », umplix, pour toutes les
régions à partir de la vague 3 : **un seul rôle**, la couche de percussion globale, jamais une musique de biome). La mention CC0 de chaque page a été
relue le 15/12/2026 ; **personne ne les a écoutées**, y compris pour la tenue en boucle. La musique s'adapte
par `AudioStreamSynchronized` (nappe de biome + couche de tension + couche de boss). Une piste refusée à l'écoute est
remplacée par une autre piste CC0 d'auteur identifié ; aucune musique n'est synthétisée par script ; aucune piste
n'entre dans le jeu sans titre, auteur, lien et licence dans `CREDITS.md`.

**Son** : effets Kenney (Impact Sounds, Interface Sounds, RPG Audio, CC0 à relire) : un son par action (casse par
matière, pose, fabrication, coup, ombre brûlée, torche, phare, boss, fin de nuit).

## 12. Bases libres (licences relues sur l'API GitHub le 15/12/2026)

| Base | spdx_id | Apport | Décision |
|---|---|---|---|
| Zylann/godot_voxel | MIT | monde de blocs modifiable, maillage par chunks, génération | **Envisagée**, soumise aux risques R1 et R2 ; essai au jalon 0b |
| Godot-by-Farber/godotcraft | MIT | exemple de monde de blocs en Godot | Lecture, plan B « Blocs maison » |
| Godot-Templates/Godotcraft | MIT | exemple de monde de blocs en Godot | Lecture, plan B « Blocs maison » |
| KenneyNL/Starter-Kit-3D-Platformer | MIT | contrôleur, sons, particules | Assets et réglages seulement |
| ramokz/phantom-camera | MIT | caméra à suivi doux | Retenue |
| Maaack/Godot-Game-Template | MIT | menus, options, pause, crédits | Retenue |
| godot-gdunit-labs/gdUnit4 | MIT | tests sans écran | Retenue |
| abarichello/godot-ci | MIT | export web par la CI | Retenue |
| godotengine/godot, godot-demo-projects | MIT | moteur, références | Retenue |

Aucune base n'est un jeu de survie et fabrication complet prêt à reprendre sous licence claire : le cœur (lumière
propagée, ombres, fil de lumière) est écrit pour le jeu, sur le monde de blocs d'une base. **Les démos des bases n'ont pas
été jouées** (aucun navigateur ni moteur sur le serveur) : l'essai de trois démos, avec le ressenti noté dans l'issue,
est une tâche du Mac avant tout choix définitif de la base.

## 13. Écart avec la porte 6

Jeu Godot exporté par la CI : la section « Un seul grand jeu, avec Godot 4 » de la méthode prévaut sur « HTML/CSS/JS
sans construction ». Le contrat de partie (`data-action="commencer"`, `jouer`, `rejouer`, `data-etat="fin"`) est posé en
mode `?essai=1` par `JavaScriptBridge`. **Couverture** : un test gdUnit4 liste par réflexion chaque fonction publique de
`scripts/rules/` et exige un test qui la nomme (posé au jalon 0a) ; `tools/couverture.py` (compteur par ligne,
échec sous 100 %, avec ses propres tests) est livré au jalon 0f ; tant qu'il n'est pas validé, le README ne promet que
la couverture de fonctions.

## 14. Jalons (petits, jouables ou vérifiables ; durées en passages de travail)

Correspondance avec la méthode : 0a à 0f = prototype (porte 2) ; 1a à 1c = jalon 1 ; 2a à 2d = jalon 2 ; 3a à 4c = jalon 3 ;
5a à 5e = jalon 4 ; 6 = jalon 5. **Le prototype en formes simples précède tout habillage.**

- **0a Squelette et CI** (3) : projet Godot, CI (gdlint, gdformat, gdUnit4 sans écran), couverture de fonctions, tailles d'export mesurées (R2).
- **0b Monde de blocs sans threads** (4) : essai de R1 (a), (b), puis décision plan B notée dans une PR de plan ; monde de 16 × 16 chunks en cubes gris.
- **0c Règles entières et rejeu** (3) : terrain par hachage entier, 1 000 parties rejouées, hachage CI contre web (R4).
- **0d Casser, poser, fabriquer** (4) : cubes seuls ; récolter, établi, outils de bois et de pierre, inventaire.
- **0e Nuit et lumière** (4) : jour et nuit, torche, lanterne, huile, Rôdeurs, brûlure ; partie mesurée à 30 ombres (R3).
- **0f Simulation** (4) : 1 000 parties par stratégie, variété des graines, `tools/couverture.py`.
- **1a Première journée habillée** (4) : forêt, personnage, caméra, ciel, brouillard, lumière propagée.
- **1b Son, menus, textes** (4) : musique (choisie à l'écoute), effets, menus, pause, FR et EN.
- **1c Tactile et export** (4) : joystick, portrait et paysage, export web, GitHub Pages, mode essai.
- **2a Fer et phare** (4) : fer, four, lingots, outils de fer, phare, fil de lumière.
- **2b Rampants et Brutes** (3) : deux types d'ombres, avertissements, test de 0,8 s.
- **2c Sauvegarde versionnée** (4) : graine plus blocs modifiés, export, import, migration, deux emplacements.
- **2d Boss et Grand Feu de la forêt** (5) : trois phases, musique de boss, Grand Feu, première fin de palier.
- **3a Marais** (4) ; **3b Falaises** (4) ; **3c Cavernes et Voiles** (5) ; **3d Glacier** (4) ; **3e Cendres** (4) ; chacun avec son boss, son Grand Feu et ses déblocages.
- **4a Lanternes et plans de construction** (4) ; **4b Mode sans fin et Ascensions** (5) ; **4c Défi du jour, série, code de partage, vérificateur** (5).
- **5a Succès (30)** (3) ; **5b Défis (50)** (5) ; **5c Équilibrage mesuré, taux d'échec réels** (4) ; **5d Accessibilité complète** (3) ; **5e Finition de la musique** (3).
- **6 Finition et captures** (4).

Total : 107 passages (somme des jalons ci-dessus). Un jalon n'est pas annoncé et le suivant ne commence pas avec un
défaut ouvert. Seul l'utilisateur valide un jalon (`jeux/valides.txt`).

## 15. Points en attente (ne se font pas ici)

Classement : **U** = utilisateur ; **M** = Mac.

| Point | Qui | Pourquoi |
|---|---|---|
| Captures de contrôle du style, 390 × 844 et 1440 × 900, comparées à Valheim et Terraria | M | aucun rendu possible sur le serveur |
| Écoute des musiques candidates, tenue en boucle | M | aucune sortie audio |
| Validation de la musique et des visuels | U | `jeux/valides.txt` |
| Essai de trois démos des bases et ressenti noté dans l'issue | M | aucun moteur ni navigateur |
| Essai du moteur `godot_voxel` en export web sans threads (R1) | M | construction à lancer sur la CI et mesure au navigateur |
| Décision si R1 échoue : passer au plan B « Blocs maison » | U | choix de périmètre |
| Taille et temps de chargement (R2), dérogation 15 s à froid (Q-609) | U | décision ; mesure : M |
| Téléphone d'entrée de gamme réel (Q-601) | U | à fournir |
| Classements CrazyGames, App Store, Google Play, et au moins 10 retours négatifs sourcés par titre | M | sources illisibles ou vides d'ici |
| Recherche d'originalité (Steam, Poki, GitHub) pour un jeu équivalent | M | la recherche Steam est bloquée par le garde-fou d'ici |
| Noms : marques, App Store, Google Play pour « Cinderwick » | M | non consultables d'ici |
| Classement public par issue GitHub (expose le compte) | U | accord requis |
| Jugement humain sur les 4 types d'ombres lisibles dans le noir (vision) | U | jugement visuel |

## 16. Circuit

Plan par jalon (`docs/plans/jalon-<n>.md`) relu par Opus, une tâche du plan par PR, 8/10 exigé, aucune décision de conception en codant.
