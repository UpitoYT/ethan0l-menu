# Journal des versions

## 0.14.0-alpha — 19 décembre 2026

Nouvelle base : **Kerosene 0.14.0-alpha** (licence MIT), renommée éthan0l.

- **Renommage complet** : tous les textes visibles du menu disent éthan0l (titres, descriptions, notifications, journal `[éthan0l]`). Les 9 fichiers de langue sont re-calés sur les nouveaux textes ; les 9 langues incluent le polonais.
- **Atelier d'armes** : `Weapons > Customize Weapons` (toutes les pièces et les finitions du jeu — or, argent… si le jeu les propose —, couleurs, camouflages, statistiques, configurations, variantes uniques), `Saved Weapons` (200) et `Loadouts` (200) — sans passer par Ammu-Nation.
- **Avions** :
  - les avions **020** et **015A** ne s'enfoncent plus dans le sol : limites de taille des modèles élargies (100 m × 100 m × 40 m), tous les avions et hélicoptères apparaissent 1,5 m plus haut, seuil de secours anti-enfoncement à 1,2 m sous le sol au lieu de 3 m **pour les avions et hélicoptères seulement** (les autres véhicules gardent 3 m) ;
  - le **P-996 LAZER** (avion de chasse) est ajouté dans `Spawner > Vehicle Spawner > Planes` en plus de `Emergency & Military`.
- **Bouton `Reload Menu`** dans `Settings`, juste sous `Language` : enregistre `settings.ini` immédiatement puis recharge le menu (langue, thème, à chaud). Même effet que `Insert` (Reload Plugins de ViceHook). C'est une ligne du menu : pour un menu planté ou fermé, `Insert` reste la touche de secours (ou lie la ligne `Reload Menu` à une touche via `Key Bindings`). Traduit dans les 9 langues ; les textes d'aide de `Language` renvoient vers ce bouton.
- **Logo éthan0l** violet et blanc : bannière du menu, thème bleu, icône du site, logo du dépôt GitHub.
- **ViceHook 0.20.0** et le chargeur `xinput1_4.dll` correspondants sont fournis dans le ZIP ; `sdl3\SDL3.dll` (manettes PlayStation / Switch) est joint en option.
- Thème **éthan0l Bleu Premium** (`themes\ethan0l_blue.ini`) mis à jour pour la 0.14.0, avec le nouveau logo.
- `update_check=0` par défaut et dans le `settings.ini` livré : les mises à jour automatiques restent coupées.
- À vérifier en jeu : avions 020 / 015A / LAZER, atelier d'armes, bouton `Reload Menu`, logo et traductions. Le binaire compile, les langues passent le validateur, mais la version n'a pas été lancée en jeu.

## 0.11.1-alpha — 13 décembre 2026

Première version publiée sous le nom **éthan0l**.

- Menu de base : version 0.11.1-alpha, licence MIT (voir `LICENSE` et `licenses/` du ZIP).
- Nom et interface : éthan0l. L'ancien nom ne s'affiche plus dans le menu.
- Langue de base : anglais (`en-US`). Français et sept autres langues inclus.
- Thème **éthan0l Bleu Premium** : fond bleu nuit, logo éthan0l, site et numéro de version masqués.
- Mises à jour automatiques désactivées (`update_check=0`).
- Correctif d'installation : le dossier de données est `mods\éthan0l` (avec l'accent). Sans l'accent, le menu ne trouve pas la bannière, la police `pricedown` ni les thèmes.
- Ajout de ce README : installation, configuration testée, lanceur, langue, argent et limites.
- Ajout de `TUTORIEL.md` : guide pas à pas, fonctionnement du chargeur et dépannage.
- Le saut de chapitre n'est pas une fonction du menu. Il se fait avec un éditeur de sauvegarde, hors de ce dépôt.
