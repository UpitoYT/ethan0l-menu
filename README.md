# éthan0l — menu de mods pour GTA VI (LarpCity)

Menu de mods pour le **mode histoire** de GTA VI, sur **LarpCity** (émulation Xbox Series).
Version **0.11.1-alpha**. Langue de base : **anglais**. Le français est inclus.

> Projet de fan, non officiel. Mode histoire uniquement, jamais en ligne.
> Sauvegarde tes parties avant d'installer un mod.
> Aucun fichier de GTA VI n'est inclus : il faut ta propre copie du jeu.
> GTA VI et GTA sont des marques de Take-Two Interactive. Ce projet n'est pas
> affilié à Rockstar Games, à Take-Two ni à LarpCity.

**Site : https://ethan0l-menu-gta-vi-1ar88t.freebuff.site**

**Guide pas à pas : [TUTORIEL.md](TUTORIEL.md)**

## Télécharger

Le paquet est dans la release **v0.11.1-alpha** :
`ethan0l-menu-v0.11.1-alpha.zip`.

Le dépôt contient la documentation et la licence MIT. Le ZIP contient `bin`,
`mods`, les licences et les fichiers du menu.

## Configuration testée

| Élément | Valeur |
| --- | --- |
| Jeu | GTA VI, mode histoire, build 1.0.2.1 |
| LarpCity | v1.3.1 — Windows AMD (FULL), commit `87f9017` |
| Lanceur du jeu | `series-x.cmd` (profil Xbox Series X) et `series-s.cmd` (profil Xbox Series S) |
| Chargeur du menu | ViceHook : `bin\xinput1_4.dll` + `mods\ViceHook.dll` |
| Windows | Windows 11 Famille 64 bits, build 26300 |
| Processeur | AMD Ryzen 5 9600X (6 cœurs, 12 threads) |
| Carte graphique | AMD Radeon RX 7800 XT, 16 Go, pilote 32.0.32029.2010 |
| Mémoire | 32 Go |
| Affichage | 1920 × 1080, 60 images/s |
| Menu | éthan0l 0.11.1-alpha |

Le lanceur `series-s.cmd` (profil Xbox Series S) fonctionne avec le menu de mods.
Les cartes NVIDIA n'ont pas été testées.

### Ce qui a été vérifié

Le 13 décembre 2026, avec la configuration ci-dessus :

- le jeu démarre avec LarpCity ;
- ViceHook charge `mods\ethan0l.asi` ;
- le menu s'ouvre en jeu et affiche l'interface anglaise (vidéo du 13/12/2026) ;
- le menu lit et écrit ses réglages dans `mods\éthan0l\settings.ini` ;
- le guetteur de langue a envoyé **Insert** quand `language=` a changé.

La vidéo montre le menu avant le correctif de dossier : thème par défaut,
logo dessiné, site et version visibles. Le journal indiquait
`i18n: fr-FR loaded, 0 entries` ; `banner.png`, `vehicles.txt` et `peds.txt`
étaient introuvables. Les fichiers sont maintenant dans `mods\éthan0l`.

Après le correctif, il reste à vérifier en jeu : le thème bleu, le logo, la
bannière, la police `pricedown`, les listes de véhicules et de piétons, la
langue à l'écran et `Set Cash` / `Add Cash`. Cette version est une alpha.

## Lanceur

Le jeu se lance avec **`series-x.cmd`**. Ce fichier appelle `bin\launch.ps1`, qui
démarre `bin\larp.exe` avec le profil **Xbox Series X**. Pour une carte avec
6 à 12 Go de VRAM, `series-s.cmd` utilise le profil Series S. Le lanceur
Series S fonctionne avec le menu de mods.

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

Le ZIP de release contient un dossier `ethan0l-menu-v0.11.1-alpha`. Ouvre-le
d'abord.

1. Ouvre le dossier `Larp` (celui qui contient `series-x.cmd`).
2. Copie le dossier `bin` du paquet dans `Larp\bin`, en fusionnant.
   Si `bin\xinput1_4.dll` existe déjà, garde une copie de l'ancien fichier.
3. Copie le dossier `mods` du paquet dans `Larp\mods`, en fusionnant.
4. Vérifie que le dossier de données s'appelle bien **`mods\éthan0l`**,
   avec l'accent sur le **é**. Le menu lit ce nom exact. Sans l'accent, il ne
   trouve ni les langues, ni la bannière, ni la police `pricedown`, ni les
   thèmes, ni les listes de véhicules, de piétons, de lieux et de scénarios.
5. Ne copie pas `README.md`, `CHANGELOG.md`, `LICENSE`, `NOTICE`,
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

**F2** et **F5 à F10** sont réservés par LarpCity ou par le menu.

## Langue

- Langue de base : **anglais** (`language=en-US`).
- Pour changer : `F4 > Settings > Language`, puis choisis une langue.
- Après le changement, appuie sur **Insert**. Insert est la touche
  **Reload Plugins** de ViceHook : ViceHook recharge le menu, qui relit
  `settings.ini` et les fichiers de langue.
- Si Insert ne fait rien, relance le jeu. La langue est déjà enregistrée.
- Si tu as changé la touche de rechargement dans la configuration de
  ViceHook, utilise cette touche-là.

Langues incluses : anglais, français, allemand, espagnol (Mexique), portugais
(Brésil), russe, turc et chinois.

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
| `bin\xinput1_4.dll` | Chargeur ViceHook |
| `mods\ViceHook.dll` | Hôte de plugins |
| `mods\ethan0l.asi` | Le menu |
| `mods\éthan0l\` | Réglages, langues, thèmes, logo, listes |
| `TUTORIEL.md` | Guide pas à pas d'installation et d'utilisation |
| `LICENSE` | Licence MIT du menu d'origine |
| `NOTICE` | Modifications et attributions |
| `licenses\` | Licences et attributions des composants |
| `CHANGELOG.md` | Journal des versions |
| `SHA256SUMS.txt` | Empreintes SHA-256 des fichiers |

Le dépôt GitHub contient le README, le journal et la licence MIT. Les empreintes
sont dans le ZIP et dans le fichier `.sha256` de la release. Le binaire et les
données sont dans le ZIP, pas dans l'arborescence du dépôt.

## Vérifier les fichiers

Dans le dossier du paquet, compare l'empreinte du menu avec `SHA256SUMS.txt` :

```powershell
Get-FileHash .\mods\ethan0l.asi -Algorithm SHA256
```

Sous Linux ou macOS :

```bash
sha256sum -c SHA256SUMS.txt
```

Le ZIP a aussi son empreinte dans `ethan0l-menu-v0.11.1-alpha.zip.sha256`.

## Mise à jour

1. Ferme le jeu.
2. Garde une copie de `mods\éthan0l\settings.ini`.
3. Remplace `mods\ethan0l.asi`, `mods\éthan0l` et `mods\ViceHook.dll`.
4. Remets ton `settings.ini` si tu veux garder ta langue et tes touches.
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
- Mode histoire uniquement. Ne l'utilise pas en ligne.
- Le menu ne saute pas les chapitres.
- Le portefeuille est plafonné à 20 000 $.
- Un seul menu à la fois.
- Les cartes NVIDIA ne sont pas testées. Le lanceur `series-s.cmd` (Series S)
  fonctionne avec le menu de mods.
- L'ancien nom reste dans les fichiers de licence (attribution obligatoire)
  et dans neuf chaînes internes du binaire : le mutex local, les noms de
  hooks, la version et les adresses de mise à jour. Ces chaînes ne s'affichent
  pas dans le menu. `update_check=0` désactive l'appel de mise à jour.
