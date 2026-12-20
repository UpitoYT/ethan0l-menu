# TUTORIEL — installer et utiliser éthan0l

Ce guide explique l'installation et l'utilisation du menu **éthan0l** pour
GTA VI sur **Vodka**. Version **0.15.0-alpha** (base open source, licence MIT).

Le résumé des fonctions est dans le [README](README.md). Ce tutoriel donne les
étapes dans l'ordre.

## 1. Ce qu'il faut

- GTA VI, mode histoire. Le menu ne fonctionne pas en ligne.
- Vodka (dossier `vodka-win64`, avec `vodka.exe` et `vodka-launcher.exe`).
- Windows 64 bits.
- Une copie de ta sauvegarde avant de commencer.
- Un seul menu installé. Retire les autres menus avant de commencer.
- Sur Vodka, **tous les paramètres graphiques fonctionnent avec le menu**, avec les profils **PS5 Pro**, **Xbox Series X** et **Xbox Series S**.

## 2. Télécharger

Prends le fichier **`ethan0l-menu-v0.15.0-alpha.zip`** et son fichier `.sha256`.
Décompresse le ZIP. Ouvre le dossier `ethan0l-menu-v0.15.0-alpha`.

Le fichier `ethan0l.asi` seul ne suffit pas : il faut aussi le dossier
`mods\éthan0l` (langues, thèmes, logo, listes) et le nouveau `ViceHook.dll`.

## 3. Installer

1. Ferme complètement le jeu et `vodka-launcher.exe`.
2. Garde une copie de `mods\éthan0l\settings.ini` (ta langue, tes touches).
3. Copie `bin\xinput1_4.dll` dans le dossier du jeu (là où il y a `vodka.exe`).
   Si le fichier existe déjà, garde une copie de l'ancien.
4. Copie `mods\ViceHook.dll` dans `mods\` : il remplace l'ancien. C'est la
   version 0.20.0, nécessaire à la nouvelle base.
5. Copie `mods\ethan0l.asi` dans `mods\`.
6. Copie le dossier `mods\éthan0l` dans `mods\`. Vérifie le nom : **éthan0l**,
   avec l'accent sur le **é**. Fusionne avec l'ancien dossier, puis remets ton
   `settings.ini` dedans pour garder ta langue et tes touches.
7. Ne copie pas `README.md`, `TUTORIEL.md`, `CHANGELOG.md`, `LICENSE`, `NOTICE`,
   `licenses` ni le ZIP dans le dossier du jeu.

Sans l'accent dans `mods\éthan0l`, le menu ne trouve ni les langues, ni la
bannière, ni la police `pricedown`, ni les thèmes, ni les listes.

## 4. Premier lancement

1. Démarre le jeu avec `vodka-launcher.exe` (ou ton raccourci habituel).
2. Charge ta partie.
3. Appuie sur **F4** (manette : **RB + gauche**). Le menu s'ouvre à gauche.

| Action | Clavier | Manette |
| --- | --- | --- |
| Ouvrir ou fermer | F4 | RB + gauche |
| Choisir une ligne | Haut / Bas | Croix directionnelle |
| Changer une valeur | Gauche / Droite | Croix directionnelle |
| Valider | Entrée | X |
| Revenir | Retour arrière | O |

## 5. Comment ça marche

1. Le jeu démarre avec `vodka-launcher.exe`.
2. `xinput1_4.dll`, à la racine du jeu, charge ViceHook.
3. ViceHook (`mods\ViceHook.dll`) charge les plugins de `mods`, dont
   `mods\ethan0l.asi`.
4. Le menu lit ses fichiers dans `mods\éthan0l` :
   - `settings.ini` : langue, touches, thème, options Musique ;
   - `locales\` : textes des langues ;
   - `themes\` : thèmes, logo ;
   - `vehicles.txt`, `peds.txt`, `locations.txt`, `scenarios.txt`, etc. : listes.

Le menu dessine une surcouche au-dessus du jeu. Il ne remplace pas les fichiers
de GTA VI.

## 6. Les pages du menu

| Page | Utilité |
| --- | --- |
| `Player` | Vie, armure, god mode, mouvement, police, argent |
| `Weapons` | Armes, munitions, modes de tir, Aide à la visée, **Réinitialiser les réglages des armes** |
| `Vehicle` | Véhicule actuel, réparation, Drivetrain & Sound, Speedometer, **Music** |
| `Music` | Musique du PC (Spotify, YouTube Music, Apple Music, Deezer), lien avec la radio de la voiture, HUD et ses réglages |
| `Teleport` | Lieux, point de carte, téléportation |
| `Spawner` | Véhicules, piétons, gardes du corps |
| `World` | Heure, météo, trafic, police, gravité |
| `NPC Inspector` | Voir et modifier les piétons proches |
| `Visuals` | Effets visuels et affichage |
| `Creator & Freecam` | Caméra libre et création |
| `Spooner` | Placer et déplacer des objets |
| `Sandbox` | Outils bac à sable |
| `Workshop` | Thèmes et modules de la communauté |
| `Settings` | Langue, thème, touches, mises à jour |

Certaines lignes sont marquées **EXP** (expérimental) ou **N/A** (non
disponible). C'est normal pour une alpha.

Dans **Weapons**, la ligne **Reset All Weapon Settings** (français : « Réinitialiser les
réglages des armes ») remet à zéro tous les réglages des armes : munitions infinies, pas de
rechargement, effets d'impact et explosifs, mort en un coup, dispersion et recul, Aide à la
visée. Elle ne touche ni aux armes que tu portes, ni aux loadouts, ni aux armes enregistrées,
ni aux pièces montées, ni au Sandbox (Vehicle Gun...). Pour couper le Vehicle Gun : `F4 >
Sandbox > Vehicle Gun` sur OFF.

## 7. Music (Spotify, YouTube Music, Apple Music, Deezer), pas à pas

1. Sur le PC, ouvre ton application de musique et connecte-toi : **Spotify**, **YouTube Music**
   (application de bureau ou onglet dans le navigateur), **Apple Music** (ou iTunes) ou
   **Deezer**. Mets une chanson en lecture.
2. Dans le jeu : `F4 > Music` (ou `F4 > Vehicle > Music`).
3. Regarde les lignes d'état :
   - `Music App` : le nom de l'application reliée, ou « Aucune application de musique » ;
   - `Now Playing` : la chanson en cours ;
   - `Car Radio` : Radio allumée, Radio éteinte ou Aucun véhicule ;
   - `Radio Link` : ce que fait le lien en ce moment.
4. Monte dans une voiture et allume la radio. Le lien s'active : l'application joue par la
   radio de la voiture, la station du jeu est coupée et le **HUD Musique** s'affiche. Le panneau
   est translucide : le jeu reste visible derrière, et le texte reste lisible grâce à une fine
   ombre. En haut : la pastille de couleur et le nom de l'application, puis l'état.
5. Avec le HUD affiché :

| Touche | Action |
| --- | --- |
| **J** | Baisser le volume de l'application (−10 %) |
| **L** | Monter le volume de l'application (+10 %) |
| **K** | Lecture / pause |
| **B** | Piste précédente |
| **N** | Piste suivante |

6. Pour arrêter : éteins la radio ou descends de la voiture. L'application se met en pause, la
   radio du jeu revient.

Options :

- `Music Radio` : active ou coupe le lien (ON par défaut).
- `Mute Game Radio` (EXP) : coupe la station du jeu pendant que la musique joue. Demande
  `Settings > Experimental Options` activé.
- `Music HUD` : affiche le panneau et active ses touches (ON par défaut). **OFF : rien ne
  s'affiche et les touches radio ne font rien.** Le HUD et ses touches demandent aussi
  `Music Radio` sur ON.
- `HUD Settings` : règle le HUD :
  - `Position` : En bas à droite (défaut), En bas au centre, En haut à droite, En haut à gauche ;
  - `Size` : Petit, Normal (défaut), Grand ;
  - `Accent` : Accent du menu (défaut) ou Couleur du service (Spotify vert, YouTube Music rouge,
    Apple Music rose, Deezer violet) ;
  - `Opacity` : opacité du panneau sombre, 15 % à 100 % (défaut 60 %) ;
  - `Show Keys` : affiche ou masque les indications de touches.

Le volume est celui de l'application dans le mélangeur de volume de Windows, pas celui du jeu.

Changer les touches : dans `Music`, choisis `Volume Down Key`, `Volume Up Key`,
`Play / Pause Key`, `Next Track Key` ou `Previous Track Key`, appuie sur Entrée, puis sur la
nouvelle touche. Échap : aucune touche. Retour arrière : annuler.

Réglages enregistrés dans `mods\éthan0l\settings.ini` : `spotify_on`, `spotify_mute`,
`spotify_hud`, `spotify_key_voldown`, `spotify_key_volup`, `spotify_key_pause`,
`spotify_key_next`, `spotify_key_prev`, `music_hud_pos`, `music_hud_size`,
`music_hud_opacity`, `music_hud_accent`, `music_hud_keys` (1 = actif, 0 = coupé).

Si rien ne se passe : vérifie que l'application est lancée, que `Music HUD` est sur ON, et que
tu es bien dans un véhicule. Le journal `mods\ViceHook.log` contient des lignes `music:` qui
disent ce que fait le lien.

## 8. Voitures rares et exclusives (Standout)

`F4 > Spawner > Vehicle Spawner > Rares & exclusifs`

1. Ouvre le Vehicle Spawner.
2. Descends jusqu'à la catégorie **Rares & exclusifs** (nom anglais : `Rare & Exclusive`).
   Elle liste les **281 voitures Standout** du jeu, triées de A à Z : Royal Ruby Emerus,
   Andrew Node's Thrax, Preziosa Cheetah, 1010 Cheetah, Big Game Airboat...
3. Choisis une voiture et appuie sur Entrée : le menu fait apparaître son **modèle de base**.
   Exemple : Royal Ruby Emerus fait apparaître une Emerus.
4. La voiture apparaît avec le look normal du jeu. Le look unique de la Standout
   (peinture, pièces) n'est pas appliqué : il appartient à la voiture placée dans le monde.
5. Pour trouver une voiture par son nom : `Search in Rares & exclusifs` dans la catégorie,
   ou `Search All Vehicles` avec par exemple « royal », « emerus » ou « airboat ».

Pour garder une Standout trouvée en jeu **avec son look exact** : monte dedans, ouvre
`F4 > Spawner > Vehicle Spawner > Add Current Vehicle to List`. Elle est enregistrée sous
`Captured` avec son nom et ses pièces, et tu peux la refaire apparaître à l'identique.

Les modèles de base restent aussi dans leurs catégories d'origine (Super, Sports...).

## 9. Avions

`F4 > Spawner > Vehicle Spawner > Planes`

- **P-996 LAZER** : l'avion de chasse. Il est aussi dans `Emergency & Military`.
- **020** et **015A** : les grands jets. Ils se posent maintenant sur le sol
  au lieu de s'enfoncer.

Va sur une piste ou un endroit dégagé : un grand avion a besoin de place.

## 10. Langue

- Langue de base du paquet : **anglais** (`language=en-US`).
- Pour changer : `F4 > Settings > Language`, choisis la langue.
- Appuie sur **Insert** après le changement : ViceHook recharge le menu, qui
  relit la langue. Si Insert ne fait rien, relance le jeu.
- Ta langue est enregistrée dans `mods\éthan0l\settings.ini`.

Langues incluses : anglais, français, allemand, espagnol (Mexique), portugais
(Brésil), russe, turc, chinois, polonais.

## 11. Si le menu ne s'ouvre pas

1. Ferme le jeu, puis relance-le.
2. Vérifie ces fichiers :
   - `xinput1_4.dll` à la racine du jeu ;
   - `mods\ViceHook.dll` ;
   - `mods\ethan0l.asi` ;
   - `mods\éthan0l\settings.ini`.
3. Ouvre `mods\ViceHookLoader.log` : le chargeur doit avoir chargé ViceHook.
4. Ouvre `mods\ViceHook.log` : la dernière ligne doit parler de `ethan0l.asi`.
5. Vérifie qu'un autre menu n'est pas installé. Un seul menu à la fois.
6. Si l'antivirus a supprimé `xinput1_4.dll` ou `mods\ViceHook.dll`, autorise
   le dossier du jeu et réinstalle le menu.
7. Si F4 ne fait rien, change la touche dans `mods\éthan0l\settings.ini` :
   `menu_key=Home`, puis relance le jeu.

## 12. Mettre à jour

1. Ferme le jeu.
2. Garde une copie de `mods\éthan0l\settings.ini`.
3. Remplace `mods\ethan0l.asi`, `mods\ViceHook.dll` et le dossier `mods\éthan0l`.
4. Remets ton `settings.ini` dedans.
5. Relance le jeu.

Les mises à jour automatiques sont coupées (`update_check=0`).

## 13. Désinstaller

1. Ferme le jeu.
2. Supprime `mods\ethan0l.asi` et `mods\éthan0l`.
3. Garde `mods\ViceHook.dll` et `xinput1_4.dll` si un autre plugin les utilise.

Ne supprime pas `vodka.exe`, `vodka-launcher.exe`, `data\` ni `cache\`.

## 14. Limites

- alpha : certaines lignes sont EXP ou N/A ;
- mode histoire uniquement ;
- pas de saut de chapitre dans le menu ;
- Music : l'application de musique doit être lancée ; `Mute Game Radio` est expérimental ; dans
  un navigateur, le titre de la fenêtre doit montrer le nom du service ;
- Rares & exclusifs : le modèle de base apparaît, sans le look unique de la Standout ;
- la catégorie Rares & exclusifs (affichage, apparition des modèles de base, recherche
  par nom) n'a pas encore été vérifiée en jeu ;
- le HUD radio, ses touches, le lien radio / Spotify, le P-996 LAZER et le
  correctif des jets 020 / 015A : essais en jeu du 19 décembre (journal
  ViceHook.log), sans contrôle visuel à l'écran ;
- le HUD radio translucide (0.12.3) n'a pas encore été regardé à l'écran ;
- le bouton Réinitialiser les réglages des armes (0.12.4) a été utilisé en jeu (journal
  `ViceHook.log`) ;
- le nouvel onglet Music, le HUD Musique et ses réglages (0.12.5) n'ont pas encore été utilisés
  en jeu.

## 15. Sécurité

- Sauvegarde tes parties avant d'installer un mod.
- Ne joue pas en ligne avec le menu.
- Garde la licence MIT avec le menu.
