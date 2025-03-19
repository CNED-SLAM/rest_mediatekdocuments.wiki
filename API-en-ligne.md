<strong>Important :</strong><br>
Il semblerait que la plupart des hébergeurs n'arrivent pas à interpréter la fonction filter_input. Par prudence, il est préférable de la remplacer. Allez dans 'Url.php', fonction 'recupMethodeHTTP()'. Si le return contient ceci : '<code>return filter_input(INPUT_SERVER, 'REQUEST_METHOD');</code>', remplacez le par : 
<pre><code>return $_SERVER['REQUEST_METHOD'] ?? 'GET';</code></pre><br>

Pour déployer l'API, vous pouvez, soit le faire chez un hébergeur, soit dans une VM en ligne. <br>
Avant de décider, lisez bien les informations suivantes.


<h1>Déploiement chez un hébergeur</h1>
Attention, les hébergeurs mettent généralement en place un paramétrage qui protège l'accès aux API REST.<br>
Dans ce cas, il est possible que les verbes HTTP susceptibles de modifier le contenu des données, soient bloqués pas défaut (POST, PUT, DELETE).<br>
C'est le cas pour PlanetHoster. La modification de ce paramétrage n'est malheureusement possible qu'en prenant la version payante.<br>
C'est aussi le cas pour 000webhost, un autre hébergeur qui propose une offre gratuite, mais qui bloque PUT et DELETE (il laisse le POST, peut-être en partant du principe qu'il n'altère pas les données existantes).<br><br>

Je n'ai pas testé, mais il semblerait que l'hébergeur <strong>awardspace</strong> propose, parmi ses abonnements, un gratuit qui permet tous les verbes (GET, POST, PUT, DELETE) ainsi que les triggers que certains hébergeurs bloquent.<br>
Ceci dit, il pose un autre problème : perdre les information du username/pwd de l'authentification classique. Pour éviter ce problème, il faut modifier le '.haccess' en ajoutant les 2 lignes suivantes juste après la ligne 'RewriteEngine on' : 
<pre><code>RewriteCond %{HTTP:Authorization} ^(.+)$
RewriteRule ^(.*)$ - [E=HTTP_AUTHORIZATION:%1]
</code></pre>
Si malgré cette modification dans le fichie .htaccess, l'authentification basique est toujours bloquée, alors voici un mode opératoire alternatif (proposé par AL) :<br>
Le but est d'ajouter des en-êtes HTTP "X-auth-User" et "X-Auth-Pass" dans le front-end de l'applicaiton. Voici des captures pour montrer les modifications à apporter dans le fichier ApiRest.cs (en laissant les informations sensibles dans le fichier App.config) : <br>
![ApiRest](https://github.com/user-attachments/assets/6d1580b0-eb92-40f6-aab4-41c03c07a1a8)
![API GETINSTANCE](https://github.com/user-attachments/assets/6fab1aba-13db-4f47-92a7-b4ef4f85a370)
![Class Access](https://github.com/user-attachments/assets/56c9d33c-6d78-4e97-9174-34f6f3a49a3d)

A tester.<br><br>
Dans le cadre d'un déploiement, voici donc les 4 possibilités : <br>
- trouver un hébergeur qui propose une offre gratuite mais sans bloquer les verbes HTTP (il faudrait tester alwaysdata) ;<br>
- prendre une offre payante qui permet déviter les blocages ;<br>
- modifier la logique d'entrée de l'API en mettant tout en GET et en ajoutant un paramètre dans l'URL pour connaître la méthode choisie ;<br>
- installer l'API dans une VM en ligne (explications dans la seconde partie).<br>
Si vous faites le choix d'un hébergeur, il suffit alors de déployer l'API comme un site classique, en le copiant dans le dossier www (ou équivalent) de votre compte en ligne et en transférant le script de la BDD avec le phpMyAdmin en ligne de l'hébergeur. Il faut bien sûr modifier les informations de connexion à la BDD, dans l'API.


<h1>Déploiement dans une VM chez Azure</h1>
L'autre solution consiste à créer une VM sur Azure, soit de typr Windows, soit de type linux en installant une pile applicative contenant tout le nécessaire (Apache, interpréteur php, MySQL...). La suite de ce mode opératoire concerne une VM Windows.<br>
<br>
Pour vérifier le nombre de crédits qu'il vous reste sur Azure, allez à l'adresse suivante : <br>
<a href="https://www.microsoftazuresponsorships.com/Balance">https://www.microsoftazuresponsorships.com/Balance</a>
<br>
Pour pouvoir transférer les fichiers de votre ordinateur vers la VM distante, au moment où vous voulez vous connecter à la VM (avec la connexion bureau à distance), dans la fenêtre qui s'ouvre : <br>
- cliquez en bas sur "Afficher les options"<br>
- allez dans l'onglet "ressources locales"<br>
- cliquez en bas sur "Autres"<br>
- cochez la ligne "lecteurs"<br>
- faites OK<br>
- saisissez les informations de connexion dans l'onglet Général<br>
- cliquez sue Connexion<br>
Dans la VM, si vous ouvrez un explorateur de fichiers, vous verrez que vous avez accès aussi à vos disque locaux. Ce sera plus pratique pour récupérer l'api et le script de la BDD.<br>
<br>
Dans la VM, installez wampserver. Il n'y a plus qu'à copier le dossier de l'API dans www de wamp et créer la BDD. <strong>Attention, vous n'êtes plus dans le cadre de tests locaux : ne restez pas en root sans pwd. Créez un utilisateur avec pwd qui a seul les droits d'accès à la BDD et pensez à modifier la chaîne de connexion à la BDD, dans l'API.</strong><br>
<br>
Pour arriver à accéder au wamp de l'extérieur, voici les 2 manipulations à faire dans la VM : <br>
- cliquez sur l'icône de wamp > Apache > httpd-vhosts.conf. Changez "Require local" en "Require all granted". Enregistrez et relancez les services.<br>
- menu Windows, tapez "firewall pour ouvrir "Windows Defender Firewall", cliquez sur "Turn Windows Defender Firewall on or off", Dans la partie "Private network setting", sélectionnez "Turn off..." puis OK. Cela parait violent mais la VM est chez Azure qui a lui-même des protections. Si vous trouvez un paramétrage plus fin du parefeu, ça m'intéresse. J'ai tenté d'ouvrir juste apache : ce n'est pas suffisant.<br>
<br>
A partir de là, l'API est opérationnelle et accessible via le domaine créé pour accéder à votre VM, suivi du nom du dossier contenant l'API, suivi des phrases classiques d'accès. Il est possible de tester avec Postman à partir de votre ordinateur.


<h1> Sauvegarde automatisée de la BDD</h1>
Pour gérer la sauvegarde de la BDD et l'automatiser, se référer à la seconde partie de l'article suivant : <br>
<a href="https://github.com/CNED-SLAM/mediatekformation/wiki/Automatiser-la-sauvegarde-d'une-BDD">https://github.com/CNED-SLAM/mediatekformation/wiki/Automatiser-la-sauvegarde-d'une-BDD</a>