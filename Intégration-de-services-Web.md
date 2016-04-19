Troyes étant la "Cité du vitrail", nous allons développer ensemble une application mobile permettant aux touristes de suivre des parcours thématiques à travers la ville. La réalisation sera grandement facilitée par la réutilisation et l'intégration de services Web existants : 

* `http://steatite.hypertopic.org/` pour les photographies des vitraux (l'image proprement dite, son nom, ses métadonnées incorporées),
* `http://argos2.hypertopic.org/` pour la description factuelle des photographies et l'indexation thématique des vitraux,
* `https://www.google.fr/maps/place/` pour la carte correspondante au nom d'un lieu.

Le TP sera réalisé dans un fichier HTML local testé dans Safari (nous verrons pourquoi plus tard).

Première étape : Liste des vitraux représentant un personnage donné
-------------------------------------------------------------------

Le code de la première étape vous est fourni : 

```html
<html>
<head>
<link rel='stylesheet' type='text/css' href='http://steatite.hypertopic.org/stylesheet.css' />  
</head>
<body>
<script src="https://code.jquery.com/jquery-2.2.3.min.js"></script>
<script>
$.ajax({
  url: 'http://argos2.hypertopic.org/topic/56e092d8a6179a788c74b618b29801c0/f1520229979b11428f94a004f880c022',
  dataType: 'json',
  success: function(data) {
    for (var r of data.rows) {
      if (r.value.item) {
        var picture_id = r.value.item.id;
        $('body').append('<div class="picture" id="'+picture_id+'"/>');
      }
    }
  }
});
</script>
</body>
</html>
```

Vérifiez que le menu "Développement" est activé (à changer dans "Préférences... > Avancées").
Grâce à l'"inspecteur Web", comparez le JSON récupéré et le DOM de la page HTML. Soyez sûr de comprendre exactement comment cela fonctionne avant de passer à la suite.

Deuxième étape : Récupération des vignettes correspondantes
-------------------------------------------------------------------


Troisième étape : Optimisation
------------------------------

