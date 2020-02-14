# Liste des fonctions membres n’étant pas attachées à une propriété

**Draw** ( ) : génère le bouton correspond à l’état actuel.

**Enable** (estActivé) : rends l’objet de formulaire image actif/inactif et passe le bouton en état « disable » si inactif. Attends un booléen en paramètre. Lance automatiquement la méthode « Draw ».

**Export** (nomTemplate  { ; cheminDossierTemplate}) : Permets de créer un template de votre objet AJUI Button dans un fichier au format JSON. La formule requiert en premier paramètre le nom à associer au template (nom du fichier). Un deuxième paramètre optionnel vous permet de spécifier le chemin de dossier, sinon il sera exporté dans le dossier par défaut (…/Ressources/AJUI_Button_Templates/).

**Hide** ( ) : cache le bouton.

**RemovePropertyException** (formule ; état) : permets de supprimer une exception liée à une propriété. Le nom de la formule liée à la propriété doit être mis en premier paramètre. Le deuxième paramètre correspond à l’état.

**RemovePropertyExceptions** (formule ) : Permets de supprimer l’ensemble des exceptions liées à une propriété. Le nom de la formule liée à la propriété doit être mis en premier paramètre.

**ResetAllStates** ( ) : Permets de supprimer l’ensemble des exceptions.

**ResetState** (état) : Permets de supprimer l’ensemble des exceptions d’un état. Vous devez passer la constante correspondant à l’état en paramètre (ne s’applique pas à l’état défaut).

**Show** ( ) : affiche le bouton.

❗️ À noter que les fonctions membres **Enable**, **Hide** et **Show** sont en fait des wrapper des deux méthodes 4D « OBJECT SET VISIBLE » et « OBJECT SET ENABLE ». Vous pouvez très bien les utiliser directement si vous le souhaitez.
