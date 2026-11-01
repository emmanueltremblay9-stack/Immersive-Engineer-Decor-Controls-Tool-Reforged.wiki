# Interfaces et validation

**État relu le 1 novembre 2026.** Une interface présente dans le code, une image de référence, une CI réussie et une validation en jeu sont quatre preuves différentes.

## Intégré à main

[MachineLayout au commit 64da328a](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/src/main/java/com/oblixorprime/engineersdecorreforged/utility/MachineLayout.java) décrit notamment :

- Small Block Breaker : canvas logique **209 × 235**, un slot de sortie et inventaire joueur ; texture `block_breaker_v081/background`.
- Labeled Crate : interface de stockage à **27 slots** à cette référence. La restauration 54 slots + cadre est distincte.
- Factory Hopper, Factory Placer, Factory Dropper, Small Lab Furnace, Small Electrical Furnace et Small Waste Incinerator : dispositions dédiées utilisant leurs textures nommées.

La [PR #134](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/pull/134) du Small Block Breaker est fusionnée dans `64da328a`. Cela ne clôt pas automatiquement les vérifications client ou l’acceptation visuelle : les suivis [#131](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/issues/131) et [#119](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/issues/119) restent ouverts à la date de lecture. Les descriptions initiales de ces issues sont historiques et ne remplacent pas le code intégré.

## Travail en brouillon, non publié

| Sujet | PR | Référence relue |
| --- | --- | --- |
| Small Mineral Smelter Hybrid : mécanique | [#132](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/pull/132) | `e8c2f575` |
| Small Mineral Smelter : GUI v0.5 | [#133](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/pull/133) | `fa134734` |
| Small Water Freezer : GUI | [#135](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/pull/135) | `c3d13224` |
| Fluid Barrel : GUI | [#136](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/pull/136) | `887806e7` |
| Labeled Storage Crate : restauration | [#137](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/pull/137) | `97cd0f84` |
| Small Fluid Funnel : GUI | [#138](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/pull/138) | `134be527` |

La [PR #139](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/pull/139), au commit `03af030c`, est un plan supplémentaire sans modification de fichier, à recadrer. Elle ne constitue pas une nouvelle implémentation candidate du Small Block Breaker.

Chaque PR GUI est examinée séparément, avec ses références et images, avant fusion. Le Smelter conserve également des paramètres de mécanique proposés et une décision d’extraction Obsidian à valider ; une CI verte ne les transforme pas en équilibrage approuvé.

## Lire les images et les validations

- **PNG source** : ressource graphique, pas une capture Minecraft.
- **Rendu Toolkit** : aperçu de l’image ou du layout. Une égalité pixel à pixel prouve seulement l’égalité des images comparées.
- **Capture en jeu** : rendu d’un client réel, à identifier avec version, JAR, langue, échelle GUI et mods visuels.
- **Tests automatiques** : vérifient les assertions exécutées ; ils ne remplacent pas l’acceptation visuelle du propriétaire.

Pour une revue GUI utile, vérifier les vrais slots, le shift-click, les infobulles, les textes longs, EN/FR, les échelles prises en charge et l’affichage des valeurs serveur. Tester les états sans énergie, sortie bloquée, redstone et rechargement quand ils concernent la machine. Ne pas dessiner de faux boutons interactifs ou de valeurs inventées.

Les références originales et leurs licences restent conservées. La restauration Labeled Crate cite [Engineer’s Decor 1.1.28, commit 837b8678](https://github.com/stfwi/engineers-decor/tree/837b8678f4fb5ebd818d14c5cbb476273be8405b), sous MIT.

