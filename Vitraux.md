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
- L'abonner (son login est de la forme `son_nom.son_prenom`) aux *deux* points de vue : http://argos2.hypertopic.org/user/aaf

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

- Toujours sur la même photographie. Il va dans les réglages de LaSuli et ajoute un autre serveur : `http://steatite.hypertopic.org/`. Il voit que le nom du fichier (éventuellement modifié) est affiché ainsi que la date de prise de vue et la géolocalisation qui sont extraites à la volée.
- Il retourne au corpus et ouvre la photographie intitulée "sacrifice" (CTRL+F). Il voit qu'il y a deux noms concurrents.

Exercice 2: Mener son analyse
-----------------------------

### Corpus Krieger

Retournez sur la page principale de l'inventaire (<http://steatite.hypertopic.org>). 

Ouvrir le corpus *Vitraux - Dr. Krieger*.

Trier la liste par Nom.

Choisissez un corpus papier à propos d'une église Troyenne.
Choisissez-y un vitrail.

Dans le panneau LaSuli, créez votre point de vue avec ![plus](http://tosi.eu/mecano/img/plus.png "+"). Nommez-le ( ***Analyse par Lorraine*** )
![Point de vue](http://tosi.eu/mecano/img/vue.png "Point de vue")

#### Ajouter des mots-clefs

Enrichissez la description du vitrail grâce au corpus papier.
Pour cela, ajoutez des mots-clefs.
( Ne pas se soucier des catégories d'analyse)

![aj](http://tosi.eu/mecano/img/aj.png "Ajouter mot-clef")

Dans la fenêtre "Feuilleter les mots-clefs", cliquez sur votre analyse.
La liste des mots-clefs disponibles s'affiche. Si vous n'en n'avez pas, vous pouvez en créer.

![tag](http://tosi.eu/mecano/img/tag.png "tag")Attacher le mot-clef à ce vitrail

![tag](http://tosi.eu/mecano/img/tag.png "tag")Détacher le mot-clef de ce vitrail (réappuyer)

![créer](http://tosi.eu/mecano/img/creer.png "créer")Créer un nouveau un mot-clef

![Renommer](http://tosi.eu/mecano/img/rename.png "renommer")Renommer le mot-clef (nom par défaut : *Sans nom*)

![Supprimer](http://tosi.eu/mecano/img/poubelle.png "supprimer")Supprimer le mot-clef pour tous les vitraux

**Attention :** si vous ne cliquez pas sur ![tag](http://tosi.eu/mecano/img/tag.png "tag"), le mot clef sélectionné ne sera pas appliqué au vitrail.

Aussi, vous pouvez créer des arborescence de mot-clefs en sélectionnant le mot-clef avant d'en créer un fils.

Ajoutez des mots-clefs à votre vitrail.


#### Explorer les mots-clefs

Echangez votre corpus avec votre voisin, en vous indiquant quel vitrail vous aviez choisi.

En allant sur un vitrail, les infos affichées sur LaSuli indiquent les mots-clefs attachés par tous les analystes sous **Thèmes**.

![Thèmes](http://tosi.eu/mecano/img/themes.png "Thèmes")

Attachez d'autres mots-clefs au vitrail que l'on vous a donné, depuis votre point de vue.


#### Utiliser les autres points de vue
Positionnez vous sur le vitrail de votre choix.
Vous pouvez vous aider des points de vue des autres analystes pour enrichir le document.
Pour cela, ouvrez un autre point de vue ![plus](http://tosi.eu/mecano/img/plus.png "+").

![Autres](http://tosi.eu/mecano/img/other.png "Autres")

Sélectionnez le point de vue ***Histoire de l'art***

À nouveau, servez-vous des mots-clefs disponible pour tagger le vitrail.

Le point de vue Histoire de l'art est riche, vous pouvez explorer les catégories de mots clefs dans l'arbre.

![art](http://tosi.eu/mecano/img/art.png "Mots clefs art")"

Recommencez la manipulation avec le point de vue ***Histoire des religions***


### Analyse

Il est possible de visualiser toutes les informations attachées à un vitrail, ou à une liste de vitraux.
Nous allons pour cela utiliser un autre logiciel : **Porphyry**.


### Et après ?

Vous voulez en savoir plus ?
Notre site officiel se trouve à l'adresse <http://hypertopic.org/>.
Vous y trouverez des copies d'écran, des vidéos, des articles scientifiques, ainsi qu'un lien vers [notre site communautaire](https://github.com/Hypertopic/Protocol/wiki).








