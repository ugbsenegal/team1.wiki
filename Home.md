**Bienvenue sur le wiki de l'application UGBfood!** 
  
![IMG_1555138771048](https://user-images.githubusercontent.com/48717213/56939882-56685080-6b0b-11e9-8881-518f91325fe1.png)




# **Motivation**

A l'Université Gaston Berger de Saint-Louis (UGB), on compte deux restaurants publics universitaires et plusieurs autres privés disséminés au sein du campus social qui est assez vaste : ceci montre une offre importante en ce qui concerne le milieu de la restauration. Ces établissements proposent chaque jour des menus aux clients. Cependant, ces derniers peinent à avoir accès aux différents menus afin de pouvoir faire un choix. C'est donc pour palier à ce problème que nous avons décidé de nous lancer dans le développement d'une application dédiée aux restaurants de l'UGB: c'est l'application UGBfood.

# **Design**
![2](https://user-images.githubusercontent.com/48716241/57049600-3f8b4080-6c68-11e9-9c82-1f82461644dc.png)

UGBfood est une application permettant aux étudiants de l'université Gaston Berger de Saint-Louis de consulter le menu des restaurants publics et privés se trouvant dans le campus universitaire. Elle permet également de commander en ligne dans les restaurants privés.
L'utilisateur peut consulter le menu des restaurants publics et privés sans pour autant être connecté. Cependant, pour passer une commande dans les restaurants privés, il devra se connecter avec son identifiant et son mot de passe. S'il se trouve qu'il n'avait pas créer de compte auparavant, il faudra alors qu'il en crée un.

L'application comprend:

 - Une page **"Accueil"** ayant quatre boutons: un bouton "Restaurants publics" qui renvoie à cette page, un bouton "Restaurants privés" qui renvoie vers celle privée, un bouton "Se connecter" pour aller à la page "Connexion" et un bouton "A propos" pour avoir des informations sur l'application.

![3](https://user-images.githubusercontent.com/48716241/57049670-98f36f80-6c68-11e9-8790-b720f8d501ba.png)


***

- Une page **"Restaurants publics"** comprenant deux boutons: un bouton "Restaurant 1" et un bouton "Restaurant 2". Cette interface présente aussi un chemin vers chacun des restaurants publics de l'UGB grâce au bouton "Localisation" . Au clic sur l'un des boutons, l'utilisateur est renvoyé vers une page contenant les menus du déjeuner et du dîner du restaurant ciblé.

![4](https://user-images.githubusercontent.com/48716241/57049787-1cad5c00-6c69-11e9-83f5-588f7fe9ec29.png)


***

- Une page **"Restaurants privés"** qui a plusieurs boutons, chacun représentant le restaurant concerné. Au clic sur l'un d'eux, l'utilisateur est renvoyé vers une page contenant le menu du jour du déjeuner et du dîner ainsi que le menu proposé par le fast-food du restaurant choisi.

![5](https://user-images.githubusercontent.com/48716241/57049836-4fefeb00-6c69-11e9-9b02-02acd25c24b5.png)
![6](https://user-images.githubusercontent.com/48716241/57049841-52524500-6c69-11e9-8ce4-9dd3c6fb5a31.png)



Une fois sur cette page, l'utilisateur pourra faire glisser les interfaces pour parcourir le menu ou cliquer directement sur les fragments (déjeuner, dîner, fast-food) pour passer sa commande.

![8](https://user-images.githubusercontent.com/48716241/57049893-83327a00-6c69-11e9-8411-f8aaf6a2fc2b.png)
![9](https://user-images.githubusercontent.com/48716241/57049894-83cb1080-6c69-11e9-9f6e-f42306e6e9e9.png)


***

- Une page **"Connexion"** permettant à l'utilisateur de se connecter: un nom d'utilisateur et un mot de passe sont requis.

![7](https://user-images.githubusercontent.com/48716241/57049917-934a5980-6c69-11e9-8f60-a6914e0cff3e.png)


***

- Une page **"Inscription"** pour créer un compte en donnant son nom, son prénom, son email et un mot de passe.

![11](https://user-images.githubusercontent.com/48716241/57050010-0227b280-6c6a-11e9-91b6-5210f39d7cba.png)


***

- Un pop-up **"A propos"** qui donne les informations sur l'application.

![10](https://user-images.githubusercontent.com/48716241/57050085-65b1e000-6c6a-11e9-8af3-a48674b89a7a.png)


***

Au clic sur "Commander" dans un restaurant privé, si l'utilisateur n'était pas déjà connecté, il est renvoyé vers le formulaire de connexion.

# **Design (Papier/crayon)**

Voici le design papier crayon de l'application UGBfood.

![20190423_000242](https://user-images.githubusercontent.com/48716241/56541651-da469980-655b-11e9-95ae-1eb92037072c.jpg)

# **Video**

Dans cette partie, une capsule est présentée montrant l'application en activité. Veuillez cliquez sur le lien de la vidéo : [Lire la première vidéo](https://youtu.be/QmPa_greX9M) ou [celle mise à jour](https://youtu.be/yn7zBeV4bEY)


# **Le poster**(créé par Team1UGB)

![1](https://user-images.githubusercontent.com/48716241/57049545-0357e000-6c68-11e9-9845-268e11305563.png)

# L'équipe

Elle est composée de quatre membres.

Seynabou Lo

Mariama Diarra Bousso Diop

Amadou Diop

El Hadji Aly Kane

![IMG-20190423-WA0037](https://user-images.githubusercontent.com/48716241/56541618-c56a0600-655b-11e9-9f9c-a2ae21976423.jpg)

# Prototype (apk)

https://github.com/ugbsenegal/team1/blob/master/app/app-debug.apk

# **Outils utilés**
     Dans le cadre de ce projet, on a eu a se familliarisé avec les outils suivants

### **Andoid Studio**
Cet outil qu'est notre principale outil pour l'implementation de l'application

![téléchargement](https://user-images.githubusercontent.com/48716241/57050341-a5c59280-6c6b-11e9-92a4-d0ef63d7bb0d.jpeg)

### **Firebase**
Firebase est un ensemble de services d'hébergement pour n'importe quel type d'application (Android, iOS, Javascript, Node.js, Java, Unity, PHP, C++ ...).

![logo-vertical](https://user-images.githubusercontent.com/48716241/57050807-e8886a00-6c6d-11e9-89e6-fa251d934e36.png)


Il nous a permis d'ajouter une base de données à l'application notament le login.

### **DesignEvo**

DesignEvo est un créateur de logo en ligne gratuit avec plus de 9 000 modèles que tout le monde peut utiliser pour créer un logo unique et convaincant en quelques minutes.

<img width="123" alt="246x0w" src="https://user-images.githubusercontent.com/48716241/57050636-3650a280-6c6d-11e9-8f30-4865508f2280.png">

# **Références**

https://www.google.com

https://www.youtube.com

https://www.stackoverflow.com

https://developer.android.com/docs

https://www.quora.com

Android App Developpement (On Play Store)