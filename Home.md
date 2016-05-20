# Wiki Smartgenda

##Comment Installer l'application ?

Tout d'abord, veuillez effectuer cette étape sur votre téléphone : 
- 1. Allez dans les paramètres, ensuite dans la partie "Sécurité", veuillez cocher la case de "Sources inconnues" pour que votre téléphone autorise l'installation d'une application extérieure.

### Via GitHub

**!!Attention les instructions d'installation ci-dessous ne sont valides que pour une installation sous Android Studio 2.0 minimum!!**
- 1. Récupérer (cloner) l'application grâce au lien git: `https://github.com/Giyomm/SmartGenda.git`
- 2. Dans Android Studio sélectionner l'option Check our project from Version Control > GitHub
- 3. Laissez gradle faire le reste...
- 4. Veillez à ne pas ajouter les fichiers libs ou .xml proposés au projet.
- 5. Lancer l'application.

### Via l'APK

Vous pouvez aussi générer l'APK (fichier exécutable) de l'application et le l'exécuter depuis votre SmartPhone.
- 1. Cliquer sur le bouton qui se trouve dans la ToolBar d'Android Studio (Contient un robot vert et le nom de l'application).
- 2. Choisir ensuite "Edit Configurations".
- 3. Cliquer sur le bouton "+" vert qui se trouve en haut à gauche de la fenêtre affichée.
- 4. Choisir "Gradle".
- 5. Choisir le module en tant que "Gradle Project".
- 6. Dans le champs "Tasks", le remplir avec le mot "assemble".
- 7. Appuyer sur "Ok" et ensuite lancer l'application.
Vous trouverez ensuite le fichier APK dans ProjectName/app/build/outputs/apk, copiez le dans votre terminal et exécutez le.

## Comment utiliser l'application ?

**!!Si vous désirez utiliser l'application sur votre téléphone n'oubliez pas d'installer les drivers associés!!**

L'application se compose de 3 parties distinctes: Calendrier, Événement, Notification

### Page Calendrier
Sur cette page vous trouverez un calendrier.Vous pourrez naviguer sur celui-ci comme dans un calendrier électronique classique: 
- Pour changer de mois utilisez les flèches "suivante" et "précédente" ou faites un swipe sur le calendrier
- Vous pouvez également choisir directement le jour, le mois et l'année sur lequel vous rendre en restant appuyer sur le nom du mois. Un Calendrier natif Android s'ouvrira vous permettant ainsi de naviguer plus facilement.
- Vous remarquerez qu'un jour est surligné en bleu: il s'agit du jour courant. (Les jours passés sont quant à eux grisés)
- Pour ajouter un événement sur un jour il vous suffit de rester appuyer sur le jour pour lequel vous désirez ajouter un événement. Une pop s'ouvrira alors vous listant tous les événements prévu pour le jour sélectionné. A partir de cette fenêtre vous pourrez mettre à jour, supprimer ou tout simplement ajouter un événement.
- Vous pouvez également ajouter un événement en appuyant sur le bouton vert marqué d'un "+" en haut à droite de la page.
- L'encadré gris en haut de la page vous indique le prochain événement à venir. Un bouton "Trajet" sera disponible dans celui-ci. En appuyant dessus, vous serez redirigé vers l'application Google Map qui vous affichera un itinéraire de votre position jusqu'au lieu de l'évènement.

### Page Événement
Cette page est un formulaire vous permettant de créer votre événement. Certains champs sont néanmoins obligatoires pour valider la création d'un événement.
- Le nom, la date et l'heure d'un événement sont des champs obligatoires.
- Vous pouvez également ajouter une description à l’événement.
- En appuyant sur l'icône du marqueur de carte Google vous arriverez sur une page vous permettant de choisir une destination pour un événement. Rentrez le nom de votre destination puis appuyez sur "Chercher" avant de sauvegarder votre destination. **!!Attention veillez à activer votre GPS et à établir une connexion à internet!!**
- Après avoir choisis une date et une destination vous remarquerez que l'application commencera à récupérer des informations sur la météo. Si tout se passe bien vous verrez la température moyenne et la météo du jour et du lieu de l’événement s'afficher. Il se peut cependant que la météo ne s'affiche pas. (En effet, nous récupérons les informations d'un site de prévisions ne donnant de prévisions météorologiques que 4 jours en avance. Cette API ne permet pas non plus d'avoir accès à la météo hors métropole française)
- Vous pourrez également choisir le type de notifications désiré dans la liste éponyme. Si vous le souhaitez, en appuyant sur le bouton vert "+" à côté de cette liste, vous pourrez vous rendre sur la page pour personnaliser vos notifications.
- Enfin appuyez sur le bouton sauvegarder pour enregistrer votre événement.


### Page Notifications
Cette page vous permet de personnaliser vos notifications pour un événement en cours de création. Sur cette page vous pourrez donner un nom à votre notification, lui choisir une sonnerie, une couleur et bien évidemment choisir les rappels. Certains champs sont cependant obligatoires, notamment le nom de la notification et vous devez au moins choisir 1 rappel pour la notification.
- Pour valider la création de votre notification, appuyez sur le bouton vert "sauvegarder" en bas de page. Vous reviendrez ainsi sur la page de création d'un événement et pourrez continuer votre travail.