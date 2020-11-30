## DEPRACATED
### The descriptions here are only keep in compatibility if you are not using the AJUI_Button class.

A button has a set of properties that will define its representation and interactions with the host form. In this chapter, we will review the different existing properties accessible by a formula that acts as **Setter** and also as **Getter** if no parameter is passed to them (the parameter corresponding to the state remains mandatory). 

All formulas can be called up at the first level of the object.

:warning: concerning the formulas requiring the state of the button, this one is mandatory, only the second parameter is optional to realize a **Getter** in this case.

For color-related properties, you can give them a color code in hexadecimal (e. g. 0x00FFFFFFFF) or as CSS strings (e. g. "black", "#0A509E").

It is recommended not to manually modify properties whose values are not defined by formulas because they are managed internally by the component.

## Global

Global properties at the second level of the object : btn.**global**

| Formula | Description |
| --- | --- |
| **Composition** -> string<br>_Default value_ : text<br>_Parameter_ :<br> * Button composition (string) | Button composition :<br>- text<br>- picture<br>- composite |
| **Name** -> string<br>_Default value_ : empty string<br>_Parameter_ :<br> * Button name (string) | Name of the button and therefore of the picture form object. |
| **OnClick** -> string<br>_Default value_ : empty string<br>_Parameters_ :<br> * Callback (string)<br> * Parameters (object) | Name of the callback method on the event « On Click ». You can pass in the second parameter an object that contains the callback parameters. |
| **OnDoubleClick** -> string<br>_Default value_ : empty string<br>_Parameters_ :<br> * Callback (string)<br> * Parameters (object) | Name of the callback method on the event « On Double Click ». You can pass in the second parameter an object that contains the callback parameters. |
| **Type** -> string<br>_Default value_ : rectangle<br>_Parameter_ :<br> * Button type (string) | Button type (shape) :<br>- rectangle<br>- circle. |

<br>

## Box

Properties related to the container on the second level of the object : btn.**box**

| Formula | Description |
| --- | --- |
| **BGColor** -> string<br>_Default value_ : #4d9ad4<br>_Parameters_ :<br> * Button state (constant)<br> * Primary color (string) | Main button color. It is possible to define an opacity rate (%). (E.g.: black:80 - black with 80% opacity). |
| **CornerRadius** -> longint<br>_Default value_ : 5<br>_Parameters_ :<br> * Button state (constant)<br> * Corner radius (longint) | Value of the radius applied to the four corners of the buttons. |
| **Height** -> longint<br>_Default value_ : -1<br>_Parameters_ :<br> * Button state (constant)<br> * Button height (longint) | Button height. The value -1 takes the original height of the picture |
| **padding** -> longint<br>_Default value_ : 3<br>_Parameters_ :<br> * Button state (constant)<br> * Button padding (longint) | Button padding. Set the padding of the button, cannot be <0 |
| **Resizable** -> boolean<br>_Default value_ : False<br>_Parameter_ :<br> * Resize form object (boolean) | If true, it will take into account the values passed in height and width. If false, it takes into account the dimensions of the picture object in the form editor. |
| **Width** -> longint<br>_Default value_ : -1<br>_Parameters_ :<br> * Button state (constant)<br> * Button width (longint) | Button width. The value -1 takes the original width of the picture |

<br>

## Border

Border properties at the second level of the object : btn.**border**

| Formula | Description |
| --- | --- |
| **BorderColor** -> string<br>_Default value_ : #0a509e<br>_Parameters_ :<br> * Button state (constant)<br> * Border color (string) | Border color. It is possible to define an opacity rate (%). |
| **BorderSize** -> longint<br>_Default value_ : 0<br>_Parameters_ :<br> * Button state (constant)<br> * Border size (longint) | Border size. |

<br>

## Text

Properties related to text elements on the second level of the object : btn.**text**

| Formula | Description |
| --- | --- |
| **FontColor** -> string<br>_Default value_ : white<br>_Parameters_ :<br> * Button state (constant)<br> * Text color (string) | Text color. It is possible to define an opacity rate (%). |
| **FontName** -> string<br>_Default value_ : Arial, Helvetica, MS Sans Serif<br>_Parameters_ :<br> * Button state (constant)<br> * Font name (string) | Name of the font to use. Several fonts can be entered by separating them with a comma without spaces. The component will search for the first usable font in relation to your OS. |
| **FontSize** -> longint<br>_Default value_ : 16<br>_Parameters_ :<br> * Button state (constant)<br> * Font size (longint) | Font size. |
| **FontStyle** -> string<br>_Default value_ : empty string<br>_Parameters_ :<br> * Button state (constant)<br> * Font style (string) | Font style :<br>- Bold<br>- Italic<br>- Underline<br>- Strikethrough |
| **textAlign** -> string<br>_Default value_ : "center"<br>_Parameters_ :<br> * Button state (constant)<br> * Text Align (string) | Text Align :<br>- left<br>- center<br>- right |
| **Label** -> string<br>_Default value_ : Label<br>_Parameters_ :<br> * Button state (constant)<br> * Button label (string) | Text to be displayed. |
|**TextMarginHorizontal** -> longint<br>_Default value_ : 0<br>_Parameters_ :<br> * Button state (constant)<br> * Horizontal margin (longint) | Horizontal margin applied to the text to add a gap when it is aligned to the left or right. If the text is centered, it can be compressed. The margin applies to each side of the text. |

<br>

## Picture

Properties related to picture elements on the second level of the object : btn.**picture**

| Formula | Description |
| --- | --- |
| **ColorToReplace** -> string<br>_Default value_ : empty string<br>_Parameters_ :<br> * Button state (constant)<br> * Old color (string) | Current color of a SVG picture. Value of the tag "fill". |
| **PictureHeight** -> longint<br>_Default value_ : -1<br>_Parameters_ :<br> * Button state (constant)<br> * Picture height (longint) | Picture height. The value -1 takes the original height of the picture. |
| **PictureOpacity** -> longint<br>_Default value_ : 100<br>_Parameters_ :<br> * Button state (constant)<br> * Opacity of the picture (longint) | Picture opacity rate. |
| **PicturePath** -> string<br>_Default value_ : empty string<br>_Parameters_ :<br> * Button state (constant)<br> * Path of the picture (string) | Folder path from the "resources" folder.<br><br>You can also use "#" plus the name of your picture file as a path. This will only work with an imported AJUI Button template and the picture must be located in the same folder as the template. |
| **PictureRatio** -> real<br>_Default value_ : 1<br>_Parameters_ :<br> * Button state (constant)<br> * Ratio of the picture size (real) | Enlarges/reduces the picture size. It is taken into consideration instead of the properties height and width. The value 1 disables the consideration of the ratio  (1 = current picture size). |
| **ReplacingColor** -> string<br>_Default value_ : empty string<br>_Parameters_ :<br> * Button state (constant)<br> * New color (string) | Color to replace the current color in an SVG picture. |
| **PictureScale** -> longint<br>_Default value_ : 0<br>_Parameters_ :<br> * Button state (constant)<br> * Scale of the picture (string) | Resizing the picture according to the size of the button according to a percentage. Overrides all other properties that change the size. The value zero disables this operation. The value must be between 0 and 100. |
| **PictureWidth** -> longint<br>_Default value_ : -1<br>_Parameters_ :<br> * Button state (constant)<br> * Picture width (longint) | Picture width. The value -1 takes the original width of the picture. |

<br>

## Composite

Properties related to composite elements at the second level of the object : btn.**composite**

| Formula | Description |
| --- | --- |
| **CompActiveSecondColor** -> boolean<br>_Default value_ : False<br>_Parameter_ :<br> * Activate second color (boolean) | Active second color. |
| **BGSecondaryColor** -> string<br>_Default value_ : #9fddf9<br>_Parameters_ :<br> * Button state (constant)<br> * Secondary color (string) | Secondary color for composite. It is possible to define an opacity rate (%) (example: black:80 - black with 80% opacity). |
| **CompLinked** -> boolean<br>_Default value_ : False<br>_Parameter_ :<br> * Bind text and picture (boolean) | Binds the text with the picture and applies a padding between them (secondary color is not active in this case). |
| **CompPadding** -> longint<br>_Default value_ : 10<br>_Parameters_ :<br> * Button state (constant)<br> * Padding between text and picture  (longint) | Padding between the picture and the text if linked. |
| **CompPicturePosition** -> string<br>_Default value_ : left<br>_Parameters_ :<br> * Button state (constant)<br> * Picture position (string) | Position of the picture in the button (only applicable for composites).<br><br>Available position :<br>- left<br>- right<br>- top<br>- bottom |
| **CompPictSizeAllocation** -> longint<br>_Default value_ : 30<br>_Parameters_ :<br> * Button state (constant)<br> * Size allocated to the picture (longint) | Space (in px) allocated to the picture in proportion to the text. This is used to resize the picture if it exceeds the button limits.<br><br>This value will be applied to the height or width depending on the position of the image in relation to the text. |
| **CompTextAlign** -> string<br>_Default value_ : center<br>_Parameters_ :<br> * Button state (constant)<br> * Text align (string) | Text align in the composite button :<br>- left<br>- center<br>- right). |