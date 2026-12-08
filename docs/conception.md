# Cinderwick (dépôt `emberfall`) : dossier de conception, version 4

Jeu 3D en temps réel sous Godot 4, genre « survivors-like » en vue du dessus inclinée. Le joueur pilote un porteur de
lanterne et oriente lui-même un cône de lumière pour brûler les ombres de la forêt. Dépôt public sous licence MIT. Ce
dossier précède toute ligne de code (porte 1 de `METHODOLOGIE_JEUX.md`).

**Nom** : le 08/12/2026, la recherche Steam `storesearch?term=Emberfall` rend quatre titres dont « Emberfall » et « Ember
Fall » ; le nom est donc abandonné pour le jeu. Titre retenu : **Cinderwick** (la recherche Steam rend 0 résultat pour
« Cinderwick », « Emberwick », « Wickfall » ; « Lanternfall » est pris). `emberfall` reste le nom de code du dépôt
jusqu'à une PR de renommage dédiée.

## 1. Succès mondiaux, sources relevées le 08/12/2026

Les noms et identifiants viennent de `store.steampowered.com/api/appdetails` (relus ce jour) ; le classement vient de
`ISteamChartsService/GetMostPlayedGames` (100 premiers) ; les reproches sont des évaluations Steam réels, avec leur lien.

| Succès (appid, sortie, évaluations totales) | Boucle | Ce qui retient | Reproche réel (lien) |
|---|---|---|---|
| Vampire Survivors (1794680, 20/10/2022, 254 636) | déplacement seul, tir automatique, une carte parmi trois | puissance qui explose, évolutions | « shallow manufactured addiction delivered through progression induced dopamine hits » https://steamcommunity.com/id/ckx78nt1/recommended/1794680/ |
| Brotato (1942280, 23/06/2023, 116 622 ; rang 96 des plus joués) | arène, vagues chronométrées, boutique | objets qui changent la partie | « Monsters scales too fast. It quickly become a game of "who gets one-shotted first" » https://steamcommunity.com/profiles/76561198060420984/recommended/1942280/ |
| Halls of Torment (2218750, 24/09/2024, 31 211) | vue 3/4, butin, classes | retour des coups, méta-progression | « once you get a couple levels the game borderline plays itself for 20-30 mins » https://steamcommunity.com/id/garethmagis/recommended/2218750/ |
| Soulstone Survivors (2066020, 17/06/2025, 25 960) | vue du dessus, sorts, classes | quantité de contenu | « an extremely game-breaking bug … will, basically, reset your save back to 0 » https://steamcommunity.com/profiles/76561198061544877/recommended/2066020/ |
| Deep Rock Galactic: Survivor (2321470, 17/09/2025, 47 070) | survivors-like 3D, classes | ambiance, cadence | « the grindy, slow, repetitiveness hit like a brick » https://steamcommunity.com/id/we3bus/recommended/2321470/ |
| Death Must Die (2334730, 14/11/2023, 14 089 en anglais, 90 % positifs ; 72 % sur 30 jours) | survivors-like d'action 3/4 | variété de classes | voir « Reproches à sourcer » ci-dessous |
| 20 Minutes Till Dawn (1966900, 08/06/2023, 12 969 en anglais, 91 % positifs ; 67 % sur 30 jours) | survivors-like à **visée manuelle** | visée, runs de 20 minutes | idem |

Rétention mesurée (pages Steam du 08/12/2026, évaluations en anglais, part positive des 30 derniers jours) :
Vampire Survivors 98 % sur 1 902 évaluations ; Brotato 92 % sur 3 407 ; Halls of Torment 91 % sur 187 ; Soulstone 89 % sur 76 ;
Deep Rock Galactic: Survivor 83 % sur 457 ; Death Must Die 72 % sur 51 ; 20 Minutes Till Dawn 67 % sur 80. Les deux
derniers jouent avec une visée manuelle ou des classes et ont perdu en rétention récente : la visée seule ne suffit pas,
d'où l'abri derrière les troncs (§2). Les reproches de ces deux jeux sont lus par la tâche « Étude » du jalon 0a (liens
dans l'issue) ; ils ne sont pas cités ici sans lien. Slay the Spire est retiré du tableau (hors genre).

(Soulstone Survivors : l'identifiant 1895410 de la version 2 était faux, corrigé en 2066020.)

Ce que les reproches imposent à Cinderwick : fin de partie passive (Halls of Torment, Vampire Survivors) → l'attaque est
commandée et le cône doit être tourné en permanence ; difficulté qui monte trop vite (Brotato) → courbe mesurée par
simulation ; sauvegarde perdue (Soulstone) → sauvegarde versionnée, export/import, test de migration ; grind des
déblocages (Deep Rock Galactic: Survivor) → coût du dernier déblocage plafonné (voir §4), aucun palier à +1 %.

## 1 bis. Choix du genre, comparé à la survie et fabrication

Données Steam du 08/12/2026 (`GetMostPlayedGames`, pic de joueurs simultanés ; évaluations en anglais) : Terraria rang 26 (pic 32 858,
607 192 évaluations, 97 % positifs), Valheim rang 54 (pic 37 269, 277 174 évaluations, 94 %), Brotato rang 96 (pic 17 122). La survie et
fabrication a la plus forte rétention, et l'utilisateur cite Minecraft. Elle n'est pas retenue pour ce jeu pour deux
raisons mesurables : (1) un monde modifiable demande un maillage en blocs mis à jour en continu (`godot_voxel` utilise
des threads, indisponibles dans l'export web sans threads exigé par la méthode) ; (2) la boucle de partie de 2 à 3
minutes et la durée de 20 heures sont atteintes plus sûrement par une boucle d'arène que par un monde ouvert à
construire. Le genre survie et fabrication reste le candidat du **deuxième jeu**, qui ne démarre qu'après la publication
de celui-ci (méthode).

## 2. Concept, décision, originalité

**Concept** : le porteur d'une lanterne dont le rayon est sa vie. L'idée d'une lumière qui protège existe (Alan Wake,
Don't Starve) : ce qu'on ajoute, c'est ce qui suit.
1. **Cône orienté** (souris, stick droit, doigt) : le joueur vise, il ne subit pas un tir automatique.
2. **Éclat** (tenir le bouton) : le cône brûle quatre fois plus fort, le rayon de vie rétrécit de 30 % tant qu'on tient.
3. **Les arbres coupent la lumière** : derrière chaque tronc, une zone d'ombre où les ombres avancent sans être brûlées,
   et un abri où la lanterne ne baisse pas. Le placement par rapport au décor devient la décision.
4. **Fusions qui dépendent de l'ordre de prise**, affichées sur la carte (voir plus bas).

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
**Fusions** : 15 paires de marques ; une fusion a un effet de base identique dans les deux ordres et un bonus qui
dépend de l'ordre (30 bonus), affiché par deux icônes et une flèche (« flamme puis vent : le feu se propage » ; « vent
puis flamme : le feu dure plus longtemps »). Chaque bonus a un test qui prend les deux cartes dans l'ordre.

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
- **Pas de classement en ligne** (un score local se falsifie) : le joueur compare son record du jour et partage un
  texte « Cinderwick 2026-12-08 : nuit 3, 41 braises, code XXXX ».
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

**Défis écrits, sans graines ni Veilles : 50** = 18 nuits + 6 boss (trois phases) + 12 épreuves + 14 événements de nuit.
Avec les 54 variantes, les 20 Veilles empilables, le sans fin et le défi du jour, une nuit rejouée n'est jamais « à
l'identique » : les builds changent aussi (42 cartes, 30 bonus de fusion). Variété du sans fin et du défi du jour :
métrique du jalon 0c, au moins 90 % de configurations de vague distinctes sur 1 000 graines.

**Les 45 déblocages du foyer** (le k-ième coûte 40 + 5k braises, soit 45 × 40 + 5 × 1 035 = 6 975 au total ; dernier :
265) : 11 lanternes (rangs 1 à 11) ; 12 paquets de 2 cartes, soit 24 cartes qui entrent dans le tirage (rangs 12 à 23) ;
5 régions 2 à 6 (rangs 24 à 28) ; 4 règles de jeu : Éclat long, abri renforcé, second emplacement de compagnon, relance de
carte (rangs 29 à 32) ; 13 décors du foyer (rangs 33 à 45). **32 sur 45 changent la façon de jouer** (lanternes, cartes,
régions, règles).

Braises par nuit : victoire 60 à 130 selon la région, défaite environ 45 % de la victoire ; taux de victoire visé 85 %
(nuits 1 à 3), 60 % (4 à 9), 40 % (10 à 18) ; défaite 7 minutes, victoire 12 minutes.

| Tranche | Somme des coûts | Braises moyennes par nuit | Nuits | Durée moyenne par nuit | Heures |
|---|---|---|---|---|---|
| Déblocages 1 à 10 | 675 | 55 | 12 | 11 min | 2,2 |
| 11 à 30 | 2 850 | 75 | 38 | 10 min | 6,3 |
| 31 à 45 | 3 450 | 85 | 41 | 9,5 min | 6,5 |
| Total campagne | 6 975 | | 91 | | 15,0 |

Ces 91 nuits se jouent sur 54 variantes et à des Veilles croissantes (les déblocages de lanternes et de régions les
ouvrent au fil du temps, donc environ 1,7 passage par variante, chacun avec une lanterne ou un build différents). À quoi
s'ajoutent 12 épreuves × 10 min = 2 h et 20 Veilles × 12 min = 4 h : total 21 heures. Ces chiffres sont des cibles ; la
PR d'équilibrage du jalon 0c les mesure sur 1 000 parties par stratégie et publie l'écart.

## 4 bis. Les six régions

| Région | Environnement et palette | Ennemis propres | Événement signature | Musique (candidate à écouter au jalon 1b) |
|---|---|---|---|---|
| 1 Forêt | troncs serrés, brume bleue | ombres simples, rôdeurs | procession | « Dark Forest Theme » https://opengameart.org/content/dark-forest-theme |
| 2 Marais | eau basse, lueurs vertes | ombres qui glissent dans l'eau | brume épaisse | à choisir |
| 3 Cimetière | stèles, lueur pâle | revenants (se relèvent une fois) | cloche (étourdit le cône 1 s) | à choisir |
| 4 Falaises | roche, vent, abris rares | ombres volantes | rafales (poussent le porteur) | « Battle! (Rocky Cliffs) » https://opengameart.org/content/battle-rocky-cliffs (à écouter) |
| 5 Ruines | murs bas, braises au sol | ombres blindées (cône de côté) | effondrement d'un abri | à choisir |
| 6 Glacier | glace, aurore froide | ombres qui gèlent le rayon | pluie de cendres | « 8 bit lofi - Ice Cave » https://opengameart.org/content/8-bit-lofi-ice-cave (probablement hors style) |

Six pistes ne sont pas encore choisies : la recherche CC0 d'OpenGameArt n'a rendu de candidat plausible que pour trois
régions. **Repli prévu avec son jalon** : au jalon 1b, la musique des régions sans piste adaptée est composée pour le
jeu (boucles synthétisées par script Python à partir d'ondes simples et de gammes, sans échantillon tiers, donc sans
licence à vérifier). Aucune piste n'entre dans le jeu sans titre, auteur, lien et licence dans `CREDITS.md`.

## 5. Éthique

Interdits : argent réel, énergie ou attente forcée, fausse urgence, publicité, collecte de données personnelles.

## 6. Immersion, rendu, art, son, performance

**Rendu** : moteur de rendu **Compatibilité** (seul compatible avec le web sans threads). Donc : brouillard de profondeur
(`Environment.fog`) et non volumétrique, `CPUParticles3D` pour braises et brume, une seule lumière avec ombres (la
lanterne, ombre à 1 024 px), les autres lumières sans ombre ni plus de 4 visibles.

**Ennemis** : 150 au plus à l'écran, dans un `MultiMeshInstance3D` ; l'animation est un balancement dans le shader de
sommets (sinus décalé par instance), sans squelette ni texture d'animation, ce qui convient à des ombres sans membres.
Repli mesuré : sous 45 images par seconde pendant 5 s, ombres coupées, puis plafond à 80 ennemis.

**Porteur** : modèle et animations de marche et de course cherchés d'abord chez Kenney (« Animated Characters », CC0) puis
Quaternius (CC0), licence lue sur la page avant ajout ; repli : un porteur fait pour le jeu (silhouette en capuche, formes
simples, animation de balancement par shader), au jalon 1a.

**Direction artistique** : palette braise #FF7A1A, ambre #FFC266, nuit #0B0F1A, brume #1B2A3A ; formes low-poly de Kenney
(Nature Kit, Graveyard Kit, Survival Kit) teintées ; ennemis dessinés pour le jeu (formes simples, yeux ambre).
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

**Aucune base de horde ou de vue du dessus sous Godot n'a été trouvée avec une licence libre** : la recherche de dépôts
est interdite au serveur et les noms essayés (4) n'existent pas. La horde est donc écrite pour le jeu à partir des
exemples officiels d'instances. La tâche 1 du jalon 0a, sur le Mac, essaie les démos de `godot-demo-projects` et
`Starter-Kit-3D-Platformer`, note le résultat dans l'issue, et le plan peut changer de base par une PR de plan.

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
  (390 × 844 et 1440 × 900) ; critère : 45 images par seconde au moins avec 150 ennemis, sinon le plafond du §6 baisse
  et le plan est mis à jour.
- **0c Simulation et équilibrage** (5 passages) : 1 000 parties par stratégie, variété des graines, instrumenteur de
  couverture par ligne.
- **1a Première nuit habillée** (5 passages) : forêt, personnage, caméra, ciel, brouillard, lumière.
- **1b Son, menus, textes** (5 passages) : musique, effets, menus, pause, français et anglais.
- **1c Tactile et export** (4 passages) : joystick, portrait/paysage, export web sans threads, GitHub Pages, mode essai.
- **2 Boucle de nuit complète** (13 passages) : quatre vagues, fin de nuit, boss de la région 1 (3 passages).
- **3 Foyer et sauvegarde** (8 passages) : braises gardées, 10 déblocages, sauvegarde versionnée, export, import, migration.
- **4 Régions 2 et 3** (16, dont 2 boss à 3 passages) ; **5 Régions 4 à 6** (23, dont 3 boss à 3 passages) ; **6 Lanternes, Veilles, défi du jour, série, succès, sans fin**
  (12) ; **7 Finition** (8).

Un jalon n'est pas annoncé et le suivant ne commence pas avec un défaut ouvert. Seul l'utilisateur valide un jalon
(`jeux/valides.txt`).

## 11. Circuit

Plan par jalon (`docs/plans/jalon-<n>.md`) relu par Opus, une tâche du plan par PR, 8/10 exigé, aucune décision de
conception en codant.
