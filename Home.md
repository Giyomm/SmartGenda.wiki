# Wiki Smartgenda

## Comment Installer l'application ?

**!!Attention les instructions d'installation ci-dessous ne sont valide que pour une installation sous Android Studio 2.0 minimum!!**
- 1. Récupérer (cloner) l'application grâce au lien git: `https://github.com/Giyomm/SmartGenda.git`
- 2. Dans Android Studio sélection l'option Check our project from Version Control > GitHub
- 3. Laissez gradle faire le reste...
- 4. Veillez à ne pas ajouter les fichiers libs ou .xml proposés au projet.
- 5. Lancer l'application.


## Comment utiliser l'application ?

**!!Si vous désirez utilisez l'application sur votre téléphone n'oubliez pas d'installer les drivers associé!!**

L'application se compose de 3 parties distinctes: Calendrier, Évènement, Notification

### Page Calendrier
Sur cette page vous trouverez un calendrier.Vous pourrez naviguer sur celui-ci comme dans un calendrier électronique classique: 
- Pour changer de mois utiliser les flèches "suivante" et "précédente" ou faite un swipe sur le calendrier
- Vous pouvez également choisir directement le jour, le mois et l'année sur lequel vous rendre en restant appuyer sur le nom du mois. Un Calendrier natif Android s'ouvrira vous permettant ainsi de naviguer plus facilement.
- Vous remarquerez qu'un jour est surligné en bleu: il s'agit du jour courant. (Les jours passés sont quant à eux grisé)
- Pour ajouter un évènement sur un jour il vous suffit de rester appuyer sur le jour pour lequel vous désirez ajouter un évènement. Une pop s'ouvrira alors vous listant tous les évènements prévu pour le jour sélectionné. A partir de cette fenêtre vous pourrait mettre à jour, supprimer ou tout simplement ajouter un évènement.
- Vous pouvez également ajouter un évènement en appuyer sur le bouton vert marqué d'un "+" en haut à droite de la page.
- L'encadré gris en haut de la page vous indique le prochain évènement à venir.

### Page Évènement
Cette page est un formulaire vous permettant de créer votre évènement. Certains champs sont néanmoins obligatoire pour valider la création d'un évènement.
- Le nom, la date et l'heure d'un évènement sont des champs obligatoires.
- Vous pouvez également ajouter une description à l'évènement.
- En appuyant sur l'icône du marqueur de carte Google vous arriverez sur une page vous permettant de choisir une destination pour un évènement. Rentrer le nom de votre destination puis appuyer sur "Chercher" avant de sauvegarder votre destination. **!!Attention veillez à activer votre GPS et à établir une connexion à internet!!**
- Après avoir choisis une date et une destination vous remarquerez que l'application commencera à récupérer des informations sur la météo. Si tous se passe bien vous verrez la température moyenne et la météo du jour et du lieu de l'évènement s'afficher. Il se peut cependant que la météo ne s'affichent pas. (En effet, nous récupérons les informations d'un site de prévisions ne donnant de prévisions météorologiques que 4 jours en avance. Cette API ne permet pas non plus d'avoir accès à la météo hors métropole française)
- Vous pourrez également choisir le type de notifications désirez dans la liste éponyme. Si vous le désirez, en appuyant sur le bouton vert "+" à côté de cette liste, vous pourrez vous rendre sur la page pour personnaliser vos notifications.
- Enfin appuyer sur le bouton sauvegarder pour enregistrer votre évènement.


### Page Notifications
Cette page vous permet de personnalisez vos notifications pour un évènement en cours de création. Sur cette page vous pourrez donner un nom à votre notification, lui choisir une sonnerie, une couleur et bien évidemment choisir les rappels. Certains champs sont cependant obligatoire, notamment le nom de la notification et vous devez au moins choisir 1 rappel pour la notification.
- Pour valider la création de votre notification, appuyer sur le bouton vert "sauvegarder" en bas de page. Vous reviendrez ainsi sur la page de création d'un évènement et pourrez continuer votre travail.