<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo.png">
    <img src="logo-light.png" alt="éthan0l" width="460">
  </picture>
</p>

# éthan0l — menu de mods pour GTA VI (LarpCity)

Menu de mods pour le **mode histoire** de GTA VI, sur **LarpCity** (émulation Xbox Series).
Version **0.14.0-alpha** (base : Kerosene 0.14.0-alpha, renommé éthan0l). Langue de base : **anglais**.
Français et sept autres langues incluses (9 langues).

> Projet de fan, non officiel. Mode histoire uniquement, jamais en ligne.
> Sauvegarde tes parties avant d'installer un mod.
> Aucun fichier de GTA VI n'est inclus : il faut ta propre copie du jeu.
> GTA VI et GTA sont des marques de Take-Two Interactive. Ce projet n'est pas
> affilié à Rockstar Games, à Take-Two ni à LarpCity.

**Site : https://ethan0l-menu-gta-vi-1ar88t.freebuff.site**

**Guide pas à pas : [TUTORIEL.md](TUTORIEL.md)**

## Télécharger

Le paquet est dans la release **v0.14.0-alpha** :
`ethan0l-menu-v0.14.0-alpha.zip`.

Le dépôt contient la documentation, le logo et la licence MIT. Le ZIP contient
`bin`, `sdl3`, `mods`, les licences et les fichiers du menu.

## Nouveautés de 0.14.0-alpha

- **Nouvelle base** : Kerosene 0.14.0-alpha, renommé éthan0l dans tout le menu
  (titres, descriptions, notifications, journal), dans les 9 langues.
- **Atelier d'armes : `F4 > Weapons > Customize Weapons`**. Comme pour les
  véhicules, tu modifies l'arme tenue sans aller chez Ammu-Nation : toutes les
  pièces proposées par le jeu (canon, crosse, chargeur, lunette, silencieux…),
  les finitions du jeu (or, argent, noir… selon ce que le jeu propose), les
  couleurs et les camouflages, avec les
  statistiques, les configurations enregistrées et les variantes uniques du jeu.
  `Saved Weapons` garde jusqu'à 200 armes personnalisées, `Loadouts` 200
  équipements complets.
- **Avions** : les avions **020** et **015A** ne s'enfoncent plus dans le sol au
  spawn (leur grande taille dépassait les limites de calcul du jeu ; elles sont
  élargies, tous les avions et hélicoptères apparaissent 1,5 m plus haut et
  retombent sur leurs roues, et un véhicule encore trop bas est remonté plus tôt).
  Le **P-996 LAZER**, l'avion de chasse, est ajouté dans la catégorie **Planes**
  du Spawner véhicules (il était seulement dans `Emergency & Military`).
  À vérifier en jeu : ces corrections n'ont pas encore été testées manette en main.
- **Bouton `Reload Menu`** : `F4 > Settings > Reload Menu` (juste sous
  `Language`). Il enregistre `settings.ini` tout de suite, puis recharge
  éthan0l immédiatement : une nouvelle langue ou un nouveau thème s'applique
  sans quitter le jeu, et un menu bloqué repart. Même effet que **Insert**
  (Reload Plugins de ViceHook). Traduit dans les 9 langues.
- **Logo éthan0l** violet et blanc : bannière du menu, thème bleu, icône du
  site et du dépôt.
- **ViceHook 0.20.0** et le chargeur `xinput1_4.dll` fournis dans le ZIP.

Le reste de Kerosene 0.14.0-alpha est inclus : plus de pages et d'options
(armes, véhicules, sauvegardes, thèmes, addons, manette), 9 langues, et les
mises à jour automatiques restent coupées (`update_check=0`).

## Configuration testée

| Élément | Valeur |
| --- | --- |
| Jeu | GTA VI, mode histoire, build 1.0.2.1 |
| LarpCity | v1.3.1 — Windows AMD (FULL), commit `87f9017` |
| Lanceur du jeu | `series-x.cmd` (profil Xbox Series X) et `series-s.cmd` (profil Xbox Series S) |
| Chargeur du menu | ViceHook 0.20.0 : `bin\xinput1_4.dll` + `mods\ViceHook.dll` |
| Windows | Windows 11 Famille 64 bits, build 26300 |
| Processeur | AMD Ryzen 5 9600X (6 cœurs, 12 threads) |
| Carte graphique | AMD Radeon RX 7800 XT, 16 Go, pilote 32.0.32029.2010 |
| Mémoire | 32 Go |
| Affichage | 1920 × 1080, 60 images/s |
| Menu | éthan0l 0.14.0-alpha |

Les cartes NVIDIA n'ont pas été testées.

### Ce qui a été vérifié

Le 13 décembre 2026, avec la version 0.11.1-alpha : le jeu démarre avec LarpCity,
ViceHook charge `mods\ethan0l.asi`, le menu s'ouvre en jeu et lit/écrit
`mods\éthan0l\settings.ini`.

Pour **0.14.0-alpha** (19 décembre 2026) : le binaire compile sans erreur, les
9 fichiers de langue passent le validateur du projet, et le paquet a été
assemblé. **Rien n'a encore été testé en jeu** : les avions 020 / 015A et le
P-996 LAZER dans Planes, `Customize Weapons` (pièces et finitions, dont un
silencieux en or), le
bouton `Reload Menu`, le nouveau logo dans la bannière et les traductions.
Sauvegarde ta partie et vérifie ces points en premier.

## Lanceur

Le jeu se lance avec **`series-x.cmd`**. Ce fichier appelle `bin\launch.ps1`, qui
démarre `bin\larp.exe` avec le profil **Xbox Series X**. Pour une carte avec
6 à 12 Go de VRAM, `series-s.cmd` utilise le profil Series S.

Le menu n'a pas de lanceur séparé :

1. `bin\xinput1_4.dll` charge ViceHook au démarrage du jeu ;
2. ViceHook charge `mods\ViceHook.dll` ;
3. ViceHook charge `mods\ethan0l.asi`, le menu.

## Installation

### Avant de commencer

- LarpCity v1.3.1 AMD est installé et a déjà été lancé une fois
  (`configure.cmd` a trouvé le dossier du jeu).
- Le jeu est fermé.
- Une copie de `Larp\data\7952987A\saves` est faite quelque part.
- Un seul menu est installé. Retire les autres menus avant de copier.

### Copier les fichiers

Le ZIP de release contient un dossier `ethan0l-menu-v0.14.0-alpha`. Ouvre-le
d'abord.

1. Ouvre le dossier `Larp` (celui qui contient `series-x.cmd`).
2. Copie le dossier `bin` du paquet dans `Larp\bin`, en fusionnant.
   Si `bin\xinput1_4.dll` existe déjà, garde une copie de l'ancien fichier.
3. Copie le dossier `mods` du paquet dans `Larp\mods`, en fusionnant.
   Le dossier `mods\ViceHook.dll` est remplacé par la version 0.20.0.
4. Le dossier `sdl3\SDL3.dll` du ZIP est facultatif : il ne sert qu'aux manettes
   PlayStation et Switch. Pour l'utiliser, copie `SDL3.dll` dans `Larp\bin`.
5. Vérifie que le dossier de données s'appelle bien **`mods\éthan0l`**,
   avec l'accent sur le **é**. Le menu lit ce nom exact. Sans l'accent, il ne
   trouve ni les langues, ni la bannière, ni la police `pricedown`, ni les
   thèmes, ni les listes de véhicules, de piétons, de lieux et de scénarios.
6. Ne copie pas `README.md`, `TUTORIEL.md`, `CHANGELOG.md`, `LICENSE`, `NOTICE`,
   `SHA256SUMS.txt`, `licenses` ni le ZIP dans le dossier du jeu.
   `LICENSE`, `NOTICE` et `licenses` restent avec le paquet.

### Lancer

1. Double-clique `series-x.cmd`.
2. Attends le chargement de la partie.
3. Appuie sur **F4** (manette : **RB + gauche**).

Le menu démarre en **anglais**.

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
| **Insert** | Recharger les plugins (ViceHook), ou `Settings > Reload Menu` dans le menu |

**F2** et **F5 à F10** sont réservés par LarpCity ou par le menu.

## Atelier d'armes (sans Ammu-Nation)

1. Prends une arme en main (ou donne-la avec `Weapons > Give Weapons`).
2. `F4 > Weapons > Customize Weapons`.
3. Choisis une pièce proposée par le jeu : canon, crosse, chargeur, lunette,
   **silencieux**, etc.
4. Choisis la **finition** parmi celles du jeu (or, argent, noir, camouflage…),
   la couleur, le camouflage, la variante unique.
5. Les statistiques se mettent à jour à l'écran. `Saved Weapons` garde l'arme
   personnalisée (200 emplacements), `Loadouts` garde l'équipement complet.

Tout se fait depuis le menu, sans PNJ ni magasin.

## Avions

`F4 > Spawner > Vehicle Spawner > Planes` :

- **020** et **015A** : ils apparaissent maintenant au-dessus du sol et se
  posent sur leurs roues (à vérifier en jeu).
- **P-996 LAZER** : l'avion de chasse est dans `Planes` (en plus de
  `Emergency & Military`).

Les hélicoptères et avions sont posés 1,5 m plus haut et retombent doucement.

## Langue et Reload Menu

- Langue de base : **anglais** (`language=en-US`).
- Pour changer : `F4 > Settings > Language`, puis choisis une langue.
- Appuie ensuite sur **`Settings > Reload Menu`** (juste sous Language) ou sur
  **Insert**. Le menu enregistre `settings.ini` et se recharge tout de suite :
  la nouvelle langue ou le nouveau thème s'applique sans relancer le jeu.
- Si le menu répond encore mais n'applique pas la nouvelle langue ou le thème,
  fais `Settings > Reload Menu`. S'il est bloqué, planté ou ne s'ouvre plus,
  `Reload Menu` n'est pas accessible : appuie sur **Insert** (Reload Plugins de
  ViceHook, il marche menu fermé) ou relance le jeu. Tu peux aussi lier la ligne
  `Reload Menu` à une touche avec `Settings > Key Bindings` pour l'utiliser
  menu fermé (à vérifier en jeu).
- Si tu as changé la touche de rechargement dans la configuration de ViceHook,
  utilise cette touche-là.

Langues incluses : anglais, français, allemand, espagnol (Mexique), portugais
(Brésil), russe, turc, chinois et polonais.

## Argent

Dans le menu :

`F4 > Player > Cash & Bank`

- `Cash Amount` : montant entre **1 000 $** et **20 000 $**.
- `Set Cash` : met le portefeuille à ce montant.
- `Add Cash` : ajoute ce montant.
- `Add Cash from $0` : fonctionne même avec un portefeuille vide.
- `BuckMe Amount`, puis `Add BuckMe` : argent de banque (marqué EXP).

Le portefeuille est limité à **20 000 $**. La ligne `Cash` change tout de
suite ; le HUD du jeu se met à jour après un achat ou en ouvrant un magasin.

Cette route n'a pas encore été vérifiée en jeu. Sauvegarde ta partie avant.

## Chapitres

Le menu **ne saute pas les chapitres**. Cette version n'a pas de fonction pour
cela, et aucun réglage du menu ne modifie l'histoire.

Le saut de chapitre se fait avec un éditeur de sauvegarde, sur une **copie** de
la sauvegarde :

1. Fais une sauvegarde manuelle dans le jeu, puis ferme le jeu.
2. Copie le dossier `Larp\data\7952987A\saves` ailleurs.
3. Ouvre la copie dans un éditeur de sauvegarde pour GTA VI / LarpCity.
4. Choisis le début du chapitre voulu, applique, puis télécharge la sauvegarde.
5. Remplace `saves` par la version modifiée.
6. Relance le jeu et charge la partie.

Un éditeur de sauvegarde n'est **pas** inclus dans ce dépôt.

## Contenu du paquet

Le ZIP de release contient :

| Chemin | Rôle |
| --- | --- |
| `bin\xinput1_4.dll` | Chargeur ViceHook 0.20.0 |
| `sdl3\SDL3.dll` | Manettes PlayStation / Switch (facultatif) |
| `mods\ViceHook.dll` | Hôte de plugins ViceHook 0.20.0 |
| `mods\ethan0l.asi` | Le menu |
| `mods\éthan0l\` | Réglages, 9 langues, thèmes, logo, bannière, listes |
| `TUTORIEL.md` | Guide pas à pas d'installation et d'utilisation |
| `LICENSE` | Licence MIT du menu d'origine |
| `NOTICE` | Modifications et attributions |
| `licenses\` | Licences et attributions des composants |
| `CHANGELOG.md` | Journal des versions |
| `SHA256SUMS.txt` | Empreintes SHA-256 des fichiers |

Le dépôt GitHub contient le README, le tutoriel, le journal, la licence MIT, le
`NOTICE` et le logo (`logo.png`, `logo-light.png`). Les empreintes sont dans le
ZIP et dans le fichier `.sha256` de la release. Le binaire et les données sont
dans le ZIP, pas dans l'arborescence du dépôt.

## Vérifier les fichiers

Dans le dossier du paquet, compare l'empreinte du menu avec `SHA256SUMS.txt` :

```powershell
Get-FileHash .\mods\ethan0l.asi -Algorithm SHA256
```

Sous Linux ou macOS :

```bash
sha256sum -c SHA256SUMS.txt
```

Le ZIP a aussi son empreinte dans `ethan0l-menu-v0.14.0-alpha.zip.sha256`.

## Mise à jour

1. Ferme le jeu.
2. Garde une copie de `mods\éthan0l\settings.ini`.
3. Remplace `mods\ethan0l.asi`, `mods\ViceHook.dll`, `bin\xinput1_4.dll` et
   `mods\éthan0l` (en gardant tes thèmes personnels).
4. Remets ton `settings.ini` si tu veux garder ta langue, ton thème et tes touches.
5. Relance le jeu.

Les mises à jour automatiques sont désactivées (`update_check=0`). Ne lance pas
une mise à jour du menu : elle peut remplacer le thème et les textes éthan0l.

## Désinstallation

1. Ferme le jeu.
2. Supprime `mods\ethan0l.asi` et `mods\éthan0l`.
3. Garde `mods\ViceHook.dll` et `bin\xinput1_4.dll` si un autre plugin les
   utilise. Sinon, tu peux aussi les retirer.

## Licence et crédits

Le menu est une version modifiée d'un menu open source publié sous **licence
MIT**. Le texte complet est à la racine (`LICENSE`). Les attributions des
composants sont dans le dossier `licenses\` du ZIP de release. Ces fichiers
doivent rester avec le binaire et dans chaque release.

ViceHook, SDL3 et les autres composants ont leurs propres licences dans
`licenses\`.

## Limites connues

- Version **alpha** : certaines lignes sont marquées EXP ou N/A.
- Les corrections d'avions (020, 015A, LAZER), l'atelier d'armes et
  `Reload Menu` ne sont pas encore vérifiés en jeu.
- Mode histoire uniquement. Ne l'utilise pas en ligne.
- Le menu ne saute pas les chapitres.
- Le portefeuille est plafonné à 20 000 $.
- Un seul menu à la fois.
- Les cartes NVIDIA ne sont pas testées. Le lanceur `series-s.cmd` (Series S)
  fonctionne avec le menu de mods.
- L'ancien nom reste dans les fichiers de licence (attribution obligatoire) et
  dans quelques chaînes internes du binaire : le mutex local, les noms de
  hooks, la version et les adresses de mise à jour. Ces chaînes ne s'affichent
  pas dans le menu. `update_check=0` désactive l'appel de mise à jour.
