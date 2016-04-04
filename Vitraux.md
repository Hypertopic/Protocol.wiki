Atelier proposé le 1er avril 2016 à l'occasion du second forum de l'*Association des archivistes de France*.

Archives numériques et construction du sens : Les vitraux de Troyes
===================================================================

Dans la suite de cet atelier, nous manipulerons trois logiciels conçus dans la perpective d'ouvrir une **autre voie** dans la manière d'aborder la question de la **sémantique sur le Web** :

- **Steatite**, *serveur de traitement, d'émission et d'archivage d'images*,
- **LaSuli**, *logiciel d'annotation sociale à l'usage des lecteurs-interprètes*,
- **Porphyry**, *logiciel de feuilletage multi-dimensionnel d'arborescences documentaires*.

À un certain moment de l'atelier, vous aurez **besoin d'un compte**. Vous pouvez en demander un dès maintenant à l'adresse <contact@hypertopic.org>.

Écrire dans la marge
--------------------

- Ouvrez Firefox (il est nécessaire pour installer LaSuli).
- Allez sur le site de [Steatite](http://steatite.hypertopic.org/). Parmi les corpus iconographiques proposés, quatre commencent par "Vitraux" : 
  - `Vitraux - Recensement` correspond à un recensement du mobilier des petites églises de l'Aube effectué entre 1907 et 1914 (série "7fi" des Archives de l'Aube),
  - `Vitraux - Moleda` à des clichés réalisés par un photographe professionnel à la demande des Archives de l'Aube,
  - `Vitraux - CNRS` à un extrait de l'ouvrage (actuellement épuisé) "Vitraux de Champagne-Ardenne" publié en 1992 par l'Inventaire général des monuments et richesses artistiques de la France aux Éditions du CNRS dans la collection "Corpus vitrearum",
  - `Vitraux - Dr Krieger` au dépôt auprès des archives de l'Aube d'une série de photographie des vitraux de l'Aube par Denis Krieger – amateur de vitraux connu sur le Web pour son très beau site sur les vitraux d'Europe,
  - `Vitraux - Bénel` qui ouvre le projet, dans le prolongement du précédent, aux amateurs qui pourraient ainsi contribuer en déposant leurs propres photographies. 
- Ouvrez le corpus du recensement de 1907-1914, puis choisissez une photographie de vitrail.
- [Installez LaSuli](https://hypertopic.s3.amazonaws.com/lasuli.xpi).
- Alors que la photographie est à l'écran, affichez LaSuli (`Affichage> Panneau latéral > LaSuli`).
- Observez les métadonnées.
- Allez dans les réglages, en bas à droite de LaSuli ![Réglages](http://tosi.eu/mecano/img/settings.png "Réglages") et saisissez le login qui vous a été attribué et le mot de passe que vous avez défini.
- Ajoutez la clef `created` et la valeur `1907/1914` (période de création du document selon la norme Dublin Core).
- Retournez dans la page des corpus, et allez voir celui d'A. Bénel. Ouvre la deuxième photographie. Constatez que les attributs (comme le numéro de baie) peuvent aussi être "sur mesure".

Tous les serveurs naissent égaux
--------------------------------

- Toujours sur la même photographie. Il va dans les réglages de LaSuli et ajoute un autre serveur : `http://steatite.hypertopic.org/`. Il voit que sont affichés le nom du fichier (éventuellement modifié par un humain) ainsi que la date de prise de vue et la géolocalisation qui sont extraites à la volée.
- Il retourne au corpus et ouvre la photographie intitulée "sacrifice" (CTRL+F). Il voit qu'il y a deux noms concurrents.

C'est mon point de vue !
------------------------

- Distribuer les photocopies de l'extrait du Corpus vitrearum (aux éditions du CNRS). S'il y a plus de 10 usagers ayant un ordinateur utilisable, scinder les fascicules.
- L'usager retourne dans la page des corpus, et va voir celui du Dr Krieger. Il choisit une photographie de la cathédrale qu'il a dans son fascicule.
- Si ce n'est pas déjà fait, il peut définir l'auteur (`creator: Denis Krieger`) et le lieu (`spatial: Cathédrale Saint-Pierre Saint-Paul, Troyes`) de la prise de vue.
- Il va enrichir la description du vitrail grâce à ce qu'en dit le fascicule. 
- Il crée son point de vue avec ![plus](http://tosi.eu/mecano/img/plus.png "+"), le nomme ( ***Analyse par Lorraine*** ) et ajoute des mots clefs.

![Point de vue](http://tosi.eu/mecano/img/vue.png "Point de vue") 

![aj](http://tosi.eu/mecano/img/aj.png "Ajouter mot-clef").

![tag](http://tosi.eu/mecano/img/tag.png "tag")Attacher le mot-clef à ce vitrail

![tag](http://tosi.eu/mecano/img/tag.png "tag")Détacher le mot-clef de ce vitrail (réappuyer)

![créer](http://tosi.eu/mecano/img/creer.png "créer")Créer un nouveau un mot-clef

![Renommer](http://tosi.eu/mecano/img/rename.png "renommer")Renommer le mot-clef (nom par défaut : *Sans nom*)

![Supprimer](http://tosi.eu/mecano/img/poubelle.png "supprimer")Supprimer le mot-clef pour tous les vitraux

**Attention :** s'il ne clique pas sur ![tag](http://tosi.eu/mecano/img/tag.png "tag"), le mot clef sélectionné ne sera pas appliqué au vitrail.

Aussi, il peut créer des arborescence de mot-clefs en sélectionnant le mot-clef avant d'en créer un fils.

- L'usager indique à son voisin quel vitrail il avait choisi et inversement.
- Depuis son point de vue, l'usager attache d'autres mots-clefs au vitrail de son voisin.
- Dans le volet "document", il peut voir une synthèse des mots-clefs attachés par l'ensemble des analystes sous la forme d'un nuage de thèmes. 

![Thèmes](http://tosi.eu/mecano/img/themes.png "Thèmes")

Un point de vue partagé
-----------------------

- L'usager se positionne sur le vitrail de son choix.
- Il ouvre le point de vue **histoire de l'art** ![plus](http://tosi.eu/mecano/img/plus.png "+").

![Autres](http://tosi.eu/mecano/img/other.png "Autres")

- Il utilise les mots-clefs disponibles pour tagger le vitrail. Le point de vue "Histoire de l'art" est riche, on peut explorer l'arborescence.

![art](http://tosi.eu/mecano/img/art.png "Mots clefs art")

Il recommence la manipulation avec le point de vue **Histoire des religions**.

Feuilleter les analyses et faire des hypothèses
-----------------------------------------------

- L'usager installe et lance Porphyry.
- Il ouvre les deux points de vue de l'analyste "aaf".
- Les analyses sont très basiques, le corpus incomplet, mais les co-occurences sont déjà potentiellement intéressantes : l'usager explore le graphe (clic : faire une nouvelle requête ; CTRL+clic : ajouter à la requête).