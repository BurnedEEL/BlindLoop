[English](../../README.md) | [日本語](../ja/README.md) | [한국어](../ko/README.md) | [简体中文](../zh-CN/README.md) | [繁體中文](../zh-TW/README.md) | **Français** | [Deutsch](../de/README.md) | [Русский](../ru/README.md)

# BlindLoop

**Confiez le travail à l’IA, vérifiez que le résultat correspond à votre demande et arrêtez-vous dès que l’objectif est atteint.**

Avez-vous déjà rencontré ces problèmes en confiant une tâche importante à l’IA ?

- Le travail s’éloigne peu à peu de l’objectif initial.
- L’IA peaufine des détails alors que la fonction principale reste inachevée.
- Elle annonce avoir terminé sans avoir exécuté le programme.
- Une deuxième IA se contente de reprendre les explications de la première.
- Chaque vérification suscite de nouvelles idées et le travail ne finit jamais.

BlindLoop est un guide léger en Markdown conçu pour réduire ces problèmes avec des outils comme Codex et Claude Code.

## Points forts

- **Deux fichiers pour commencer** — Aucun logiciel dédié à installer ni tableau de tâches supplémentaire à tenir.
- **Votre IA habituelle** — Elle planifie et répartit le travail. Avant d’ajouter une tâche, elle vérifie si votre demande l’exige.
- **Vérification indépendante avec Blind Review** — Le **Checker** compare le livrable réel à votre demande avant de lire les explications du **Maker**, qui a réalisé le travail.
- **Une fin clairement définie** — Seuls les écarts aux conditions convenues nécessitent une correction. Les améliorations facultatives attendent votre décision.

## Prise en main

1. Placez [BLINDLOOP.md](BLINDLOOP.md) et [CHECKER.md](CHECKER.md) dans un même dossier accessible à votre IA.
2. Ajoutez cette phrase à votre demande habituelle.

   > Suivez BLINDLOOP.md pour mener cette tâche à bien.

Si un document ou un ticket décrit déjà les exigences ou critères de fin, indiquez son emplacement. Conservez vos spécifications et outils de suivi habituels.

### Que pouvez-vous déléguer ?

Si votre IA peut déléguer la vérification avec un historique distinct, recevoir le verdict et reprendre le travail, elle peut effectuer les corrections et contrôles nécessaires sans nouvelle consigne à chaque tour.

Si la délégation est impossible, sollicitez le Checker dans une nouvelle session et transmettez le verdict à la session initiale. Le lancement et l’automatisation des agents dépendent de votre environnement.

### Exemple de demande

> Suivez BLINDLOOP.md pour corriger l’export CSV de la liste des produits.
> Quand j’exporte une liste filtrée, le CSV contient aussi des produits absents de l’écran.
> Faites correspondre les produits et leur ordre à la liste affichée. Conservez les noms des colonnes et le nom du fichier.

Le Checker applique un filtre, exporte le CSV et le compare à la liste affichée.

| Observation | Verdict |
|---|---|
| Les produits correspondent, mais leur ordre diffère. | **Return** (retour). La demande précise aussi l’ordre. |
| Aucune donnée de test ne permet de vérifier le filtre. | **Hold** (en attente). Identifier les données nécessaires. |
| Produits, ordre, noms des colonnes et du fichier sont conformes. | **Pass** (validé). On s’arrête là, même si un sélecteur de colonnes serait pratique. |

## Organiser une vérification indépendante

Maker et Checker sont des rôles. Vous choisissez le nombre d’agents et leur mode de lancement. Ce qui compte est **ce que le Checker sait au départ**.

1. Le Checker déduit le résultat attendu de la demande, des spécifications et des sources primaires, puis examine le livrable réel.
2. Après un verdict provisoire, il compare les explications et résultats des tests du Maker à ses observations.
3. Après un retour, le Maker et le Checker peuvent discuter de ce qui empêche d’atteindre l’objectif. Le Maker en tient compte dans ses corrections. Un nouveau Checker vérifie la version corrigée sans hériter de l’historique des échanges.

Même un agent distinct peut connaître les conclusions du Maker s’il hérite de l’historique. Si vous ne pouvez pas isoler celui-ci, lancez une nouvelle session avec [CHECKER.md](CHECKER.md). Veillez à donner accès à la même version du livrable.

Si une vérification indépendante est impossible, l’IA signale les points non vérifiés et ne valide pas le travail.

## Quand s’arrêter

- **Objectif atteint** — Le travail se termine lorsque chaque élément et le livrable complet satisfont aux exigences.
- **Corrections sans progrès** — La limite par défaut est de quatre retours par problème. Même avant cette limite, l’IA demande un avis humain si elle ne progresse plus et n’a aucune piste prometteuse.
- **Décision humaine nécessaire** — L’IA suspend le travail concerné avant toute modification des critères d’acceptation ou toute publication ou transmission externe sans autorisation préalable.

## Ressources facultatives

Indiquez le module voulu dans la demande ou les spécifications existantes. Les modèles de documents sont facultatifs.

> Suivez BLINDLOOP.md pour modifier l’écran. Utilisez aussi modules/ui_review.md pour la vérification.

| Fichier | Utilisation |
|---|---|
| `templates/CURRENT_SPEC.md` | Consigner l’objectif et les critères d’acceptation. |
| `templates/BOARD.md` | Transmettre les problèmes ouverts et les compteurs de retours entre sessions. |
| `modules/ui_review.md` | Examiner l’interface réelle et son ergonomie en détail. |
| `modules/whole_review.md` | Approfondir la vérification du résultat intégré, par exemple avant publication. |

## Usages et limites

BlindLoop convient aux résultats vérifiables comme une correction de bogue, la mise en œuvre de spécifications ou la comparaison avec des sources primaires. Lors de la recherche d’idées, la définition d’un bon résultat est parfois encore ouverte, sans base pour un verdict.

BlindLoop est un ensemble de consignes Markdown. Le lancement des agents, la séparation des conversations et les droits d’accès dépendent de votre environnement. Même une vérification indépendante peut laisser passer des erreurs. Utilisez aussi les autorisations et mécanismes d’approbation disponibles pour les actions sensibles comme la publication ou la suppression.

## Licence

[MIT License](https://github.com/BurnedEEL/BlindLoop/blob/main/LICENSE)
