# Paquetages, fonctions fléchées et promesses

1. Sur www.npmjs.org : 
   1. chercher le paquetage `hypertopic`,
   2. Choisissez de le tester en ligne ("Test hypertopic in your browser").
3. À partir d'éléments de code glanés dans la documentation (à droite) : 
   1. Interrogez les serveurs pour avoir la liste des corpus de l'utilisateur `vitraux`.
   2. Lors de la construction de l'objet Hypertopic, pourquoi y a-t-il plusieurs serveurs ?
   3. D'après vous que fait la première ligne du bloc principal (`getView`) ? Combien de fois ?
   4. Que fait la deuxième ligne ? Quand ? À partir de quelles données ?
4. À partir du code permettant d'obtenir le contenu des points de vue et des corpus d'un utilisateur.
   1. Que fait exactement la seconde ligne du bloc principal ? Simplifiez la pour n'avoir que le contenu des corpus.
   2. Adaptez votre code pour demander les attributs de ces mêmes corpus. Quel attribut correspond au lieu ?
   3. Adaptez votre code pour demander les valeurs de cet attribut.
5. Traitez les données : 
   1. pour n'avoir que le second niveau des données,
   2. pour n'avoir que le troisième niveau,
   3. pour ne garder que les clefs,
   4. pour que les listes de lieux soient fusionnées (avec `concat` et l'opérateur de décomposition d'ES6).
   4. pour que les doublons soient supprimés (avec `Array.from` et `new Set` d'ES6).
   5. pour que seul les lieux qui sont à Troyes soient conservés (`filter` d'ES5.1).
   6. Échangez les lignes de traitement pour que ce soit plus optimisé.