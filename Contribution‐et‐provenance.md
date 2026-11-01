# Contribution et provenance

## Identité du projet

IEDCTR est un projet non officiel de modernisation, reconstruction et fusion pour NeoForge 1.21.1. Il conserve ses origines et développe ses propres ajouts autour de l’univers industriel d’Immersive Engineering. Cette proximité artistique et mécanique ne constitue pas une affiliation officielle.

## Crédits

| Origine | Attribution conservée |
| --- | --- |
| Engineer’s Decor, Gauges and Switches / RsGauges, Engineer’s Tools | Stefan Wilhelm / wilechaote / Wile / stfwi |
| Lignée du port RsGauges 1.20.1 | Waffle / ialwaysaskedforthat |
| Ressources du port RsGauges 1.21.1 NeoForge | MCFabikDE / MCFabik |
| Modernisation et fusion IEDCTR | Emmanuel / OblixorPrime |
| Immersive Engineering, dépendance distincte | BluSunrize et contributeurs |

Les références complètes et notices font foi : [CREDITS.md](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/CREDITS.md), [NOTICE.md](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/NOTICE.md), [LICENSE](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/LICENSE).

Le dépôt est distribué sous **MIT**. Immersive Engineering conserve sa propre licence et ses propres conditions de distribution ; il n’est pas présenté comme une création d’IEDCTR. Toute contribution d’assets doit conserver sa provenance et ses droits, sans déduire une autorisation de redistribution d’une simple image trouvée en ligne.

## Proposer une correction

1. Ouvrez ou retrouvez une issue décrivant le comportement, la version et une reproduction minimale.
2. Limitez la PR à un changement explicite, avec tests de régression appropriés.
3. Distinguez restauration d’une référence originale et extension propre à IEDCTR.
4. Pour une GUI, joignez les références, leur provenance, les images de comparaison et les limites connues. Identifiez clairement les aperçus qui ne viennent pas du jeu.
5. Préservez registres, inventaires et sauvegardes ; documentez et testez toute migration.
6. Indiquez le commit testé et les commandes réellement exécutées. N’annoncez pas une vérification client si seuls des tests headless ont tourné.

Les commandes de base figurent dans le [README](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/README.md) :

```sh
./gradlew compileJava
./gradlew runGameTestServer
./gradlew clean build
```

Utilisez Java 21 et les instructions [AGENTS.md](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/AGENTS.md), notamment le wrapper prévu pour le cas Windows documenté. Une compilation réussie ne couvre pas à elle seule les interactions, le rendu ou les scénarios multijoueurs.

## Maintenir ce wiki

- Dater les états de release, main et PR.
- Épingler les explications techniques à un commit lorsque le comportement peut changer.
- Ne pas publier secrets, chemins personnels, conversations privées ou preuves brutes non nettoyées.
- Conserver les pages existantes et corriger les liens lorsque la navigation évolue.
- Ne pas transformer une proposition en promesse, ni une CI réussie en acceptation visuelle.

[Code et contributions](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged) · [Issues](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/issues) · [[Versions-et-historique]]

