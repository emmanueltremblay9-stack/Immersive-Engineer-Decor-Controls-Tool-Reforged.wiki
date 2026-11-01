# Versions et historique

## Trois états à distinguer

| Terme | Preuve attendue |
| --- | --- |
| Publié | Fichier public identifiable sur CurseForge, version et intégrité vérifiables. |
| Intégré | Commit fusionné dans main ; pas une preuve de publication. |
| Brouillon / proposé | Travail de PR ou spécification encore à revoir ; pas une fonctionnalité livrée. |

## Références actuelles au 1 novembre 2026

**Distribution publique observée :** [1.1.64-reconstructed, fichier CurseForge 9291194](https://www.curseforge.com/minecraft/mc-mods/immersive-engineers-decor-controls-tools-reforged/files/9291194), publiée le 22 octobre 2026. Sa fiche rattache le JAR au commit `98d15a3f89b4e4bf889ab2f77792ed7f31b2469f` et au SHA-256 :

`1de75eabdca230144d8683c7913c49c260c3b43b0c2c923bebfd00ff0a631c80`

**Développement :** main `64da328a0eb8d81cfd0d8023d7153b45868df1e3`, avec numéro `1.1.65-reconstructed`. Ce n’est pas le commit du fichier public 1.1.64. Les [métadonnées](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/gradle.properties) et le [dossier du candidat](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/docs/releases/1.1.65-reconstructed.md) doivent être lus ensemble.

Le dossier 1.1.65 contient aussi une qualification antérieure épinglée à `52639384`. Ses résultats et son hash ne qualifient pas automatiquement les commits ultérieurs de main. Le candidat intégré comporte davantage de changements que l’ancien incrément de version préparé autour du seul correctif Lithium.

## Repères historiques

Les dates de développement ci-dessous viennent du commit initial et du changelog ; elles ne prouvent pas, à elles seules, une publication sur CurseForge.

| Date consignée | Étape | Référence |
| --- | --- | --- |
| 16 juin 2026 (UTC) | Import initial des sources reconstruites | [Commit 58fb6e42](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/commit/58fb6e4270873b7268e74015dbdd1709a28c4e5d) |
| 17 juin 2026 | Reconstruction du projet Gradle, récupération des ressources et premières régressions machines/outils | 1.1-reconstructed |
| 18 juin 2026 | Migration vers le namespace IEDCTR, puis alias des anciens identifiants pour les sauvegardes | 1.1.13 et 1.1.14 |
| 9 juillet 2026 | Intégration JEI optionnelle, catalysts et informations d’objets/machines | 1.1.41 |
| 12 août 2026 | Corrections des collisions de l’Iron Hatch et de la Metal Sliding Door | 1.1.54 |
| 4 septembre 2026 | Placement des lumières, Steel Framed Window et icônes de panneaux | 1.1.55 |

[Source : changelog épinglé](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/CHANGELOG.md).

- La reconstruction est partie du JAR récupéré `engineers_decor_reforged-1.1.jar`, avec sources décompilées revues et ressources récupérées. L’identifiant exact de son ancienne distribution CurseForge n’est pas établi ; il n’est pas reconstitué par supposition.
- [1.1.56-reconstructed](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/releases/tag/v1.1.56-reconstructed), publiée sur GitHub le **3 octobre 2026**, constitue un repère historique de localisation, manuel et recettes. Sa présence dans GitHub Releases ne désigne pas le canal choisi pour les nouvelles publications.
- La distribution publique 1.1.64 et les évolutions suivantes sont suivies séparément. Pour les détails des réparations antérieures, consulter le [CHANGELOG](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/CHANGELOG.md).
- Le **1 novembre 2026**, la fusion [#134](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/pull/134) ajoute le correctif d’interface Small Block Breaker v0.8.1 à main. Les vérifications client et l’acceptation visuelle ne se déduisent pas de la fusion.

## Conditions d’une prochaine publication

Le canal prévu est **CurseForge**. Une publication corrective nécessite les correctifs terminés, une CI réussie sur le commit final exact, un JAR identifié par hash, les vérifications en jeu applicables, les notes finales et la vérification des droits. Les résultats de versions antérieures, un aperçu GUI ou des tests de publication simulés ne remplacent pas ces éléments.

La [procédure de publication](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/docs/CURSEFORGE_RELEASE.md) décrit les contrôles d’identité et le readback public. Aucune date de sortie n’est annoncée ici. Les travaux en cours sont récapitulés dans [[Interfaces-et-validation]].

