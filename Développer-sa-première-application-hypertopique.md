# Paquetages, fonctions fléchées et promesses

1. Sur www.npmjs.org, chercher le paquetage `hypertopic`.
2. Choisissez de le tester en ligne ("Test hypertopic in your browser").
3. En vous basant sur la documentation (à droite), interrogez les serveurs pour avoir la liste des corpus de l'utilisateur `vitraux`. Que fait la deuxième ligne ? Quand ? À partir de quelles données ?
4. Étudiez le code permettant d'obtenir le contenu des points de vue et des corpus d'un utilisateur.
   1. Simplifiez le code pour n'avoir que le contenu des corpus.
   2. Adaptez votre code pour demander les attributs de ces mêmes corpus. Quel attribut correspond au lieu ?
   3. Adaptez votre code pour demander les valeurs de cet attribut.
5. Traiter les données 
   1. pour n'avoir que le second niveau des données,
   2. pour n'avoir que le troisième niveau,
   3. pour ne garder que les clefs,
   4. Fusionnez les lieux (avec `concat` et l'opérateur de décomposition d'ES6).
   4. Supprimez les doublons (avec `Array.from` et `new Set` d'ES6).
   5. Filtrer les lieux qui sont à Troyes.
   6. Échangez les lignes de traitement pour que ce soit plus optimisé.