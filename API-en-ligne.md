<h1>Déploiement chez un hébergeur</h1>
Attention, les hébergeurs mettent généralement en place un paramétrage qui protège l'accès aux API REST.<br>
Dans ce cas, il est possible que les verbes HTTP susceptibles de modifier le contenu des données, soient bloqués pas défaut (POST, PUT, DELETE).<br>
C'est le cas pour PlanetHoster. La modification de ce paramétrage n'est malheureusement possible qu'en prenant la version payante.<br>
C'est aussi le cas pour 000webhost, un autre hébergeur qui propose une offre gratuite, mais qui bloque PUT et DELETE (il laisse le POST, peut-être en partant du principe qu'il n'altère pas les données existantes).<br><br>

En revanche, j'ai pu tester l'hébergeur <strong>AwardSpace</strong> qui propose, parmi ses abonnements, un gratuit qui permet tous les verbes (GET, POST, PUT, DELETE) ainsi que les triggers que certains hébergeurs bloquent.<br>
Personnellement je n'ai eu aucun problème et je n'ai touché à aucun paramétrage.<br>
Ceci dit, certains étudiants ont faits des retours sur des problèmes rencontrés (qui ne sont peut-être plus d'actualité, mais on ne sait jamais).<br><br>

<strong>Problème n°1 éventuel :</strong><br>
Perte d'information du username/pwd de l'authentification classique. Pour éviter ce problème, il faut modifier le '.haccess' en ajoutant les 2 lignes suivantes juste après la ligne 'RewriteEngine on' : 
<pre><code>RewriteCond %{HTTP:Authorization} ^(.+)$
RewriteRule ^(.*)$ - [E=HTTP_AUTHORIZATION:%1]
</code></pre><br>
<strong>Problème n°2 éventuel :</strong><br>
Si malgré cette modification dans le fichie .htaccess, l'authentification basique est toujours bloquée, alors voici un mode opératoire alternatif (proposé par AL) :<br>
Le but est d'ajouter des en-êtes HTTP "X-auth-User" et "X-Auth-Pass" dans le front-end de l'applicaiton. Voici des captures pour montrer les modifications à apporter dans le fichier ApiRest.cs (en laissant les informations sensibles dans le fichier App.config) : <br>
![ApiRest](https://github.com/user-attachments/assets/6d1580b0-eb92-40f6-aab4-41c03c07a1a8)
![API GETINSTANCE](https://github.com/user-attachments/assets/6fab1aba-13db-4f47-92a7-b4ef4f85a370)
![Class Access](https://github.com/user-attachments/assets/56c9d33c-6d78-4e97-9174-34f6f3a49a3d)<br><br>

Le déploiement chez un hébergeur se fait comme pour un site classique, en copiant le  dossier de l'API dans le dossier www (ou équivalent) de votre compte en ligne et en transférant le script de la BDD avec le phpMyAdmin en ligne de l'hébergeur (et exécuter le script). Il faut bien sûr modifier les informations de connexion à la BDD, dans l'API.<br>

<strong>ATTENTION<br>
Chez AwardSpace, au niveau du mot de passe d'accès à la BDD, ne mettez que des lettres et des chiffres. Ne mettez pas de caractères spéciaux.<br>
J'ai rencontré des problèmes à ce niveau.</strong>


<h1> Sauvegarde automatisée de la BDD</h1>
Pour gérer la sauvegarde de la BDD et l'automatiser, se référer à l'article suivant : <br>
<a href="https://github.com/CNED-SLAM/mediatekformation/wiki/Automatiser-la-sauvegarde-d'une-BDD">https://github.com/CNED-SLAM/mediatekformation/wiki/Automatiser-la-sauvegarde-d'une-BDD</a>