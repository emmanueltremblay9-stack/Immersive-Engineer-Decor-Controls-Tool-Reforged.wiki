# Machines et recettes

**Référence : main au commit `64da328a`, vérifié le 1 novembre 2026.** Cette page décrit les éléments présents dans les sources, pas une garantie que toutes les évolutions sont incluses dans la release CurseForge 1.1.64.

## Catalogue des machines

Les identifiants ci-dessous appartiennent au namespace `immersive_engineer_decor_controls_tool_reforged`. Ils sont vérifiés dans [MachineKind](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/src/main/java/com/oblixorprime/engineersdecorreforged/utility/MachineKind.java) et [ModBlocks](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/src/main/java/com/oblixorprime/engineersdecorreforged/ModBlocks.java).

| Ensemble | Noms / identifiants |
| --- | --- |
| Atelier et stockage | Metal Crafting Table (`metal_crafting_table`), Labeled Crate (`labeled_crate`) |
| Acheminement d’objets | Factory Hopper (`factory_hopper`), Factory Dropper (`factory_dropper`), Factory Placer (`factory_placer`) |
| Travail des blocs | Small Block Breaker (`small_block_breaker`), Small Tree Cutter (`small_tree_cutter`) |
| Traitement | Small Waste Incinerator (`small_waste_incinerator`), Small Lab Furnace (`small_lab_furnace`), Small Electrical Furnace (`small_electrical_furnace`), Small Mineral Smelter (`small_mineral_smelter`), Small Water Freezer (`small_freezer`) |
| Fluides | Fluid Barrel (`fluid_barrel`), Small Fluid Funnel (`small_fluid_funnel`), Passive Fluid Accumulator (`passive_fluid_accumulator`), Small Milking Machine (`small_milking_machine`) |
| Énergie | Small Solar Panel (`small_solar_panel`) |

Les intitulés de famille servent à naviguer. Pour les règles précises de ports, de redstone ou de consommation, utilisez le manuel de la version installée. Les extensions Hybrid du Smelter restent séparées dans une PR en brouillon ; la présence du bloc ne signifie pas que ces modes sont intégrés.

## Recettes de fabrication vérifiées sur main

Chaque motif se lit de gauche à droite, ligne par ligne, dans une grille 3 × 3. Les tags acceptent les objets que la version et les datapacks y enregistrent.

| Résultat (quantité 1) | Motif | Légende | Source |
| --- | --- | --- | --- |
| Metal Crafting Table | `IBI / TCT / IHI` | I : bloc de fer ; B : lingot de fer ; T : tag IE treated wood ; C : crafting table ; H : chest | [JSON](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/src/main/resources/data/immersive_engineer_decor_controls_tool_reforged/recipe/metal_crafting_table.json) |
| Small Block Breaker | `PPP / PAO / PRP` | P : tag `c:plates/steel` ; A : iron pickaxe ; O : observer ; R : redstone block | [JSON](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/src/main/resources/data/immersive_engineer_decor_controls_tool_reforged/recipe/small_block_breaker.json) |
| Small Water Freezer | `SSS / GFS / SBS` | S : tag `c:plates/steel` ; G : Panzerglass Block IEDCTR ; F : water bucket ; B : Fluid Barrel IEDCTR | [JSON](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/src/main/resources/data/immersive_engineer_decor_controls_tool_reforged/recipe/small_freezer.json) |
| Small Fluid Funnel | `HHH / PBP / PPP` | H : hopper ; P : tag `c:plates/steel` ; B : Fluid Barrel IEDCTR | [JSON](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/src/main/resources/data/immersive_engineer_decor_controls_tool_reforged/recipe/small_fluid_funnel.json) |
| Labeled Crate | `PPP / PCP / PRP` | P : tag `immersiveengineering:treated_wood` ; C : chest ; R : paper | [JSON](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/src/main/resources/data/immersive_engineer_decor_controls_tool_reforged/recipe/labeled_crate.json) |

[Consulter l’ensemble des recettes à ce commit](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/tree/64da328a0eb8d81cfd0d8023d7153b45868df1e3/src/main/resources/data/immersive_engineer_decor_controls_tool_reforged/recipe).

## Labeled Crate : ne pas mélanger les états

- **main ci-dessus :** recette bois traité/chest/paper et interface à 27 slots de stockage.
- **[PR #137](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/pull/137), brouillon observé le 1 novembre 2026 :** restauration de l’original avec 54 slots de stockage et un slot de cadre. Son état relu au commit `97cd0f84` utilise encore `RCR / C C / RCR`, avec steel fences IE et old industrial wood planks.
- **Évolution de recette prévue :** `RPR / PCP / RPR`, quatre steel rods aux coins, quatre steel plates en croix et une crate standard en bois traité d’IE au centre. Ce changement est en développement, pas la recette disponible décrite plus haut. Le transfert du contenu et du nom doit être vérifié.

La restauration n’est pas présentée comme fusionnée, installée ou publiée. Voir [[Interfaces-et-validation]] pour les conditions de revue.

