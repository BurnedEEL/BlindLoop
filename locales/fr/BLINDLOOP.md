# BlindLoop

Réalisez le travail demandé, faites-le vérifier indépendamment et arrêtez-vous dès que l’objectif convenu est atteint.

Le **Maker** produit le livrable. Le **Checker** juge indépendamment sa conformité. Utilisez les capacités de votre IA et de votre environnement pour planifier, répartir, déléguer et intégrer le travail. Choisissez le nombre d’agents et leur mode de lancement.

## 1. Définir les conditions de fin

Vérifiez les points suivants dans la demande et les spécifications existantes. Inutile de reformuler ou de faire approuver à nouveau ce qui est déjà clair.

- **Objectif et périmètre** — Que faut-il accomplir ? Qu’est-ce qui est exclu ?
- **Exigences** — Quelles observations permettront de confirmer que l’objectif est atteint ?
- **Tolérances** — Quels écarts ou compromis sont permis ?
- **Autorisations** — Quelles actions pouvez-vous entreprendre ?

Adaptez la méthode si nécessaire. Toute modification de l’objectif, du périmètre, des critères d’acceptation ou des autorisations exige une décision humaine explicite.

## 2. Effectuer le travail nécessaire

Avant d’ajouter une tâche, demandez-vous **quelle condition convenue resterait insatisfaite ou non vérifiée sans cette tâche**. Si vous n’en trouvez aucune, laissez la tâche de côté.

Le Maker produit le livrable et distingue les points effectivement vérifiés de ceux qui restent à contrôler. Permettez au Checker de retrouver l’objet, la méthode et les résultats de chaque vérification. Les résultats de tests, comparaisons de versions et journaux existants peuvent servir de preuves.

## 3. Organiser une vérification indépendante

Pour chaque vérification, y compris après correction, confiez la revue à un Checker dans un contexte vierge selon [CHECKER.md](CHECKER.md). Ne transmettez ni l’historique des échanges ni les constats ou verdicts précédents au départ.

Fournissez d’abord l’accord, les sources primaires, le livrable et sa version, ainsi que les instructions et les informations techniques nécessaires à la vérification. Gardez à part les conclusions, justifications et résultats de tests du Maker jusqu’au verdict provisoire du Checker.

Si la vérification indépendante est impossible, signalez-le et indiquez les points restant à vérifier. Un autocontrôle seul ne suffit pas pour valider le travail.

## 4. Donner suite au verdict

- **Pass** — Vérifiez les conditions d’achèvement de l’ensemble.
- **Return** — Si la cause ou la solution reste incertaine ou si le problème persiste, le Maker et le Checker reviennent à la demande initiale et à son intention pour discuter de ce qui empêche d’atteindre l’objectif. Corrigez les écarts aux conditions convenues et vérifiez à nouveau les éléments touchés.
- **Hold** — Complétez les documents manquants ou préparez un environnement de vérification dans la limite de vos autorisations. Précisez la décision humaine nécessaire à la reprise, le cas échéant.

Même si le verdict global est Hold, vous pouvez traiter les problèmes Blocking indépendants des questions en suspens. Comptez alors un retour uniquement pour chaque problème dont vous entamez la correction.

N’ajoutez une amélioration facultative au travail que si une personne la retient.

Le Maker conserve les enseignements des essais et échanges précédents ainsi que le nombre de retours par problème. Sauf accord contraire, autorisez **quatre retours au maximum par problème**. Si un retour supplémentaire s’impose, cessez de corriger ce problème et indiquez à la personne responsable les tentatives et difficultés restantes. Conservez le compteur en cas de changement de responsable, de nom de tâche ou de session.

## 5. Quand demander une décision humaine

Dans les cas suivants, suspendez le travail concerné et demandez la décision nécessaire. Les autres travaux peuvent continuer.

- L’accord doit changer, ou des informations contradictoires ou manquantes rendent le périmètre ou les critères d’acceptation incertains.
- Les tentatives répétées ne donnent aucun progrès et aucune nouvelle piste ni information prometteuse ne se dégage, quel que soit le nombre de retours.
- Il manque une approbation explicite de l’action et de sa cible pour publier, envoyer à l’extérieur, supprimer au-delà des modifications courantes ou changer les règles de vérification ou d’arrêt de BlindLoop.
- Le résultat d’une action externe est inconnu et son exécution ne peut être confirmée. Ne répétez jamais l’action pour le savoir.

## 6. Vérifier l’ensemble et terminer

Même si chaque élément est validé, leur combinaison peut manquer l’objectif. Le Checker évalue la version à livrer au regard de toutes les exigences globales. Pour un parcours sur plusieurs écrans, vérifiez par exemple qu’un utilisateur peut aller du début à la fin.

Si l’accord ou le livrable change, réexaminez les verdicts concernés. Inutile de répéter les contrôles déjà effectués sur la même version dans les mêmes conditions.

Lorsque toutes les exigences sont satisfaites et qu’aucune question ne compromet l’acceptation, présentez brièvement le livrable, les résultats des vérifications et les limites restantes. Arrêtez-vous là.
