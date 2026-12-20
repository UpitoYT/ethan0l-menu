# éthan0l — menu de mods pour GTA VI (Vodka)

Menu de mods pour le **mode histoire** de GTA VI, sur **Vodka** (émulation Xbox Series).
Version **0.15.1-alpha**, sur la base d'un menu open source sous licence MIT.

> La **0.15.1-alpha** est la version la plus complète et la plus stable : elle reprend la 0.15.0-alpha
> (onglet Music) avec l'onglet Workshop retiré.
Langue de base : **anglais**. Le français est inclus.

> Projet de fan, non officiel. Mode histoire uniquement, jamais en ligne.
> Sauvegarde tes parties avant d'installer un mod.
> Aucun fichier de GTA VI n'est inclus : il faut ta propre copie du jeu.
> GTA VI et GTA sont des marques de Take-Two Interactive. Ce projet n'est pas
> affilié à Rockstar Games, à Take-Two, à Vodka ni aux auteurs du menu d'origine.

**Guide pas à pas : [TUTORIEL.md](TUTORIEL.md)**

## Nouveautés de la 0.15.1-alpha

### Onglet Workshop retiré

- L'onglet **Workshop** n'est plus dans le menu principal (`F4`).
- La ligne **Workshop** est aussi retirée de `Settings`.
- Le Workshop reste toujours coupé : le menu ne contacte plus kerosene.gg et n'installe ni thème ni
  module depuis ce service.
- Rien d'autre ne change : l'onglet Music, le HUD, les voitures Standout et les armes sont les mêmes.

## Nouveautés de la 0.15.0-alpha (reprise de la 0.12.5-alpha)

### Onglet Music : Spotify, YouTube Music, Apple Music et Deezer

`F4 > Music` (en français : `F4 > Musique`) — aussi dans `F4 > Vehicle > Music`

- Nouvel onglet **Music** dans le menu principal : un seul endroit pour la musique du PC.
- **Quatre applications reconnues** : Spotify, YouTube Music, Apple Music et Deezer. Le menu
  utilise celle qui joue (ou, sinon, celle qui est ouverte) ; il ne la démarre jamais.
  - **Spotify** : l'application Windows (`Spotify.exe`).
  - **YouTube Music** : l'application de bureau (YouTube Music Desktop / Pear Desktop) ; dans un
    navigateur, l'onglet YouTube Music (son titre contient « YouTube Music »).
  - **Apple Music** : l'application Apple Music du Microsoft Store ; iTunes est aussi reconnu.
  - **Deezer** : l'application Deezer pour Windows ; dans un navigateur, l'onglet Deezer.
- **Comment il voit la musique** : par les **sessions multimédias de Windows** (les mêmes que le
  panneau média de Windows, touche volume / Win+G). Elles donnent le titre, l'artiste, l'état
  (en lecture / en pause) et les commandes lecture / pause, piste suivante et précédente, pour
  toutes ces applications. Le volume est celui de l'application dans le mélangeur de volume de
  Windows. Si une application n'apparaît pas dans ces sessions, le menu se rabat sur ses
  processus, sa fenêtre et son audio (titre lu dans la fenêtre quand elle l'affiche, touches
  média envoyées à la fenêtre).
- **La radio de la voiture fait le lien**, comme avant : radio allumée, l'application joue et la
  station du jeu est coupée (`Mute Game Radio`, EXP) ; radio éteinte ou à pied, l'application se
  met en pause (seulement si le menu l'a lancée).
- **HUD Musique (ex-HUD radio)** : même panneau translucide style GTA VI, avec la pastille de
  couleur et le nom de l'application, l'état, le titre, l'artiste, les barres de volume et les
  touches. Touches par défaut : **J / L** volume, **K** lecture / pause, **B** précédent,
  **N** suivant.
- **Réglages du HUD** : nouvelle page `Music > HUD Settings` (français : `Musique > Réglages du
  HUD`) :
  - `Position` : En bas à droite (défaut), En bas au centre, En haut à droite, En haut à gauche ;
  - `Size` : Petit (85 %), Normal (100 %, défaut), Grand (120 %) ;
  - `Accent` : Accent du menu (défaut) ou Couleur du service (Spotify vert, YouTube Music rouge,
    Apple Music rose, Deezer violet) — la ligne du haut et les barres de volume ;
  - `Opacity` : opacité du panneau sombre, de 15 % à 100 % par pas de 5 (défaut 60 %) ;
  - `Show Keys` : affiche ou masque les indications de touches (défaut : affichées).
- Lignes du menu : `Music Radio` (le lien, ON par défaut), `Mute Game Radio` (EXP), `Music HUD`
  (le panneau et ses touches, ON par défaut), `HUD Settings`, `Play / Pause`, `Next Track`,
  `Previous Track`, les cinq touches, et les infos `Music App`, `Now Playing`, `Car Radio`,
  `Radio Link`.
- Réglages dans `settings.ini` : les anciens noms sont gardés (`spotify_on`, `spotify_mute`,
  `spotify_hud`, `spotify_key_voldown`, `spotify_key_volup`, `spotify_key_pause`,
  `spotify_key_next`, `spotify_key_prev`) ; nouveaux : `music_hud_pos` (0–3), `music_hud_size`
  (0–2), `music_hud_opacity` (15–100), `music_hud_accent` (0 = accent du menu, 1 = couleur du
  service), `music_hud_keys` (1/0).
- Traductions : nouvelles chaînes dans les 9 langues (français dans `fr-FR`).
- À vérifier en jeu : l'onglet Music, le HUD et ses réglages, avec chaque application.

## Nouveautés de la 0.12.4-alpha

### Armes : bouton « Réinitialiser les réglages des armes »

`F4 > Weapons > Reset All Weapon Settings` (en français : « Réinitialiser les réglages des armes »)

- Nouveau bouton dans le menu **Armes**. Un appui remet tous les réglages des armes à leur
  valeur par défaut :
  - **Ammo** : `Infinite Ammo` et `No Reload` désactivés ;
  - **Bullets & Gun Modes** : `Impact Effect` sur Off, `Explosion Type` 0, `Explosion Size`
    1.0x, `Explosion Sound` activé, `One-Hit Kills` désactivé ;
  - **Gunplay** (dans Bullets & Gun Modes et Customize Weapons) : `No Spread` et `No Recoil`
    désactivés, `Spread`, `Bloom While Firing`, `Bloom per Shot` et `Bloom Recovery` à 100 % ;
  - **Aim Assist** : `Mode` sur Off, et toutes ses lignes à leur valeur par défaut
    (`Aim Part` Head, `Target Filter` Hostile, Police & Gangs, `FOV Radius` 12 %, `Max Distance`
    100 m, `Damage` 100, les trois interrupteurs activés).
- **Seulement les armes** : les armes que tu portes, les loadouts, les armes enregistrées et
  les pièces montées sur les armes ne changent pas. Le Sandbox (`Vehicle Gun` et les autres
  armes du Sandbox) et les autres pages ne changent pas non plus.
- Pour couper le `Vehicle Gun` (le mod qui tire un véhicule à chaque balle) :
  `F4 > Sandbox > Vehicle Gun` sur OFF (ou `Vehicle Gun Settings`). Ce bouton-ci ne le touche pas.
- Une notification confirme : « Réglages des armes remis par défaut » (anglais : « Weapon
  settings back to their defaults »).

## Nouveautés de la 0.12.3-alpha

### HUD radio Spotify translucide

`F4 > Vehicle > Spotify Radio > Radio HUD`

- Le panneau du HUD radio est maintenant **translucide** : on voit le jeu derrière
  (environ 55 à 60 % d'opacité, environ 65 à 70 % avec l'ombre du panneau, au lieu de
  94 % avant). Il reste assez sombre pour que le texte soit lisible, mais il n'est pas
  invisible.
- L'ombre sous le panneau est adoucie, et chaque texte (Spotify, état, titre, artiste,
  volume, touches) a une fine ombre sombre pour rester lisible sur le jeu.
- Les petits textes (état, artiste, volume, pourcentage, touches) sont un peu plus
  opaques qu'avant pour rester lisibles sur les scènes claires.
- Rien d'autre ne change : mêmes touches (J / L / K / B / N), même option `Radio HUD`.

## Nouveautés de la 0.12.2-alpha

### Voitures rares et exclusives (Standout)

`F4 > Spawner > Vehicle Spawner > Rares & exclusifs`

- Nouvelle catégorie **Rares & exclusifs** (nom anglais : `Rare & Exclusive`) : les
  **281 voitures Standout** du jeu, listées par leur nom (Royal Ruby Emerus,
  Andrew Node's Thrax, Preziosa Cheetah, 1010 Cheetah, Big Game Airboat...), de A à Z.
- Ce sont les voitures uniques des 25 séries du jeu (Ultra-Luxe, Street Racer, Retro,
  Leonida Man, Blinged Up...). Le jeu les appelle *Standout Vehicles* et les range
  dans l'onglet Standout du menu Progression.
- Choisis une voiture et appuie sur Entrée : le menu fait apparaître son **modèle de base**.
  Exemple : Royal Ruby Emerus fait apparaître une Emerus.
- **Le look n'est pas appliqué** : la peinture et les pièces uniques appartiennent à la
  voiture placée dans le monde, pas au modèle. La voiture apparaît avec le look normal
  du jeu, comme les autres voitures du Spawner.
- La recherche trouve aussi ces noms : `Search in Rares & exclusifs`, ou
  `Search All Vehicles` avec par exemple « royal », « emerus » ou « airboat ».
- Pour garder une Standout trouvée en jeu **avec son look exact** : monte dedans et utilise
  `F4 > Spawner > Vehicle Spawner > Add Current Vehicle to List`. Elle est enregistrée
  sous `Captured` avec son nom et ses pièces.
- Les modèles de base restent aussi dans leurs catégories d'origine (Super, Sports...).
- Le nom de la catégorie est traduit dans les 9 langues (français : « Rares & exclusifs »).

## Nouveautés de la 0.12.1-alpha

### HUD radio Spotify (style GTA VI)

`F4 > Vehicle > Spotify Radio > Radio HUD`

- Dans un véhicule, un panneau translucide s'affiche en bas à droite : le nom Spotify,
  l'état (en lecture / en pause), le titre en grand, l'artiste, la barre de volume
  et les touches.
- **C'est une option** : `Radio HUD` = OFF, rien ne s'affiche et les touches ne font rien.
  Il faut aussi `Spotify Radio` sur ON (le lien et le HUD vont ensemble).
- En pause, la dernière chanson connue reste affichée, en plus sombre.
- Touches par défaut, actives seulement quand le HUD est affiché (dans un véhicule,
  Spotify lancée, menu fermé) :

| Touche | Action |
| --- | --- |
| **J** | Baisser le volume Spotify (−10 %) |
| **L** | Monter le volume Spotify (+10 %) |
| **K** | Lecture / pause |
| **B** | Piste précédente |
| **N** | Piste suivante |

- Le volume est celui de **Spotify** dans le mélangeur de volume de Windows, pas
  celui du jeu. Dix traits et un pourcentage l'affichent dans le HUD.
- Chaque touche se change dans `Vehicle > Spotify Radio` (lignes `Volume Down Key`,
  `Volume Up Key`, `Play / Pause Key`, `Next Track Key`, `Previous Track Key`).

## Music (Musique)

`F4 > Music` (aussi `F4 > Vehicle > Music`)

- Le menu **détecte l'application de musique lancée sur le PC** : Spotify, YouTube Music, Apple
  Music ou Deezer. La ligne `Music App` affiche celle qui est reliée en ce moment.
- **La radio de la voiture fait le lien** : dans un véhicule, quand la radio est allumée,
  l'application joue par la radio de la voiture. Si elle était en pause, elle démarre. La
  station du jeu est coupée pendant ce temps (`Mute Game Radio`, EXP).
- Radio éteinte, ou tu descends du véhicule : la station du jeu revient et l'application se met
  en pause (seulement si le menu l'a lancée).
- Commandes dans le menu : `Play / Pause`, `Next Track`, `Previous Track`, plus les cinq touches
  du HUD.
- Options : `Music Radio` (le lien), `Mute Game Radio` (EXP : coupe la station du jeu ; demande
  `Settings > Experimental Options` activé), `Music HUD` (le panneau et ses touches), `HUD
  Settings` (position, taille, accent, opacité, indications de touches). Actives par défaut.
- L'application doit **déjà être lancée** sur le PC : le menu ne la démarre pas.

## Avions

- Le **P-996 LAZER** (avion de chasse) est dans
  `F4 > Spawner > Vehicle Spawner > Planes`.
- Les jets **020** et **015A** ne s'enfoncent plus dans le sol à l'apparition.

## Repris du menu d'origine (0.14.0-alpha)

- Drivetrain & Sound, Auto Drive le long du trajet GPS, No Restricted Areas, Sprint Indoors.
- Wear Their Look après le chapitre de la prison, équipements et poursuite des gardes du corps.
- Locations dans la rue, Super Punch au contact, Put Clothes Back.
- Spooner, Sandbox, Workshop, 9 langues (ajout du polonais).

## Contenu du paquet

Le ZIP de release contient un dossier `ethan0l-menu-v0.15.1-alpha` :

| Chemin | Rôle |
| --- | --- |
| `bin\xinput1_4.dll` | Chargeur ViceHook (à copier à la racine du jeu) |
| `mods\ViceHook.dll` | Hôte de plugins, version 0.20.0 |
| `mods\ethan0l.asi` | Le menu |
| `mods\éthan0l\` | Réglages, langues, thèmes, logo, bannière, listes |
| `TUTORIEL.md` | Guide pas à pas d'installation et d'utilisation |
| `README.md` | Ce fichier |
| `CHANGELOG.md` | Journal des versions |
| `LICENSE`, `NOTICE` | Licence MIT du menu d'origine et modifications |
| `licenses\` | Licences et attributions des composants |
| `SHA256SUMS.txt` | Empreintes SHA-256 des fichiers |

## Installation (Vodka)

Le dossier du jeu est celui qui contient `vodka.exe` (ici `vodka-win64(3)`).

1. Ferme le jeu et `vodka-launcher.exe`.
2. Garde une copie de `mods\éthan0l\settings.ini` (ta langue, tes touches).
3. Copie `bin\xinput1_4.dll` à la racine du jeu (garde l'ancien s'il existe déjà).
4. Copie `mods\ViceHook.dll` dans `mods\` : il remplace l'ancien (version 0.20.0,
   nécessaire à la nouvelle base).
5. Copie `mods\ethan0l.asi` dans `mods\`.
6. Copie le dossier `mods\éthan0l` dans `mods\`. Vérifie le nom : **éthan0l**, avec
   l'accent sur le **é**. Fusionne si le dossier existe déjà, puis remets ton
   `settings.ini` pour garder ta langue et tes touches.
7. Ne copie pas `README.md`, `TUTORIEL.md`, `CHANGELOG.md`, `LICENSE`, `NOTICE`,
   `licenses` ni le ZIP dans le dossier du jeu.

## Lancer

1. Démarre le jeu avec `vodka-launcher.exe` (ou ton raccourci habituel).
2. Charge ta partie.
3. Appuie sur **F4** (manette : **RB + gauche**).

## Paramètres graphiques (Vodka)

Sur **Vodka**, **tous les paramètres graphiques fonctionnent avec le menu éthan0l**, avec les trois profils graphiques :

- **PS5 Pro** (Vodka 0.8.0 et plus récent) ;
- **Xbox Series X** ;
- **Xbox Series S**.

Change de profil de console ou de réglages graphiques dans Vodka comme tu veux : le menu continue de fonctionner.

## Commandes

| Touche | Action |
| --- | --- |
| **F4** | Ouvrir ou fermer le menu |
| **F11** | Voler (noclip) |
| **F1** | Ghost |
| **F3** | Nettoyer (clean) |
| **F12** | Première personne |
| **End** | Téléportation vers le point de carte |
| **Page Down** | Annuler le dernier téléport |

Touches modifiables dans `F4 > Settings > Hotkeys` ou dans `mods\éthan0l\settings.ini`.

## Music : mode d'emploi

1. Lance ton application de musique sur le PC (Spotify, YouTube Music, Apple Music ou Deezer) et
   connecte-toi. Mets une chanson en lecture (ou laisse-la en pause : le menu la lancera en
   voiture).
2. Dans le jeu : `F4 > Music`. Vérifie la ligne `Music App` (le nom de l'application reliée, ou
   « Aucune application de musique »).
3. Monte dans une voiture. Avec la radio allumée, le lien s'active :
   - l'application joue, la station du jeu est coupée (`Mute Game Radio`, EXP) ;
   - le HUD Musique s'affiche en bas à droite (`Music HUD`).
4. Avec le HUD affiché : **J / L** pour le volume, **K** pour lecture / pause, **B / N** pour
   piste précédente / suivante.
5. Pour revenir à la radio du jeu : éteins la radio (roue des stations) ou descends de la
   voiture. L'application se met en pause.
6. Pour couper le lien : `Music Radio` = OFF. Pour retirer seulement le HUD et ses touches :
   `Music HUD` = OFF. Pour régler le HUD : `HUD Settings` (position, taille, accent, opacité,
   indications de touches).

Comment le menu voit la musique : par les **sessions multimédias de Windows** (le panneau média
de Windows) pour Spotify, l'application Apple Music (et iTunes), l'application Deezer,
l'application YouTube Music quand elle s'y inscrit, et les sites de musique ouverts dans
Chrome, Edge, Opera ou Firefox quand le titre de la fenêtre nomme le service (« ... -
YouTube Music », « Deezer »...). Sans session, il regarde les processus, la fenêtre (titre) et
l'audio de l'application.

Limites :

- L'application doit être lancée. Le menu ne la démarre pas.
- Dans un navigateur, il faut que le titre de la fenêtre montre le nom du service (l'onglet
  YouTube Music ou Deezer actif). Un autre onglet au premier plan peut empêcher la
  reconnaissance.
- Apple Music : Windows peut donner l'artiste et l'album ensemble dans le champ artiste
  (« Artiste — Album ») ; le HUD affiche alors les deux sur la ligne artiste.
- `Mute Game Radio` utilise une commande radio du jeu non vérifiée : si elle ne marche pas sur
  ta version, la station du jeu reste audible (marquée EXP). Elle demande aussi
  `Settings > Experimental Options` activé.
- Mode histoire uniquement.

Réglages dans `settings.ini` : `spotify_on`, `spotify_mute`, `spotify_hud`,
`spotify_key_voldown`, `spotify_key_volup`, `spotify_key_pause`, `spotify_key_next`,
`spotify_key_prev`, `music_hud_pos`, `music_hud_size`, `music_hud_opacity`,
`music_hud_accent`, `music_hud_keys`.

## Langue

- Langue de base : **anglais** (`language=en-US`).
- Pour changer : `F4 > Settings > Language`, choisis la langue, puis appuie sur
  **Insert** (touche Reload Plugins de ViceHook). Si Insert ne fait rien, relance le jeu.
- Langues incluses : anglais, français, allemand, espagnol (Mexique), portugais
  (Brésil), russe, turc, chinois, polonais.

## Mise à jour

1. Ferme le jeu.
2. Garde `mods\éthan0l\settings.ini`.
3. Remplace `mods\ethan0l.asi` et `mods\ViceHook.dll` par ceux du paquet.
4. Copie le dossier `mods\éthan0l` du paquet sur l'ancien (fusionne), puis remets ton
   `settings.ini`.
5. Relance le jeu.

Les mises à jour automatiques sont désactivées (`update_check=0`).

## Désinstallation

1. Ferme le jeu.
2. Supprime `mods\ethan0l.asi` et `mods\éthan0l`.
3. Garde `mods\ViceHook.dll` et `xinput1_4.dll` si un autre plugin les utilise.

## Vérifier les fichiers

Dans le dossier du paquet :

```powershell
Get-FileHash .\mods\ethan0l.asi -Algorithm SHA256
```

Compare avec `SHA256SUMS.txt`. Le ZIP a son empreinte dans le fichier `.sha256`.

## Ce qui a été vérifié

- Compilation sans erreur ni avertissement (Visual Studio 2022 Build Tools, x64).
- Programme de test séparé, avec l'application Spotify réelle sur ce PC :
  détection, lecture / pause, piste suivante et précédente, volume Spotify lu et
  changé (90 % → 30 % → 90 %).
- Liste Rares & exclusifs : 643 lignes dans `vehicles.txt` (362 + 281 Standout), 18 catégories,
  281 noms uniques, chaque modèle de base présent dans `vehicles.txt` ; `validate_locales.py` OK.
- 0.12.4 : compilation sans erreur ni avertissement ; `validate_locales.py` OK (24 054 clés
  anglaises, 9 langues). Le bouton a été utilisé en jeu (journal `ViceHook.log` : « Réglages des
  armes remis par défaut »).
- 0.12.5 : compilation sans erreur ni avertissement ; `validate_locales.py` OK (24 091 clés
  anglaises, 9 langues). Programme de test séparé sur ce PC : lecture des sessions multimédias de
  Windows (SMTC) et reconnaissance des quatre services d'après leur identifiant d'application
  (Spotify, Apple Music, iTunes, Deezer, YouTube Music). L'onglet Music, le HUD et ses réglages
  n'ont pas encore été utilisés en jeu ; aucune des quatre applications n'était ouverte pendant
  les essais du programme de test.
- 0.12.3 : compilation sans erreur ni avertissement. Le HUD translucide n'a pas encore été
  regardé à l'écran.
- **Pas encore testé en jeu** : l'affichage de la catégorie Rares & exclusifs, l'apparition des
  modèles de base et la recherche par nom, le rendu du HUD radio translucide et le nouvel onglet
  Music (0.12.5).
- 0.12.1 : essais en jeu du 19 décembre (journal `ViceHook.log` : lien Spotify on/off, touches de
  volume, titres lus) ; le HUD radio et le P-996 LAZER n'ont pas été contrôlés à l'écran.

## Licence et crédits

Le menu est une version modifiée d'un menu open source publié sous **licence MIT**.
Le copyright d'origine et le texte complet de la licence sont à la racine (`LICENSE`). Les attributions des composants sont dans `licenses\`. Ces fichiers
doivent rester avec le binaire et dans chaque release.

## Limites connues

- Version **alpha** : certaines lignes sont marquées EXP ou N/A.
- Mode histoire uniquement. Ne l'utilise pas en ligne.
- Le menu ne saute pas les chapitres.
- Un seul menu à la fois.
- Rares & exclusifs : la voiture apparaît avec son modèle de base ; le look unique de la Standout
  n'est pas appliqué (pour une Standout trouvée en jeu, utilise `Add Current Vehicle to List`).
- Armes : `Reset All Weapon Settings` remet les réglages des pages Armes à leur valeur par défaut ;
  il ne touche ni au Sandbox (`Vehicle Gun`...), ni aux loadouts, ni aux armes et pièces enregistrées.
- Music : voir les limites plus haut.
