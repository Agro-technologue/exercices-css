| Duel | Élément | Ma prédiction | Pourquoi ? | Résultat observé |
|---|---|---|---|---|
| 1 | `p.graine` |couleur verte | .graine est appelée deux fois et vert en dernière position.| couleur verte|
| 2 | `h2.recolte` | couleur verte| les classes priment sur les balises| couleur verte|
| 3 | `p#arrosoir.outil` | couleur bleue| l'id prime sur tout| couleur bleue|
| 4 | `p.engrais` | couleur purple (violet)| purple est le style dans le html| couleur violette|
| 5 | le `<p>` dans `div.sol` (couleur ? bordure ?) | couleur brown (brun)| p herite de son parent div| couleur brune|
| 6 | `p#tracteur.machine` | couleur de la classe "rouge"| à cause de l'indicateur "! important" de la classe.| couleur rouge|