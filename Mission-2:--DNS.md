J'ai choisi le BIND comme serveur dns car nous l'avons déjà utilisé au part avant. On peut avoir beaucoup de documentation sur ceci ainsi qu'on peut gérer de l'IPV6.

**Récuperer l'image BIND**     

`sudo docker pull sameersbn/bind:latest`   
 
**On le demarre**    

`sudo docker run --name=bind -d --restart=always --publish 53:53/tcp --publish 53:53/udp --env='WEBMIN_ENABLED=false' -v /home/wisienka/bind/:/data sameersbn/bind:latest`    

Le nom du conteneur sera bind.    
Le démon va essayer de démarrer indéfiniment.    
J'ouvre le port 53 pour le tcp et udp.    
Je désactive la configuration via l'interface WebAdmin.     
J'indique le chemin du volume data dans mon dossier /home/wisienka/bind.    
  
**Accès au conteneur**     

`sudo docker exec -it bind bash`     
 
**Déclaration des zones**     

J'édite le fichier named.conf.local qui se trouve dans etc/bind dans le conteneur.     

J'ajoute la zone qui assure la résolution de mon domaine qui va traduire le nom en adresse ip:    
`zone "fiedorczuk.ephec-ti.be."{ 
type master; 
file "/etc/bind/zones/db.fiedorczuk.ephec-ti.be"; 
};`     

Je modifie le fichier named.conf.options qui se trouve dans etc/bind    

J'utilise le DNS de google pour accès à internet et j'ajoute listen-on qui va dire qu'on utilisera comme DNS interne à la société dans le fichier named.conf.options:     
`options { 
directory "/var/cache/bind"; 
forwarders { 
8.8.8.8; 
8.8.4.4; 
}; 

dnssec-validation auto; 

auth-nxdomain no; 
listen-on {any;}; 
listen-on-v6 {any;}; 
};`    

**Création du fichier de zone**    

On crée un répertoire dans etc/bind qui s'appellera zones ensuite on crée un fichier db.fiedorczuk.ephec-ti.be qui va contenir ceci:    

`$TTL 86400
$ORIGIN fiedorczuk.ephec-ti.be.
@ IN SOA        ns1.fiedorczuk.ephec-ti.be. root.fiedorczuk.ephec-ti.be. (
2018042501      ; Serial
21600   ; Refresh
3600    ; Retry
604800  ; Expire
86400 ; Minimum TTL
)
@ IN NS ns1.fiedorczuk.ephec-ti.be.
@ IN MX 10 mail

ns1 IN A 51.75.17.191
mail IN A 51.75.17.191
siteWeb IN A 51.75.17.191

www IN CNAME siteWeb
intranet IN CNAME siteWeb
b2b IN CNAME siteWeb

smtp IN CNAME mail
pop3 IN CNAME mail
imap IN CNAME mail`    

TTL est la durée de l'enregistrement.     
ORIGIN le nom de domaine.    

SOA:     
root.fiedorczuk.ephec-ti.be est le email root de l'administrateur du domaine.    
NS est le nom des serveurs gérant le domaine.    

CNAME sont les alias renvoyant le nom à droite vers le serveur écrit à gauche.    
  
**Test de la configuration du bind**     

On test le named.conf:     
`named-checkconf /etc/bind/named.conf`    

On test les fichiers de zone:     
`named-checkzone wt6.ephec-ti.be db.wt6.ephec-ti.be`    

On redémarre le bind.    

On peut tester le DNS en ligne grâce à MxToolBox     
