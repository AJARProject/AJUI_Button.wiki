# Installation

**AJUI_Button** doit être placé dans le dossier composant de votre application.

# Principes d'utilisation

Dans cette partie, nous décrivons la suite d’opération à réaliser afin de générer un simple Bouton dans le contexte du formulaire principal.

## Prérequis

**AJUI_Button** a besoin d’un objet de type image qui va servir de modèle. Cet objet est fourni avec la librairie [AJUI_Library](https://github.com/AJARProject/AJUI_Library) que vous pouvez ouvrir depuis votre application (/File/Open/Object Library...) et il vous suffira de faire glisser (Drag & Drop) l’objet « Button_object » sur votre formulaire. Dans le cadre de la v18 de 4D, il vous faut utiliser la version projet de la libraire (seulement en mode projet).

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Library/blob/master/wikiMedia/AJUI_Library2.png">
</p>

Vous pourrez dupliquer cet objet pour créer autant de boutons que nécessaire. Chaque bouton devra avoir un nom spécifique que vous pouvez définir à votre fantaisie. 

Si vous créez le bouton par vous-même, n’oubliez pas d’activer les événements requis au fonctionnement du bouton (voir le chapitre sur les événements).


## Bases de création d'un bouton

La première chose à faire lors de la création d’un bouton est d’ouvrir la méthode de votre objet de formulaire image et de créer une instance avec la méthode « New AJUI_Button ». Ensuite, associer le nom de votre bouton à l’instance avec la fonction membre « Name ». Voilà, le bouton est créé et va utiliser les valeurs par défaut, il ne vous reste plus qu'à adapter les paramètres de ce bouton à vos besoins en termes d'interface et de fonctionnement.

Pour cela, il suffit d’appeler les fonctions membres des propriétés qui sont décrites dans le chapitre correspondant. Tester, les différentes compositions et types. Changer également les valeurs des propriétés pour différent état en utilisant les constantes. Pour finir, encapsuler le tout dans un événement « on load » et lancer la fonction « Draw ».

Dans la suite du chapitre, quelques exemples sont exposés et nous vous conseillons grandement d'étudier le code source de l’application « AJUI_ButtonLab » servant de démo au composant.


### Bouton simple avec texte

```4d
Case of
  : (Form event code=On Load)
  Form.btn1:=New AJUI_Button
  Form.btn1.Name("btn1")
  Form.btn1.Composition("text")

    //default definition
  Form.btn1.Label(AJUI_btn_default;"Simple Text Button")
  Form.btn1.BGColor(AJUI_btn_default;"white")
  Form.btn1.BorderColor(AJUI_btn_default;"#47A1F1")
  Form.btn1.BorderSize(AJUI_btn_default;2)
  Form.btn1.FontStyle(AJUI_btn_default;"none")
  Form.btn1.FontColor(AJUI_btn_default;"#47A1F1")

    //hover definition
  Form.btn1.Label(AJUI_btn_hover;"Btn Hover")
  Form.btn1.BGColor(AJUI_btn_hover;"#47A1F1")
  Form.btn1.BorderSize(AJUI_btn_hover;3)
  Form.btn1.FontStyle(AJUI_btn_hover;"Bold")
  Form.btn1.FontColor(AJUI_btn_hover;"white")

    //active definition
  Form.btn1.Label(AJUI_btn_active;"Btn active")

End case

Form.btn1.Draw()
```

### Bouton simple avec image

```4d
Case of
  : (Form event code=On Load)
  Form.btn2:=New AJUI_Button
  Form.btn2.Name("btn2")
  Form.btn2.Composition("picture")
  Form.btn2.Type("circle")

    //default definition
  Form.btn2.PicturePath(AJUI_btn_default;"svg/si-glyph-dice-1.svg")
  Form.btn2.PictureHeight(AJUI_btn_default;20)
  Form.btn2.PictureWidth(AJUI_btn_default;20)

    //hover definition
  Form.btn2.PicturePath(AJUI_btn_hover;"svg/si-glyph-dice-2.svg")
  Form.btn2.PictureHeight(AJUI_btn_hover;30)
  Form.btn2.PictureWidth(AJUI_btn_hover;30)
  Form.btn2.BGColor(AJUI_btn_hover;"red")

    //active definition
  Form.btn2.PicturePath(AJUI_btn_active;"svg/si-glyph-dice-3.svg")
  Form.btn2.PictureHeight(AJUI_btn_active;40)
  Form.btn2.PictureWidth(AJUI_btn_active;40)
  Form.btn2.BGColor(AJUI_btn_active;"orange")

End case

Form.btn2.Draw()
```

### Bouton composite

```4d
Case of
  : (Form event code=On Load)
  Form.btn3:=New AJUI_Button
  Form.btn3.Name("btn3")
  Form.btn3.Composition("composite")
  Form.btn3.CompActivateSecondColor(True)

    //default definition
  Form.btn3.Label(AJUI_btn_default;"Default")
  Form.btn3.BGColor(AJUI_btn_default;"white")
  Form.btn3.FontColor(AJUI_btn_default;"#47A1F1")
  Form.btn3.BorderSize(AJUI_btn_default;3)
  Form.btn3.PicturePath(AJUI_btn_default;"4D_v16_60px.png")
  Form.btn3.CompPicturePosition(AJUI_btn_default;"left")
  Form.btn3.CompPictSizeAllocation(AJUI_btn_default;60)

    //hover definition
  Form.btn3.Label(AJUI_btn_hover;"Hover")
  Form.btn3.BGColor(AJUI_btn_hover;"grey")
  Form.btn3.FontColor(AJUI_btn_hover;"white")
  Form.btn3.FontStyle(AJUI_btn_hover;"Bold")

    //active definition
  Form.btn3.Label(AJUI_btn_active;"Active")
  Form.btn3.BGColor(AJUI_btn_active;"lightblue")
  Form.btn3.BGSecondaryColor(AJUI_btn_active;"lightgrey")


End case

Form.btn3.Draw()
```

### Résultat

<p align="center">
  <img src="https://github.com/AJARProject/AJUI_Button/blob/master/wikiMedia/btnExResult.png">
</p>

# AJUI_Button classe

Depuis la V18R3, vous pouvez remplacer l'instance retournée par **New AJUI_Button** par l'appel de la classe Button. Les fonctions de la classe Button utilisent les mêmes noms et les mêmes paramètres que pour les formules obtenable par **New AJUI_Button**. Les valeurs par défaut sont également les mêmes.

La seule différence en terme de code se trouvent lors de la création de l'instance : 

````4d
  //avec les formules
    $myBtn:=new AJUI_Button ()

  //avec la classe
    $myBtn:= AJUI_Button.new ()
````