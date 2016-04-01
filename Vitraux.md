Atelier proposé à l'occasion du forum l'*Association des archivistes de France*.

Archives numériques et construction du sens : Les vitraux de Troyes
===================================================================

Dans la suite de cet atelier, nous manipulerons trois logiciels conçus dans la perpective d'ouvrir une **autre voie** dans la manière d'aborder la question de la **sémantique sur le Web** :

- **Steatite**, *serveur de traitement, d'émission et d'archivage d'images*,
- **LaSuli**, *logiciel d'annotation sociale à l'usage des lecteurs-interprètes*,
- **Porphyry**, *logiciel de feuilletage multi-dimensionnel d'arborescences documentaires*.

Pendant qu'Aurélien fait l'introduction
---------------------------------------

- Sur votre propre ordinateur, inviter chaque personne ayant un ordinateur à rejoindre la communauté "Vitraux" : http://vitraux.community.hypertopic.org
- Vérifier qu'elle crée son mot de passe (à partir du courriel reçu)... et l'a retenu !
- L'abonner (son login est de la forme `son_prenom.son_nom`) aux *deux* points de vue : http://argos2.hypertopic.org/user/aaf

Note : Pour la suite, les adresses de Steatite, LaSuli, Porphyry sont indiquées sur https://git.io/vitraux

Écrire dans la marge
--------------------

- L'usager va sur le site de Steatite, ouvre le corpus du recensement de 1907-1914, choisit une photographie de vitrail.
- Il installe LaSuli et l'affiche ( *Affichage> Panneau latéral > LaSuli *).
- Il voit un certain nombre de métadonnées.
- Il va dans les réglages, en bas à droite de LaSuli ![Réglages](http://tosi.eu/mecano/img/settings.png "Réglages") et saisit son login et son mot de passe.
- Il ajoute la clef `created` et la valeur `1907/1914` (date de création selon la norme Dublin Core).
- L'usager retourne dans la page des corpus, et va voir celui d'A. Bénel, et ouvre la deuxième photographie. Il voit que l'on peut aussi mettre des attributs sur mesure comme le numéro de baie.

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
- Il crée son point de vue avec ![plus](http://tosi.eu/mecano/img/plus.png "+"), le nomme ( ***Analyse par Lorraine*** )
![Point de vue](http://tosi.eu/mecano/img/vue.png "Point de vue") et ajoute des mots clefs.

![aj](http://tosi.eu/mecano/img/aj.png "Ajouter mot-clef").

![tag](http://tosi.eu/mecano/img/tag.png "tag")Attacher le mot-clef à ce vitrail

![tag](http://tosi.eu/mecano/img/tag.png "tag")Détacher le mot-clef de ce vitrail (réappuyer)

![créer](http://tosi.eu/mecano/img/creer.png "créer")Créer un nouveau un mot-clef

![Renommer](http://tosi.eu/mecano/img/rename.png "renommer")Renommer le mot-clef (nom par défaut : *Sans nom*)

![Supprimer](http://tosi.eu/mecano/img/poubelle.png "supprimer")Supprimer le mot-clef pour tous les vitraux

**Attention :** si vous ne cliquez pas sur ![tag](http://tosi.eu/mecano/img/tag.png "tag"), le mot clef sélectionné ne sera pas appliqué au vitrail.

Aussi, vous pouvez créer des arborescence de mot-clefs en sélectionnant le mot-clef avant d'en créer un fils.

- L'usager indique à son voisin quel vitrail il avait choisi et inversement.
- Depuis son point de vue, l'usager attache d'autres mots-clefs au vitrail de son voisin .
- Dans le volet "document", il peut voir une synthèse des mots-clefs attachés par l'ensemble des analystes sous la forme d'un nuage de thèmes. 

![Thèmes](http://tosi.eu/mecano/img/themes.png "Thèmes")

Un point de vue partagé
-----------------------

- L'usager se positionne sur le vitrail de son choix.
- Il ouvre le point de vue "histoire de l'art" ![plus](http://tosi.eu/mecano/img/plus.png "+").

![Autres](http://tosi.eu/mecano/img/other.png "Autres")

Sélectionnez le point de vue ***Histoire de l'art***

- Il utilise les mots-clefs disponibles pour tagger le vitrail. Le point de vue "Histoire de l'art" est riche, on peut explorer l'arborescence.

![art](http://tosi.eu/mecano/img/art.png "Mots clefs art")

Recommencez la manipulation avec le point de vue ***Histoire des religions***

Feuilleter les analyses et faire des hypothèses
-----------------------------------------------

- L'usager installe et lance Porphyry.
- Ouvrir les deux points de vue de l'analyste "aaf".
- Les analyses sont très basiques, le corpus incomplet, mais les co-occurences sont déjà potentiellement intéressantes : l'usager explore le graphe (clic : faire une nouvelle requête ; CTRL+clic : ajouter à la requête).

