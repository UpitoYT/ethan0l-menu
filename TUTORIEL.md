# TUTORIEL — installer et utiliser éthan0l

Ce guide explique l'installation et le fonctionnement du menu **éthan0l** pour
GTA VI sur **LarpCity**. Version **0.14.0-alpha**.

Le guide complet des commandes est dans le [README](README.md). Ce tutoriel
donne les étapes dans l'ordre.

## 1. Ce qu'il faut

- GTA VI, mode histoire. Le menu ne fonctionne pas en ligne.
- LarpCity **v1.3.1 — Windows AMD (FULL)**, avec le lanceur `series-x.cmd`.
- Windows 64 bits. Testé sur Windows 11 build 26300.
- Le jeu lancé au moins une fois, pour que `configure.cmd` ait trouvé le dossier
  du jeu.
- Une copie de la sauvegarde `Larp\data\7952987A\saves`.
- Un seul menu installé. Retire les autres menus avant de commencer.

## 2. Télécharger

Ouvre la release :

<https://github.com/UpitoYT/ethan0l-menu/releases/tag/v0.14.0-alpha>

Prends le fichier **`ethan0l-menu-v0.14.0-alpha.zip`**. C'est l'installation
complète (ViceHook 0.20.0 + chargeur + menu + données).

Le fichier `ethan0l.asi` seul ne suffit pas : il manque les textes, les thèmes,
le logo et les listes. Utilise le ZIP pour une première installation.

Le fichier `.sha256` permet de vérifier le ZIP. Sous Windows :

```powershell
Get-FileHash .\ethan0l-menu-v0.14.0-alpha.zip -Algorithm SHA256
```

Compare le résultat avec le contenu de `ethan0l-menu-v0.14.0-alpha.zip.sha256`.

## 3. Installer

1. Ferme complètement le jeu.
2. Copie le dossier `Larp\data\7952987A\saves` ailleurs. Garde cette copie.
3. Décompresse le ZIP. Ouvre le dossier `ethan0l-menu-v0.14.0-alpha`.
4. Copie le dossier `bin` du paquet dans `Larp\bin`, en fusionnant.
   Si `bin\xinput1_4.dll` existe déjà, garde une copie de l'ancien fichier.
5. Copie le dossier `mods` du paquet dans `Larp\mods`, en fusionnant.
   `mods\ViceHook.dll` passe en version 0.20.0.
6. Facultatif : `sdl3\SDL3.dll` (manettes PlayStation et Switch). Copie
   `SDL3.dll` dans `Larp\bin` seulement si tu utilises ce type de manette.
7. Vérifie le nom du dossier de données : **`mods\éthan0l`**, avec l'accent sur
   le **é**. Le menu lit ce nom exact.
8. Ne copie pas `README.md`, `TUTORIEL.md`, `CHANGELOG.md`, `LICENSE`,
   `NOTICE`, `SHA256SUMS.txt`, `licenses` ni le ZIP dans le dossier du jeu.

Sans l'accent dans `mods\éthan0l`, le menu ne trouve pas les langues, la
bannière, la police `pricedown`, les thèmes, les listes de véhicules, de piétons,
de lieux et de scénarios.

### Mise à jour depuis 0.11.1-alpha

1. Ferme le jeu.
2. Garde une copie de `mods\éthan0l\settings.ini` (ta langue, ton thème, tes
   touches).
3. Remplace `bin\xinput1_4.dll`, `mods\ViceHook.dll`, `mods\ethan0l.asi` et
   `mods\éthan0l` par ceux du ZIP.
4. Remets ton `settings.ini` dans `mods\éthan0l`.
5. Relance le jeu.

## 4. Premier lancement

1. Double-clique `series-x.cmd`.
2. Attends le chargement de la partie.
3. Appuie sur **F4** (manette : **RB + gauche**).
4. Le menu s'ouvre à gauche de l'écran. Le paquet neuf démarre en **anglais**.

Commandes de base :

| Action | Clavier | Manette |
| --- | --- | --- |
| Ouvrir ou fermer | F4 | RB + gauche |
| Choisir une ligne | Haut / Bas | Croix directionnelle |
| Changer une valeur | Gauche / Droite | Croix directionnelle |
| Valider | Entrée | X |
| Revenir | Retour arrière | O |

Si F4 ne fait rien, va au point 14.

## 5. Comment ça marche

Le menu n'est pas un programme séparé. Il se charge avec le jeu :

1. `series-x.cmd` appelle `bin\launch.ps1`.
2. `launch.ps1` démarre `bin\larp.exe` avec le profil **Xbox Series X**.
3. `bin\xinput1_4.dll` (le chargeur de ViceHook) charge `mods\ViceHook.dll`.
4. ViceHook charge les plugins de `mods`, dont `mods\ethan0l.asi`.
5. Le menu lit ses fichiers dans `mods\éthan0l` :
   - `settings.ini` : langue, touches, thème ;
   - `locales\` : textes des langues ;
   - `themes\` : thèmes et logo ;
   - `vehicles.txt`, `peds.txt`, `locations.txt`, `scenarios.txt` : listes.

Le menu dessine une surcouche au-dessus du jeu. Il ne remplace pas les fichiers
de GTA VI. Les fonctions d'argent changent l'état de la partie : sauvegarde
avant de les utiliser.

Le menu est une version modifiée d'un menu open source sous licence MIT. Le
texte de licence est dans `LICENSE` et, dans le ZIP, dans `licenses\`.

## 6. Les pages du menu

Le menu 0.14.0 reprend toutes les pages de Kerosene 0.14.0. Les principales :

| Page | Utilité |
| --- | --- |
| `Player` | Vie, armure, god mode, mouvement, police, argent |
| `Weapons` | Toutes les armes, `Give Weapons`, **`Customize Weapons`**, `Saved Weapons`, `Loadouts`, munitions |
| `Vehicle` | Véhicule actuel, réparation, options, modification |
| `Spawner` | Véhicules (dont `Planes`), piétons, gardes du corps |
| `Teleport` | Lieux, point de carte, téléportation, lieux sauvegardés |
| `World` | Heure, météo, trafic, police, gravité |
| `NPC Inspector` | Voir et modifier les piétons proches |
| `Visuals` | Effets visuels et affichage |
| `Creator & Freecam` | Caméra libre et création |
| `Mission` | Options de mission disponibles |
| `Settings` | Langue, thème, touches, `Reload Menu`, mises à jour |
| `Addons` | Autres plugins (facultatif) |

Certaines lignes sont marquées **EXP** (expérimental) ou **N/A** (non
disponible). C'est normal pour une alpha.

## 7. Atelier d'armes (sans Ammu-Nation)

`F4 > Weapons > Customize Weapons`

1. Prends une arme en main (ou `Weapons > Give Weapons`).
2. Ouvre `Customize Weapons`.
3. Choisis une pièce parmi celles du jeu (canon, crosse, chargeur, lunette,
   **silencieux**…).
4. Choisis la **finition** parmi celles du jeu (**or**, argent, noir,
camouflage… selon ce que le jeu propose), puis la couleur
   et la variante unique.
5. Les statistiques de l'arme s'affichent et se mettent à jour.
6. `Saved Weapons` enregistre l'arme personnalisée (200 emplacements).
   `Loadouts` enregistre un équipement complet (200 emplacements).

Aucun magasin ni PNJ n'est nécessaire : tout se fait depuis le menu.

## 8. Avions (020, 015A, P-996 LAZER)

`F4 > Spawner > Vehicle Spawner > Planes`

- **020** et **015A** : ils apparaissent au-dessus du sol et retombent sur leurs
  roues. Correction à confirmer en jeu.
- **P-996 LAZER** : l'avion de chasse est maintenant dans `Planes` (il reste
  aussi dans `Emergency & Military`).
- Tous les avions et hélicoptères sont posés 1,5 m plus haut que les voitures.

## 9. Reload Menu, langue et thème

- Langue de base du paquet : **anglais** (`language=en-US`).
- Pour changer la langue : `F4 > Settings > Language`, choisis une langue.
- Puis `F4 > Settings > Reload Menu` (juste sous `Language`), ou la touche
  **Insert** (Reload Plugins de ViceHook).
- `Reload Menu` enregistre `settings.ini` tout de suite, puis recharge éthan0l :
  la nouvelle langue ou le nouveau thème s'applique immédiatement.
- Si le menu répond encore mais n'applique pas la langue ou le thème :
  `Settings > Reload Menu`. S'il est bloqué, planté ou ne s'ouvre plus :
  appuie sur **Insert** (Reload Plugins de ViceHook, il fonctionne menu fermé),
  ou relance le jeu. La langue est déjà enregistrée dans
  `mods\éthan0l\settings.ini`.

Langues incluses : anglais, français, allemand, espagnol (Mexique), portugais
(Brésil), russe, turc, chinois et polonais.

## 10. Argent

Dans le menu :

`F4 > Player > Cash & Bank`

- `Cash Amount` : montant entre **1 000 $** et **20 000 $**.
- `Set Cash` : met le portefeuille à ce montant.
- `Add Cash` : ajoute ce montant.
- `Add Cash from $0` : fonctionne même avec un portefeuille vide.
- `BuckMe Amount`, puis `Add BuckMe` : argent de banque (marqué EXP).

Le portefeuille est limité à **20 000 $**. La ligne `Cash` change tout de suite.
Le HUD du jeu se met à jour après un achat ou en ouvrant un magasin.

Cette route n'a pas encore été vérifiée en jeu. Sauvegarde ta partie avant.

## 11. Véhicules, armes et police

### Véhicules

`F4 > Spawner > Vehicle Spawner`, puis une catégorie :

- `Coupes & Sedans`, `SUVs & Pickups`, `Sports`, `Super` ;
- `Motorcycles & Bicycles` ;
- `Boats` : reste près de l'eau ;
- `Planes` : va à l'aéroport ou sur une piste (020, 015A, P-996 LAZER…) ;
- `Helicopters` : un endroit dégagé suffit.

Par défaut, `Spawn Inside` est actif : tu apparais dans le véhicule.

### Armes

`F4 > Weapons > Give Weapons`. Choisis une arme, puis valide.

### Police

Enlever :

- `World > Traffic & Peds > No Random Police` = ON (EXP) : plus de patrouilles.
  Les policiers d'un niveau de recherche viennent encore.
- `Player > Wanted Level > Police Ignore You` = ON.
- `Player > Wanted Level > Heat > Clear Heat` : arrête la recherche en cours.
- `Player > Wanted Level > Never Wanted` = ON.

Remettre : repasse ces options à OFF.

Ajouter : `Spawner > Ped Spawner > Police & Law`, ou
`Spawner > Vehicle Spawner > Police & Service`.

## 12. Chapitres

Le menu **ne saute pas les chapitres**. Cette version n'a pas de fonction pour
cela, et aucun réglage du menu ne modifie l'histoire.

Le saut se fait avec un éditeur de sauvegarde, sur une **copie** :

1. Fais une sauvegarde manuelle dans le jeu, puis ferme le jeu.
2. Copie `Larp\data\7952987A\saves` ailleurs.
3. Ouvre la copie dans un éditeur de sauvegarde pour GTA VI / LarpCity.
4. Choisis le début du chapitre voulu, applique, puis télécharge la sauvegarde.
5. Remplace `saves` par la version modifiée.
6. Relance le jeu et charge la partie.

Un éditeur de sauvegarde n'est pas inclus dans ce dépôt.

## 13. Mettre à jour

1. Ferme le jeu.
2. Garde une copie de `mods\éthan0l\settings.ini`.
3. Remplace `mods\ethan0l.asi`, `mods\ViceHook.dll`, `bin\xinput1_4.dll` et
   `mods\éthan0l` (garde tes thèmes personnels).
4. Remets ton `settings.ini` pour garder ta langue et tes touches.
5. Relance le jeu.

Les mises à jour automatiques sont coupées (`update_check=0`). Ne lance pas une
mise à jour du menu : elle peut remplacer le thème et les textes éthan0l.

## 14. Si le menu ne s'ouvre pas

1. Ferme le jeu, puis relance `series-x.cmd`.
2. Vérifie ces fichiers :
   - `bin\xinput1_4.dll` ;
   - `mods\ViceHook.dll` ;
   - `mods\ethan0l.asi` ;
   - `mods\éthan0l\settings.ini`.
3. Ouvre `mods\ViceHookLoader.log`. Le chargeur doit avoir chargé ViceHook.
4. Ouvre `mods\ViceHook.log`. La dernière ligne doit parler de `ethan0l.asi`.
5. Vérifie qu'un autre menu n'est pas installé. Un seul menu à la fois.
6. Si l'antivirus a supprimé `bin\xinput1_4.dll` ou `mods\ViceHook.dll`,
   autorise le dossier du jeu et réinstalle le menu.
7. Si F4 ne fait rien, change la touche dans `mods\éthan0l\settings.ini` :
   `menu_key=Home`, puis relance le jeu.
8. Après une mise à jour de LarpCity, remets `bin\xinput1_4.dll` : le fichier
   peut disparaître.
9. Langue ou thème qui ne s'applique pas, menu qui répond encore :
   `F4 > Settings > Reload Menu`. Menu bloqué, planté ou fermé : **Insert**
   (Reload Plugins), ou relance le jeu.

## 15. Désinstaller

1. Ferme le jeu.
2. Supprime `mods\ethan0l.asi` et `mods\éthan0l`.
3. Garde `mods\ViceHook.dll` et `bin\xinput1_4.dll` si un autre plugin les
   utilise. Sinon, retire-les aussi.

Ne supprime pas `data\`, `cache\` ni `bin\larp.exe`.

## 16. Configuration testée et limites

Configuration testée :

- Windows 11 Famille 64 bits, build 26300 ;
- AMD Ryzen 5 9600X, 32 Go de RAM ;
- AMD Radeon RX 7800 XT, pilote 32.0.32029.2010 ;
- LarpCity v1.3.1 — Windows AMD (FULL), commit `87f9017` ;
- lanceur `series-x.cmd`, profil Xbox Series X ;
- 1920 × 1080, 60 images/s.

Limites de la 0.14.0-alpha :

- alpha : certaines lignes sont EXP ou N/A ;
- pas encore testée en jeu : avions 020 / 015A / P-996 LAZER, atelier d'armes
  (`Customize Weapons`), bouton `Reload Menu`, logo et traductions ;
- mode histoire uniquement ;
- pas de saut de chapitre dans le menu ;
- portefeuille limité à 20 000 $ ;
- `series-s.cmd` et les cartes NVIDIA ne sont pas testés.

## 17. Sécurité

- Sauvegarde tes parties avant d'installer un mod.
- Ne joue pas en ligne avec le menu.
- Télécharge uniquement depuis la release du dépôt.
- Garde la licence MIT avec le menu.
