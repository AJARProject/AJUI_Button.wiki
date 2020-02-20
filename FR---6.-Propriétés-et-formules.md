# Liste des propriétés

Un bouton possède un ensemble de propriétés qui vont permettre de définir sa représentation et ses interactions avec le formulaire hôte. Dans ce chapitre, nous allons passer en revue les différentes propriétés existantes accessibles par une formule faisant office de **Setter** et également de **Getter** si on ne leur passe aucun paramètre.

Toutes les formules pourront être appelées au premier niveau de l’objet. 

:warning: concernant les formules nécessitant l’état du bouton (state/état), celui-ci est obligatoire, seul le deuxième paramètre est optionnel pour réaliser un **Getter**.

Concernant les propriétés touchant aux couleurs, vous pouvez leur passer un code couleur en hexadécimal (Ex : 0x00FFFFFF) ou sous forme de chaînes CSS (Ex : "black", "#0A509E").

 Il est recommandé de ne pas modifier manuellement les propriétés dont les valeurs ne sont pas définies par des formules, car elles sont gérées en interne par le composant.

NB : Dans les sections suivantes de ce chapitre 2 nous serons amenés à utiliser le terme Btn (Button) en lieu et place de Bouton pour des soucis de cohérences avec les noms définis en anglais dans les formules.


## Global

Propriétés globales se trouvant au deuxième niveau de l’objet  : btn.**global**

| Formule | Description |
| --- | --- |
| **Composition** -> string<br>_Par défaut_ : text<br>_Paramètre_ :<br> * Composition du bouton (string) | Composition du bouton  :<br>- text<br>- picture<br>- composite |
| **Name** -> string<br>_Par défaut_ : chaîne vide<br>_Paramètre_ :<br> * Nom du bouton (string) | Nom du bouton et donc de l’objet de formulaire image. |
| **OnClick** -> string<br>_Par défaut_ : chaîne vide<br>_Paramètres_ :<br> * Callback (string)<br> * Paramètres (object) | Nom de la méthode de callback sur l’événement « On Click ». Vous pouvez passer en deuxième paramètre un objet contenant les paramètres du callback. |
| **OnDoubleClick** -> string<br>_Par défaut_ : chaîne vide<br>_Paramètres_ :<br> * Callback (string)<br> * Paramètres (object) | Nom de la méthode de callback sur l’événement « On Double Click ». Vous pouvez passer en deuxième paramètre un objet contenant les paramètres du callback. |
| **Type** -> string<br>_Par défaut_ : rectangle<br>_Paramètre_ :<br> * Type du bouton (string) | Type du bouton (forme) :<br>- rectangle<br>- circle. |

<br>

## Box

Propriétés liées au conteneur se trouvant au deuxième niveau de l’objet  : btn.**box**

| Formule | Description |
| --- | --- |
| **BGColor** -> string<br>_Par défaut_ :  #4d9ad4<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Couleur de fond primaire (string) | Couleur du bouton principale. Il est possible de définir un taux d’opacité (%) (Ex: black:80 - noir avec une opacité de 80%). |
| **CornerRadius** -> longint<br>_Par défaut_ : 5<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Taille de l’arrondi des bords  (longint) | Valeur du rayon appliqué aux quatre angles du bouton. |
| **Height** -> longint<br>_Par défaut_ : -1<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Hauteur du bouton (longint) | Hauteur du bouton. La valeur -1 prend comme hauteur celle définie dans l’éditeur de formulaire |
| **Resizable** -> boolean<br>_Par défaut_ : False<br>_Paramètre_ :<br> * Redimensionne l’objet formulaire  | Si vrai (True), il prendra en compte les valeurs définies (width et height). Si faux (False), il prend en compte les dimensions de l’objet de formulaire image défini dans l’éditeur de formulaire. |
| **Width** -> longint<br>_Par défaut_ : -1<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Largeur du bouton (longint) | Largeur du bouton. La valeur -1 prend comme largeur celle définie dans l’éditeur de formulaire. |

<br>

## Border

Propriétés liées à la bordure se trouvant au deuxième niveau de l’objet  : btn.**border**

| Formule | Description |
| --- | --- |
| **BorderColor** -> string<br>_Par défaut_ : #0a509e<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Couleur de bordure (string) | Couleur de la bordure. Il est possible de définir un taux d’opacité (%). |
| **BorderSize** -> longint<br>_Par défaut_ : 0<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Taille de bordure (longint) | Taille de la bordure. |

<br>

## Text

Propriétés liées aux éléments textuels se trouvant au deuxième niveau de l’objet : btn.**text**

| Formule | Description |
| --- | --- |
| **FontColor** -> string<br>_Par défaut_ : white<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Couleur du texte (string) | Couleur du texte. Il est possible de définir un taux d’opacité (%). |
| **FontName** -> string<br>_Par défaut_ : Arial, Helvetica, MS Sans Serif<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Nom de police (string) | Nom de la police à utiliser. Plusieurs polices peuvent être entrées en les séparant par une virgule sans espace. Le composant recherchera la première police utilisable par rapport à votre OS. |
| **FontSize** -> longint<br>_Par défaut_ : 16<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Taille de police (longint) | Taille de police. |
| **FontStyle** -> string<br>_Par défaut_ : chaîne vide<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Style de police (string) | Style de police :<br>- Bold<br>- Italic<br>- Underline<br>- Strikethrough |
| **Label** -> string<br>_Par défaut_ : Label<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Libellé du bouton (string) | Texte à afficher. |
| **TextMarginHorizontal** -> longint<br>_Par défaut_ : 0<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * marge horizontale (longint) | Marge horizontale appliquée au texte permettant d’ajouter un écart lorsque celui-ci est aligné à gauche ou à droite. Si le texte est centré, cela permet de le compresser. La marge s’applique de chaque côté du texte. |

<br>

## Picture

Propriétés liées aux éléments images se trouvant au deuxième niveau de l’objet : btn.**picture**

| Formule | Description |
| --- | --- |
| **ColorToReplace** -> string<br>_Par défaut_ : chaîne vide<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Couleur à remplacer (string) | Couleur actuelle d’un SVG. Ici c'est la valeur de la balise « fill ». |
| **PictureHeight** -> longint<br>_Par défaut_ : -1<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Hauteur de l'image (longint) | Hauteur de l’image. La valeur -1 prend la hauteur originelle de l'image. |
| **PictureOpacity** -> longint<br>_Par défaut_ : 100<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Opacité de l'image (longint) | Picture opacity rate. |
| **PicturePath** -> string<br>_Par défaut_ : chaîne vide<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Chemin du fichier image (string) | Chemin de dossier depuis le dossier « ressources ».<br><br>Vous pouvez également utiliser « # » plus le nom de votre fichier image comme chemin ( valable uniquement avec un template AJUI Button importé si la ou les images associées sont dans le même dossier que le template) |
| **PictureRatio** -> real<br>_Par défaut_ : 1<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Ratio de la taille de l'image (real) | Agrandis/réduis la taille de l'image. Il est pris en considération à la place des propriétés hauteur et largeur. La valeur 1 désactive la prise en compte du ratio (1 = taille actuelle de l'image). |
| **ReplacingColor** -> string<br>_Par défaut_ : chaîne vide<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Nouvelle couleur (string) | Couleur devant remplacer la couleur actuelle dans une image de type SVG.  |
| **PictureScale** -> longint<br>_Par défaut_ : 0<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Échelle de l’image  (string) | Redimensionnement de l’image par rapport à la taille du bouton d’après ce pourcentage. À la priorité sur toutes les autres propriétés modifiant la taille. La valeur zéro désactive cette opération. La valeur doit être comprise entre 0 et 100 |
| **PictureWidth** -> longint<br>_Par défaut_ : -1<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Largeur de l'image (longint) | Largeur de l’image. La valeur -1 prend la largeur originelle de l'image. |

<br>

## Composite

Propriétés liées aux éléments composites se trouvant au deuxième niveau de l’objet : btn.**composite**

| Formule | Description |
| --- | --- |
| **CompActiveSecondColor** -> boolean<br>_Par défaut_ : False<br>_Paramètre_ :<br> * Activer la couleur secondaire (boolean) | Active la couleur secondaire. |
| **BGSecondaryColor** -> string<br>_Par défaut_ : #9fddf9<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Couleur de fond secondaire (string) | Couleur secondaire pour le composite. Il est possible de définir un taux d’opacité (%). |
| **CompLinked** -> boolean<br>_Par défaut_ : False<br>_Paramètre_ :<br> * Lier le texte et l'image (boolean) | Lie le texte à l’image et applique un padding entre eux (couleur secondaire n’est pas active dans ce cas). |
| **CompPadding** -> longint<br>_Par défaut_ : 10<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Padding entre le texte et l'image (longint) | Padding entre l’image et le texte si lié. |
| **CompPicturePosition** -> string<br>_Par défaut_ : left<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Position de l'image (string) | Position de l’image dans le bouton (ne s’applique que pour les composites). <br><br>Position disponible  :<br>- left<br>- right<br>- top<br>- bottom |
| **CompPictSizeAllocation** -> longint<br>_Par défaut_ : 30<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Taille allouée à l'image (longint) | Espace alloué à l’image par rapport au texte. Cela sert à redimensionner l’image si elle dépasse les limites du bouton.<br><br>Cette valeur sera appliquée sur la hauteur ou la largeur en fonction de la position de l’image par rapport au texte. Cette valeur représente des pixels. |
| **CompTextAlign** -> string<br>_Par défaut_ : center<br>_Paramètres_ :<br> * État du bouton  (constante)<br> * Alignement du texte (string) | Alignement du texte dans le bouton composite  :<br>- left<br>- center<br>- right). |