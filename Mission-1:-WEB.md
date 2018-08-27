J'ai choisi Nginx car contrairement à l'apache il n'utilise pas un modèle **Thread Driven** mais le **Event driven**.    
    
**Modèle Thread driven**     
     
Le Thread driven est un thread qui est responable du traitement de l'intégralité du site web.    
Ceci est un grand problème car pendant un grand nombre de connexions simultanés un grand nombre de thread est créé et se bloquent les uns les autres et pour le problème de c10k, cette architecture n'est pas la meilleure. 
     
         
**Modèle Event Driven**   
Dans ce modèle la on trouve qu'un seul thread qui traite toutes les requêtes qui disperse sur des handlers et qui eux redispersent si nécessaire.     
Très peu de threads sont créés ce qui améliore la performance de base pour ****c10k.
     
          
**Problème c10k**    
Le problème à gérer est de gérer au moins 10 000 connexions simultanées sur un serveur web.    
Dans les cas du site web actuel c'est le cas.    
     
     
     
         
Mon Nginx va me servir pour le Web contenant 3 sites: 
* Site Statique qui est celui de base et qui est accessible en www.fiedorczuk.ephec-ti.be
* Site B2B(buiseness to business) qui est la seulement pour les professionels b2b.fiedorczuk.ephec-ti.be
* Site intranet qui est accessible seulement pour le personnel de l'entreprise intranet.fiedorczuk.ephec-ti.be

     
**Implémentation de nginx**     
     
On lance l'image docker:      
`sudo docker run --name=nginx -d -p 80:80 -p 443:443 -v /home/wisienka/siteWeb:/usr/share/nginx/html:rw nginx`    
La commande fait:     
* Le nom du conteneur va être nginx   
* Le port 80 est ouvert pour la connexion en http
* Le port 443 est ouvert pour la connexion en https
* On montre le chemin de notre siteWeb pour nginx
* Docker tourne en tache de fond en mode démon

     
**Création des 3 sites**     
Dans son vps au niveau de ~ on crée un répertoire siteWeb qui va contenir les 3 répertoires: 
* www
* intranet
* b2b
     
J'ajoute nos fichiers sont notre site statique, le b2b ainsi que l'intranet. Je les ai ajoutés grâce à filezilla donc un FTP qui permet de transporter les fichiers de notre ordinateur vers un serveur.
     
**Accès au conteneur nginx et sa configuration**     
* On rentre dans l'image avec la commande suivante:      
`sudo docker exec -it nginx bash`     
     
* On va dans le dossier etc/nginx/conf.d et on édite le fichier default.conf, on supprime tout et on ajoute les lignes suivantes pour le site statique, b2b ainsi que l'intranet    
Site statique:    
      
`server { 
listen 80; 

root /usr/share/nginx/html/www; 
index index.html index.htm; 

server_name www.fiedorczuk.ephec-ti.be; 

location / { 
try_files $uri $uri/ =404; 
} 
} `    
    
Site B2B:     
`server { 
listen 80; 

root /usr/share/nginx/html/b2b; 
index index.php index.html index.htm; 

server_name b2b.fiedorczuk.ephec-ti.be; 

location / { 
try_files $uri $uri/ =404; 
} 
} `    
      
Intranet:    
`server { 
listen 80; 

root /usr/share/nginx/html/intranet; 
index index.html index.htm; 

server_name intranet.fiedorczuk.ephec-ti.be; 

location / { 
allow 54.37.65.60; 
deny all; 
try_files $uri $uri/ =404; 
} 
} `    
    
**MySql**   
* On télécharge l'image de base de données MySql    
`sudo docker pull mysql:latest`    

* Démarrer le container    
   `sudo docker run --name fiedorczukmysql -e MYSQL_ROOT_PASSWORD=dom -d -p 3306:3306 mysql:latest`    

* Accéder au conteneur mySql    
`sudo docker exec -ti [nom du containeur ou le nom du mysql] bash`    

* Accèder au mysql avec le compte root et le mot de passe qu'on as mis dans la commander pour démarrer le conteneur    
`mysql -u root -p;`     

* Création de la base de données        
`create database [nom de la base de données] [options];`    

* Je crée un utilisateur qui aura tous les droits sur la db en cas de panne et on lui ajoute tous les droits    
`create USER 'maintenance'@'localhost' IDENTIFIED BY 'azerty';`    
`grant all privileges on * . * TO 'maintenance'@'localhost';`    

* Création d'un utilisateur qui a juste le droit de faire les selects donc il ne peut pas modifier la bd    
`create USER 'emp1'@'localhost' IDENTIFIED BY 'dom';`    
`grant SELECT ON * . * TO 'emp1'@'localhost';`    

* Utiliser la bdd    
`use [nom de la bdd];`    

* On crée la table en remplissant les colonnes ainsi qu'on remplit cette table    
`create table entreprises( ID int not null auto_increment, NOMMAGASIN char(30) not null, LOCALITE varchar(80) not null, TELEPHONE not null, primary key (ID));`    
`insert into entreprises(NOMMAGASIN, LOCALITE, TELEPHONE) values('WOODY SA', 'RUE DE NAMUR 69, 1000 BRUXELLES, 104858100);`    
`insert into entreprises(NOMMAGASIN, LOCALITE, TELEPHONE) values('DUBOIS ET FILS', 'RUE DE BRUXELLES 48, 5000 NAMUR', '104959120');`    
`insert into entreprises(NOMMAGASIN, LOCALITE, TELEPHONE) values('HOUT SCRL', 'RUE DE FRANCE 33, 1000 BRUXELLES', 104858100);`    
* Pour sauvegarder les données et après la restaurer        
`mysqldump -u root -p fiedorczuk -P 3306 > BDD.sql`    
`mysql -u root -p -h fiedorczuk -P 3306 < BDD.sql`

* Pour utiliser la base de données on fait comme suit    
`mysqldump -u root -p fiedorczuk -P 3306 < BDD.sql`    
`use fiedorczuk;`     
`select * from entreprises;`    


**Tester le serveur**    
`sudo nginx -t`    
    
**Reset du nginx**    
`sudo docker stop ningx`    
`sudo docker start ningx`    

**Test de notre intranet**    
Pour vérifier notre intranet on doit se connecter par le VPS et installer un moteur de recherche qui sera elinks car par notre moteur de recherche(google, mozilla, safari,...) ça ne marche pas.    
* On installe elinks    
`sudo apt-get install elinks`     
* On le démarre    
`sudo elinks`   
     
 
Et depuis la on peut accéder à notre intranet en tapant juste intranet.fiedorczuk.ephec-ti.be ainsi que les 2 autres comme b2b et le site statique.



