# Compatibilité et dépannage

## Avant de chercher un correctif

Relevez la version exacte du JAR IEDCTR, de Minecraft, NeoForge, Java et Immersive Engineering. Ajoutez les mods optionnels concernés, les datapacks et le moteur de rendu. **Un numéro de version identique ne suffit pas à identifier deux JAR de développement : utilisez aussi leur SHA-256.**

Reproduisez le problème dans une copie de l’instance ou du monde. Ne supprimez pas les données de votre monde principal pour tester une hypothèse.

## Cas connus

### Démarrage avec Lithium 0.15.4

Le conflit entre IEDCTR 1.1.64 et `mc1.21.1-0.15.4-neoforge` est documenté : deux mixins entrent en conflit dans `FlowingFluid.isWaterHole`, avec une `InvalidInjectionException`. Le correctif est intégré au développement via [PR #96](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/pull/96), mais il ne modifie pas rétroactivement le fichier public 1.1.64.

Pour diagnostiquer ce cas, comparez le message d’erreur et essayez une copie de l’instance sans Lithium, qui est optionnel. Ne considérez pas une autre version de Lithium ou une pile de moteurs de rendu comme automatiquement qualifiée. Le [rapport ciblé](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/docs/testing/lithium-compatibility.md) précise les identités et limites des tests ; le candidat 1.1.65 doit être distingué de la distribution publique.

### Un bloc manque dans l’onglet Creative

Les options COMMON peuvent masquer des groupes dans l’onglet. Elles ne retirent pas les registres ni le contenu sauvegardé. Vérifiez la configuration avant de conclure à une suppression. [Référence](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/README.md).

### Une recette diffère de ce wiki

Vérifiez d’abord l’état indiqué : release installée, main ou PR en brouillon. Puis les datapacks et tags chargés. JEI est optionnel ; son intégration fournit notamment des catalysts crafting/smelting et des pages d’information. La présence d’une recette dans une branche ne garantit pas sa présence dans votre JAR.

### Fluides et rendu

Distinguez fluides du monde, fluidlogging des blocs décoratifs et réservoirs de machines. Le support de l’un ne prouve pas celui des autres. Pour signaler un défaut, indiquez le bloc, le fluide, sa source ou son courant, les voisins, l’orientation, les étapes de retrait de source et le moteur de rendu. [Périmètre des cellules fluides](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/docs/testing/generic-fluid-cells.md).

## Signaler un problème

Utilisez les [formulaires GitHub Issues de ce projet](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/issues/new/choose), avec :

1. Versions exactes, liste complète des mods et datapacks.
2. Étapes minimales, résultat attendu et résultat obtenu.
3. `latest.log`, `debug.log` ou crash report pertinent.
4. Captures avant/après pour un défaut visuel ; langue et échelle GUI.
5. Pour une perte d’objets ou de fluide : quantité initiale, actions, quantité finale et persistance après rechargement.

**Avant publication des pièces jointes, retirez les informations privées** : jetons, adresses de serveur privées, informations de compte et chemins personnels inutiles. Ne transmettez pas les défauts propres à ce fork aux auteurs upstream.

## Pour les développeurs Windows

Si Gradle échoue avec `Unable to establish loopback connection` depuis `PipeImpl` ou `UnixDomainSockets`, ne relancez pas la même commande inchangée. Utilisez le wrapper `scripts/invoke-gradle.ps1` prévu par [AGENTS.md](https://github.com/emmanueltremblay9-stack/Immersive-Engineer-Decor-Controls-Tool-Reforged/blob/64da328a0eb8d81cfd0d8023d7153b45868df1e3/AGENTS.md). Ne commitez pas de chemins personnels TEMP, Java ou caches.

