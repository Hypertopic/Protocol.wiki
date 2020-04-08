## Expérimenter les tests automatisés d'interfaces utilisateurs

Dans cette section, vous allez devoir indiquer *comment* tester les différentes étapes d'un scénario (ce que vous n'aviez pas eu à faire dans le scénario précédent puisque vous aviez copié-collé toutes les étapes d'un autre scénario en changeant seulement les données). 

Maintenant que vous avez bien compris le cycle du TDD, nous pouvons nous en écarter temporairement : nous allons tester une fonctionnalité existante (`#32`:`Assign an existing topic to an item`). Cela vous permettra de voir tout de suite si vos tests sont bien écrits.

Revenez à la branche maître (`v7`) puis créez une nouvelle branche `feature-32` : 

    git checkout v7
    git checkout -b feature-32

Faites une copie de `features/attribute_set.feature` en tant que `features/topic_assign.feature`. Ne gardez qu'un seul scénario et adaptez le pour décrire l'item non plus avec un attribut mais avec une catégorie existante (par exemple `Monture en chef d'œuvre` du point de vue `Histoire de l'art`). Pour éviter un petit bug de Cucumber, dans les textes, remplacez les apostrophes droites `'` par des apostrophes courbes `‘`.

Lancez le test : 

    cucumber features/topic_assign.feature

Les étapes déjà définies sont exécutées. Par contre, Cucumber vous donne le squelette des deux étapes à définir. Copiez le squelette du `Quand` dans `features/step_definition/event.rb` et le `Alors` dans `features/step_definition/outcome.rb`.

Pour le `Alors` : 

- remplacez le nom du paramètre (`|string|`) pour qu'il soit plus explicite (`|topic|`),
- cherchez s'il n'y a pas une étape existante qui serait synonyme, vérifiez que les opérations Capybara correspondent bien à la manière la plus simple de vérifier le résultat,
- vous pouvez donc supprimer le squelette que vous avez ajouté et modifier la dernière étape de votre scénario pour réutiliser l'étape existante.

