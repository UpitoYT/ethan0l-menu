## 0.15.1-alpha — 20 décembre 2026

Menu : l'onglet **Workshop** est retiré.

- L'onglet `Workshop` (`F4 > Workshop`) est retiré du menu principal.
- La ligne `Workshop` est aussi retirée de `Settings`.
- Le Workshop reste toujours coupé : le menu ne contacte plus kerosene.gg (`workshop_*` dans `settings.ini` est ignoré, `workshop_enabled` reste à 0).
- Rien d'autre ne change : l'onglet Music, le HUD, les voitures Standout et les armes sont les mêmes.

## 0.15.0-alpha — 19 décembre 2026

**Nouveau numéro de version.** La version la plus complète et la plus stable (onglet Music, HUD réglable, correctifs de la ligne 0.12.x) passe de 0.12.5-alpha à **0.15.0-alpha**. Elle porte maintenant le numéro le plus récent du dépôt, au-dessus de la 0.14.0-alpha (autre ligne : logo violet, Reload Menu, sans l'onglet Music). Aucun autre changement de code : le contenu est celui de la 0.12.5-alpha ci-dessous ; les étiquettes NEW de l'onglet Music s'appellent maintenant 0.15.0.

## 0.12.5-alpha — 19 décembre 2026

Musique : nouvel onglet **Music** avec Spotify, YouTube Music, Apple Music et Deezer, et des réglages pour gérer le HUD.

### Music (Musique)

- Nouvel onglet `Music` dans le menu principal (`F4 > Music`, aussi `F4 > Vehicle > Music`) :
  l'ancienne page `Spotify Radio` devient la page `Music` (`src/music.cpp`, `src/music_win.h` ;
  `src/spotify.cpp` et `src/spotify_win.h` sont supprimés).
- **Quatre applications reconnues** : Spotify, YouTube Music, Apple Music et Deezer. La ligne
  `Music App` affiche l'application reliée (ou « Aucune application de musique »).
- **Sessions multimédias de Windows (SMTC)** : le titre, l'artiste, l'état (en lecture / en
  pause) et les commandes lecture / pause, piste suivante et précédente viennent de
  `GlobalSystemMediaTransportControlsSessionManager` (en-têtes C++/WinRT du SDK Windows,
  `windowsapp.lib`). L'application est reconnue par son identifiant (`Spotify.exe`,
  `AppleInc.AppleMusicWin_...!App`, `iTunes.exe`, Deezer, YouTube Music...). Pour un navigateur
  (Chrome, Edge, Opera, Firefox, Brave, Vivaldi), le service est celui dont le nom apparaît dans
  les titres de ses fenêtres (« ... - YouTube Music », « Deezer », « Spotify », « Apple
  Music »).
- Les sessions sont lues sur un petit thread dédié (Windows Runtime multithread) : le thread de
  l'interface du jeu lit seulement le dernier instantané (`music::probe`) et envoie les commandes
  sans attendre un lecteur ; à la décharge du greffon, le thread est arrêté (`music::shutdown`,
  comme le thread des images de véhicules).
- **Secours** sans session : processus de l'application, audio (lecture / pause), titre de la
  fenêtre et `WM_APPCOMMAND` (les messages des touches média).
- Le volume est toujours celui de l'application dans le mélangeur de volume de Windows
  (`ISimpleAudioVolume`).
- Le lien avec la radio de la voiture ne change pas : radio allumée → l'application joue (lancée
  si en pause, mémorisée pour la remettre en pause), station du jeu coupée (`Mute Game Radio`,
  EXP) ; radio éteinte ou à pied → pause si le menu l'a lancée.
- Le HUD radio devient le **HUD Musique** : pastille de couleur et nom de l'application, état,
  titre, artiste, barres de volume, touches. Touches par défaut inchangées (J / L volume, K
  lecture / pause, N suivant, B précédent).

### Réglages du HUD (`Music > HUD Settings`)

- `Position` : En bas à droite (défaut), En bas au centre, En haut à droite, En haut à gauche.
- `Size` : Petit (0,85), Normal (1,0), Grand (1,2) — le panneau, ses textes et ses espacements.
- `Accent` : Accent du menu (défaut) ou Couleur du service (Spotify vert, YouTube Music rouge,
  Apple Music rose, Deezer violet).
- `Opacity` : opacité du panneau sombre, 15 à 100 % par pas de 5 (défaut 60 %, comme la 0.12.3).
- `Show Keys` : affiche ou masque les indications de touches (défaut : affichées).
- Nouveaux réglages dans `settings.ini` : `music_hud_pos`, `music_hud_size`,
  `music_hud_opacity`, `music_hud_accent`, `music_hud_keys`. Les anciens noms sont gardés :
  `spotify_on`, `spotify_mute`, `spotify_hud`, `spotify_key_*`.
- Lignes du menu : `Music Radio`, `Mute Game Radio` (EXP), `Music HUD`, `HUD Settings`,
  `Play / Pause`, `Next Track`, `Previous Track`, les cinq touches, `Music App`, `Now Playing`,
  `Car Radio`, `Radio Link`.
- Traductions ajoutées dans les 9 langues (37 nouvelles chaînes anglaises ; français complété
  aussi pour `Position`, `Normal`, `Menu Accent` et `Play / Pause` (« Lecture / Pause »)).
- Compilation : `build.bat` ajoute les en-têtes C++/WinRT du SDK Windows (`cppwinrt`) à la ligne
  de compilation.

### Vérifié

- Compilation sans erreur ni avertissement (Visual Studio 2022 Build Tools, x64).
- `tools/validate_locales.py` OK : 24 091 clés anglaises, 9 langues.
- Programme de test séparé sur ce PC (`music_win.h`) : gestionnaire des sessions multimédias de
  Windows obtenu, reconnaissance des identifiants d'application des quatre services (Spotify,
  Apple Music, iTunes, Deezer, YouTube Music, Pear Desktop) et des navigateurs.
- **Pas encore utilisé en jeu** : l'onglet Music, le HUD et ses réglages, avec les quatre
  applications.

# Journal des versions

## 0.12.4-alpha — 19 décembre 2026

Armes : bouton **Reset All Weapon Settings** — remet tous les réglages des armes à leur valeur par défaut.

### Weapons

- Nouvelle ligne `Reset All Weapon Settings` dans `F4 > Weapons` (français : « Réinitialiser les
  réglages des armes », traduite dans les 9 langues) : un appui remet à leur valeur par défaut
  tous les réglages des pages Armes :
  - Ammo : `Infinite Ammo` et `No Reload` désactivés (`SET_PED_INFINITE_AMMO_CLIP` rendu au jeu) ;
  - Bullets & Gun Modes : `Impact Effect` Off, `Explosion Type` 0, `Explosion Size` 1.0x,
    `Explosion Sound` on, `One-Hit Kills` off ;
  - Gunplay : `No Spread` et `No Recoil` désactivés, `Spread`, `Bloom While Firing`, `Bloom per
    Shot` et `Bloom Recovery` à 100 % (`wmods::resetGunplay()` ; le tick suivant remet les valeurs
    du jeu dans la mémoire du jeu) ;
  - Aim Assist : `Mode` Off et toutes ses lignes à leur valeur par défaut
    (`aimassist::resetDefaults()`).
- **Seulement les armes** : rien d'autre n'est touché — ni les loadouts, ni les armes
  enregistrées, ni les pièces montées, ni le Sandbox (`Vehicle Gun`...), ni les autres pages.
  Pour couper le `Vehicle Gun` : `F4 > Sandbox > Vehicle Gun` sur OFF.
- Remember Options : le bouton appelle `remember::changed()` ; les lignes revenues à leur défaut
  sont retirées de `settings.ini` en moins d'une seconde. Pressé dans les premières secondes
  après le chargement (avant que Remember Options ait remis ses valeurs), le reset attend la fin
  de cette restauration (`remember::pendingRestore()`, environ 5 s) puis s'applique tout seul.
- Valeurs par défaut nommées une seule fois : `kDef*` dans `src/weapons.cpp` et `src/aimassist.cpp`,
  `kTuneDefault` dans `src/weaponmods.cpp` ; `Reset Gunplay` et `Reset All Weapon Settings`
  partagent ces constantes.
- Aim Assist journalise « aim assist: off (Reset All Weapon Settings) ».
- Chaînes traduites dans les 9 langues : « Reset All Weapon Settings » (français :
  « Réinitialiser les réglages des armes »), sa description, et la notification « Weapon settings
  back to their defaults » (français : « Réglages des armes remis par défaut »).

### Vérifié

- Compilation sans erreur ni avertissement (Visual Studio 2022 Build Tools, x64).
- `tools/validate_locales.py` OK : 24 054 clés anglaises, 9 langues.
- **Pas encore utilisé en jeu** : le bouton Reset All Weapon Settings.

## 0.12.3-alpha — 19 décembre 2026

HUD radio Spotify translucide : on voit le jeu derrière le panneau, sans qu'il disparaisse.

### Spotify Radio

- Le fond du panneau du HUD radio passe de 94 % à environ 55–60 % d'opacité
  (`0x12172299` en haut, `0x07090D8C` en bas, au lieu de `0x121722F0` / `0x07090DEE` dans
  `src/spotify.cpp`) : le jeu se voit à travers, le panneau reste assez sombre pour le texte.
  Avec l'ombre du panneau, l'opacité totale sur le jeu est d'environ 65 à 70 %.
- L'ombre du panneau est adoucie (`0x00000055` → `0x00000033`).
- Chaque texte du HUD (Spotify, état, titre, artiste, volume, pourcentage, touches) a
  maintenant une fine ombre sombre (décalage 1 px, `0x000000A0`) pour rester lisible
  sur le panneau translucide ; avant, seul le titre en avait une.
- Les petits textes sont plus opaques : état `0x9AA6BBD8` → `0x9AA6BBFF`, artiste en
  lecture `0xB4C0D2F2` → `0xB4C0D2FF`, touches et volume `0x93A0B6E0` → `0x93A0B6FF`.
- Mêmes touches, même option `Radio HUD`, mêmes réglages (`spotify_hud`).

### Vérifié

- Compilation sans erreur ni avertissement (Visual Studio 2022 Build Tools, x64).
- **Pas encore regardé en jeu** : le rendu du panneau translucide et la lisibilité du texte.

## 0.12.2-alpha — 19 décembre 2026

Catégorie **Rares & exclusifs** dans le Vehicle Spawner : les 281 voitures Standout du jeu, par leur nom.

### Vehicle Spawner

- Nouvelle catégorie `Rare & Exclusive` (français : « Rares & exclusifs », traduite dans les 9 langues) :
  les **281 voitures Standout** du jeu, listées par leur nom (Royal Ruby Emerus, Andrew Node's Thrax,
  Preziosa Cheetah, 1010 Cheetah, Big Game Airboat...), triées de A à Z. Ce sont les voitures uniques
  des 25 séries du menu Progression (Ultra-Luxe, Street Racer, Retro, Leonida Man, Blinged Up...).
- Choisir une voiture fait apparaître son **modèle de base** (Royal Ruby Emerus → Emerus ; 142 modèles
  différents pour les 281 Standout). Le look unique (peinture, pièces) n'est pas appliqué : il appartient
  à la voiture placée dans le monde. Pour garder une Standout trouvée en jeu à l'identique :
  `Add Current Vehicle to List` (enregistrée sous `Captured`).
- Chaque Standout est une ligne de `vehicles.txt` : `Rare & Exclusive|<modèle>||name=<nom>` (281 lignes
  ajoutées aux 362 existantes ; 18 catégories en tout). La liste de secours intégrée à l'ASI
  (`src/models_default.inc`) est refaite.
- Recherche : le filtre du Vehicle Spawner et `Search All Vehicles` lisent aussi le nom des versions
  (`name=` du setup) : « royal », « emerus », « airboat »... trouvent les Standout.
- Modèles de base pris sur les fiches des Standout (GTABase via gta-top.com et openleonida.com, recoupées
  avec gtaculture.com, gamesdb.gg, Dexerto, gta6bugs.com). Exemples : les 12 Caddy → Caddy 2004, sauf
  Celebration Caddy → Caddy '82 ; les 3 Kinetic / Murica / Darkling Dominator → Dominator ASP ;
  Gator Shack Bison → Bison 900 ; Alpha Bison → Bison 1800 ; Ocean Pearl CB69 → Calder (CB69).

### Vérifié

- Compilation sans erreur ni avertissement (Visual Studio 2022 Build Tools, x64).
- `tools/validate_locales.py` OK : 24 051 clés anglaises, 9 langues, formats valides.
- `vehicles.txt` : 643 lignes (362 + 281), 18 catégories, 281 noms uniques, aucune ligne en double,
  chaque modèle de base existe dans `vehicles.txt`.
- Une ligne avec seulement `name=` (sans preset) compte comme une apparition simple : `Add Current
  Vehicle` mis à part, elle ne change pas le look et suit les règles de `No Trackers` d'une voiture
  normale (`!vpresets::decode(setup).empty()`, `src/vehicles.cpp`).
- **Pas encore testé en jeu** : l'affichage de la catégorie Rares & exclusifs, l'apparition des modèles
  de base et la recherche par nom.

## 0.12.1-alpha — 19 décembre 2026

Nouveau HUD radio pour Spotify Radio, dans un style GTA VI.

### HUD radio (option `Radio HUD`)

`Vehicle > Spotify Radio > Radio HUD`

- Dans un véhicule, un panneau propre s'affiche en bas à droite, au-dessus du compteur de vitesse : le nom Spotify,
  l'état (en lecture / en pause), le titre en grand, l'artiste en dessous, la barre de volume et les touches.
- En pause, la dernière chanson connue reste affichée, en plus sombre (la fenêtre de Spotify ne donne plus le titre).
- **C'est une option.** `Radio HUD` = OFF : rien ne s'affiche et les touches radio ne font rien.
- Touches par défaut, actives seulement quand le HUD est affiché (dans un véhicule, Spotify lancée, menu fermé) :
  - **J** : baisser le volume Spotify (par pas de 10 %) ;
  - **L** : monter le volume Spotify (par pas de 10 %) ;
  - **K** : lecture / pause ;
  - **B** : piste précédente ;
  - **N** : piste suivante.
- Le volume est celui de **Spotify** dans le mélangeur de volume de Windows (pas celui du jeu). Dix traits et un
  pourcentage l'affichent dans le HUD.
- Chaque touche se change dans `Vehicle > Spotify Radio` : `Volume Down Key`, `Volume Up Key`, `Play / Pause Key`,
  `Next Track Key`, `Previous Track Key`. Appuie sur la ligne, puis sur la nouvelle touche (Échap : aucune touche,
  Retour arrière : annuler).
- Une touche du HUD qui devient aussi une touche de raccourci du menu est laissée au raccourci.
- Les touches sont enregistrées dans `mods\éthan0l\settings.ini` : `spotify_key_voldown`, `spotify_key_volup`,
  `spotify_key_pause`, `spotify_key_next`, `spotify_key_prev`.
- L'ancienne option `Track on Screen` devient `Radio HUD` (`spotify_hud` dans `settings.ini`).
- Le HUD et ses touches demandent aussi `Spotify Radio` sur ON.
- Les touches des réglages du menu, les touches réservées et les touches de ViceHook (console, rechargement) sont refusées.

### Vérifié

- Compilation sans erreur ni avertissement (Visual Studio 2022 Build Tools, x64).
- Programme de test séparé, avec l'application Spotify réelle sur ce PC : détection, lecture / pause, piste suivante
  et précédente, et volume Spotify lu puis changé (90 % → 30 % → 90 %).
- **Pas encore testé en jeu** : l'affichage du HUD, les touches J / L / K / N / B, le lien avec la radio de la
  voiture, le P-996 LAZER et les jets 020 / 015A.

## 0.12.0-alpha — 19 décembre 2026

Nouvelle version de **éthan0l**, sur la base d'un menu open source (licence MIT).

### Nouveau : Spotify Radio

`Vehicle > Spotify Radio`

- Le menu **détecte l'application Spotify** lancée sur le PC (processus `Spotify.exe`, fenêtre, session audio).
- **La radio de la voiture fait le lien** : quand tu es dans un véhicule et que la radio est allumée, Spotify joue
  par la radio de la voiture. Si Spotify était en pause, il démarre. La station du jeu est coupée pendant ce temps
  (option `Mute Game Radio`, marquée EXP ; demande `Experimental Options` activé).
- Radio éteinte, ou tu descends du véhicule : la station du jeu revient et Spotify se met en pause, mais seulement
  si le menu l'a lancé lui-même.
- Commandes à la main : `Play / Pause Spotify`, `Next Track`, `Previous Track`.
- L'application Spotify doit déjà être lancée : le menu ne la démarre pas.
- Réglages dans `mods\éthan0l\settings.ini` : `spotify_on`, `spotify_mute`, `spotify_hud` (actifs par défaut).

### Nouveau : avion de chasse dans les avions

- Le **P-996 LAZER** (`lazer`) est maintenant dans `Spawner > Vehicle Spawner > Planes`, en plus de
  `Emergency & Military`.

### Correctif : jets 020 et 015A dans le sol

- Les jets **020** (`jet`) et **015A** (`jet2`) ne s'enfoncent plus dans le sol à l'apparition.
- Cause : leurs dimensions de modèle dépassaient les limites prévues pour une voiture. Le menu prenait alors une
  taille de voiture par défaut et posait le jet trop bas.
- Correctif : limites élargies pour les grands avions, grande taille de repli pour un avion sans dimensions,
  +1,5 m de hauteur au départ pour les avions et hélicoptères (ils se posent sur leur train), et remise à niveau
  plus tôt (1,2 m au lieu de 3 m) pour un avion descendu sous le sol.

### Repris du menu d'origine (0.14.0-alpha)

- Drivetrain & Sound (boîte, launch control, échappement, compte-tours).
- Auto Drive le long du trajet GPS, No Restricted Areas, Sprint Indoors.
- Wear Their Look après le chapitre de la prison, équipements et poursuite des gardes du corps.
- Locations dans la rue, Super Punch au contact, Put Clothes Back.
- Spooner, Sandbox, Workshop, 9 langues (ajout du polonais).
- ViceHook **0.20.0** est fourni dans le paquet : la nouvelle base en a besoin.

### Nom et interface

- Nom, interface, textes français et thème **éthan0l Bleu Premium** repris de la 0.11.1-alpha.
- Mises à jour automatiques désactivées dans le code et par défaut (`update_check=0`).

## 0.11.1-alpha — 13 décembre 2026

Première version publiée sous le nom **éthan0l**.

- Menu de base : version 0.11.1-alpha, licence MIT (voir `LICENSE` et `licenses/` du ZIP).
- Nom et interface : éthan0l. L'ancien nom ne s'affiche plus dans le menu.
- Langue de base : anglais (`en-US`). Français et sept autres langues inclus.
- Thème **éthan0l Bleu Premium** : fond bleu nuit, logo éthan0l, site et numéro de version masqués.
- Mises à jour automatiques désactivées (`update_check=0`).
- Correctif d'installation : le dossier de données est `mods\éthan0l` (avec l'accent).
- Ajout de `README.md` et de `TUTORIEL.md`.
