# Installation et dépendances

## Choisir le bon fichier

Téléchargez IEDCTR depuis les [fichiers du projet CurseForge](https://www.curseforge.com/minecraft/mc-mods/immersive-engineers-decor-controls-tools-reforged/files). Le 1 novembre 2026, la page consultée présente **1.1.64-reconstructed** comme dernière release, [fichier 9291194](https://www.curseforge.com/minecraft/mc-mods/immersive-engineers-decor-controls-tools-reforged/files/9291194). Ne remplacez pas ce fichier par un JAR de développement simplement parce que son numéro est plus élevé.

La fiche de cette release indique Minecraft **1.21.1**, **Java 21**, **NeoForge 21.1.230 ou ultérieur** et **Immersive Engineering 12.4.2-194 ou ultérieur**. Ces plages déclarées ne constituent pas une qualification de toutes les combinaisons futures.

## Installation

1. Sauvegardez vos mondes et votre instance avant toute mise à jour.
2. Préparez une instance Minecraft 1.21.1 avec NeoForge et Java 21.
3. Installez la version compatible d’Immersive Engineering, puis le JAR IEDCTR choisi.
4. Évitez les doublons de JAR IEDCTR dans le dossier `mods`.
5. Pour une partie multijoueur, alignez les versions du mod et de ses dépendances entre client et serveur.
6. Démarrez d’abord une copie de test. Vérifiez les inventaires et machines existants avant de reprendre le monde principal.

## Dépendances et intégrations

| Élément | Statut |
| --- | --- |
| Immersive Engineering | Dépendance runtime requise. |
| JEI | Intégration optionnelle ; la base déclarée est 19.32.0.359. |
| Lithium | Optionnel ; attention au conflit connu avec la release 1.1.64 et Lithium 0.15.4, détaillé dans [[Compatibilite-et-depannage]]. |
| Engineer’s Decor, RsGauges et Engineer’s Tools historiques | Sources de provenance incorporées au projet, pas trois mods supplémentaires à installer pour obtenir IEDCTR. |

**Métadonnées CurseForge historiques :** les relations de la distribution 1.1.64 et les exigences runtime du code ne sont pas entièrement alignées. Le dossier de publication relève notamment une relation Curios requise et des relations historiques vers les projets sources. Ne confondez pas cette liste de plateforme avec le contrat du prochain candidat, qui prévoit Immersive Engineering comme seule dépendance CurseForge requise. Conservez une installation fonctionnelle et signalez toute dépendance contradictoire plutôt que de supprimer des mods au hasard. [État documenté et contrat de publication](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/docs/CURSEFORGE_RELEASE.md).

## Référence de développement

Au commit `64da328a`, le projet compile contre Minecraft 1.21.1, NeoForge 21.1.230 et Immersive Engineering `1.21.1-12.4.2-194`. Le mod porte le numéro `1.1.65-reconstructed`, mais ce numéro seul ne prouve ni publication ni qualification du JAR. [gradle.properties](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/gradle.properties) · [métadonnées runtime](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/src/main/resources/META-INF/neoforge.mods.toml).

Les options COMMON modifient la visibilité de groupes dans l’onglet Creative ; elles ne suppriment pas les blocs ou objets enregistrés dans les mondes. [README](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/README.md).

