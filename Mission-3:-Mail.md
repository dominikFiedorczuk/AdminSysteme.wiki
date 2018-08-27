**Image docker et les outils nécessaires**    
* Image docker:    

`docker pull tvial/docker-mailserver:latest`    

* Installation des outlis au niveau de ~:     

`sudo curl -o setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh; sudo chmod a+x ./setup.sh`    

`sudo curl -o docker-compose.yml https://raw.githubusercontent.com/tomav/docker-mailserver/master/docker-compose.yml.dist`    

`sudo curl -o .env https://raw.githubusercontent.com/tomav/docker-mailserver/master/.env.dist `    

**Modification de docker-compose.yml**    
On modifie les lignes suivantes et on laisse le reste tel quel:     

`hostname: mail`    

`domainname: fierdorczuk.ephec-ti.be`    

`container_name: mail`    

**Installation de docker compose**     
* Installation:   

`sudo curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose`   
 
* Droit d'execution sur le binary:     

`sudo chmod +x /usr/local/bin/docker-compose`    

**Création de mail**     

`sudo ./setup.sh email add [nom d'utilisateur]@mondomain.extension`    
Ensuite on met le mot de passe qu'on souhaite.    

**Création de clé dkim ainsi que le déplacement dans le dns**    

* Création de clé dkim:    

`sudo ./setup.sh config dkim`    

* Déplacement dans le fichier config/opendkim/keys/fiedorczuk.ephec-ti.be    
* Ouvrir le fichier mail.txt et tout copier    
* Accéder à son DNS et aller dans son ficher de zone     
* Modifier le numéro de serial.     
* Coller tout le contenu qui a été copié du fichier mail.txt    
* On test le fichier de zone vu dans la partie DNS
* On redémarre le BIND pour que la config soit appliqué    

**Démarrage de container mail**    
`sudo docker-compose up -d mail`    

J'ai eu un problème pour le démarrage car il y avait déjà quelque chose qui utilisait le port 25.    

Pour régler le problème on tape la commande suivante:     
`sudo netstat -plnt | grep ':25'`    

Puis on utilise la commande pour arrêter:    
`sudo kill [puis le nom du truc qui écoute sur le port 25]`    

Les ports utilisés sont:    
* 25 qui reçoit le mail d'autres serveurs mail
* 587 TLS du client mail
* 143 démarre le TLS IMAP client
* 993 TLS/SSL IMAP du client

