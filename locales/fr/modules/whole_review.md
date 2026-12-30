# Vérification d’ensemble

Ce module facultatif aide à détecter les incohérences qui échappent aux contrôles isolés, avant publication ou lors du regroupement de changements. Si son utilisation est convenue, le Checker suit [CHECKER.md](../CHECKER.md) et examine la version à livrer.

## Déduire le périmètre de l’objectif

Déterminez, d’après la demande et les sources primaires, le point de départ des utilisateurs et le résultat attendu. Incluez les zones indirectement concernées par les conditions convenues, notamment les fonctions partageant données ou paramètres.

## Vérifier les éléments ensemble

Retenez les points pertinents pour le livrable et les conditions convenues.

- **Transmissions** — Utilisez la sortie réelle de chaque étape comme entrée de la suivante. Vérifiez valeurs, formats, unités et ordre.
- **Comportement existant** — Essayez les autres parcours touchés et vérifiez que les comportements requis sont préservés.
- **Effet global** — Même si chaque changement répond à ses exigences, vérifiez que leur combinaison ne compromet pas l’objectif initial et n’impose pas d’effort inutile. Si l’ensemble respecte l’objectif et les exigences, toute simplification supplémentaire relève de **Suggestion**.
- **Distribution et références** — Vérifiez la présence des modifications requises dans la version distribuée et la cohérence des documents, liens et paramètres fournis. Recherchez les anciennes références après déplacement ou renommage.

Le filtrage des produits et l’export CSV peuvent réussir leurs tests séparément sans que l’export reçoive le filtre choisi. Filtrez la liste dans l’interface, exportez directement depuis cette vue et comparez produits et ordre à l’affichage.

## Verdict

Résumez version, parcours vérifiés, résultats et preuves. Rendez un verdict global. Si un parcours décisif reste à vérifier, choisissez **Hold** et précisez le contrôle nécessaire. Les validations partielles ne suffisent pas.

Après correction, vérifiez à nouveau le parcours en cause et les zones touchées. Réutilisez les résultats valides pour la même version dans les mêmes conditions. Un même problème relevé lors des contrôles individuel et global d’une même soumission compte pour un seul retour.

La validation globale ne vaut pas autorisation de publier ou de transmettre à l’extérieur.
