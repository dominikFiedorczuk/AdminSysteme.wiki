La mission 0 consiste en création d'une clé SSH pour ne plus se connecter en root.

Première étape est de se connecter en root et d'ajouter un user ainsi que son mot de passe:    
`adduser [nom de user]`
`passwd [nom de user]`

On crée une clé ssh:     
`ssh-keygen -t rsa -b 4096 -f ./id_rsa`

La clé est de type RSA code sur 4096 bits

On crée un repértoire .ssh et authorized_keys dans la racine du vps ainsi que .ssh dans le ~ qui est notre compte qu'on à crée récemment et on ajoute un vi athorized_keys
On move les clés generés dans le .ssh/authorized_keys.
On concatène la clé publique vers le ~/.ssh/athorized_keys.
Les commandes sont les suivantes pour la racine:     
`mv id_rsa.pub .ssh/authorized_keys`     
`mv id_rsa .ssh/authorized_keys`


Après pour le ~:     
`cat id_rsa.pub > ~/.ssh/authorized_keys`

Après on copie le contenu de la clé privé dans un fichier texte et on génère une clé via puTTY gen et on l'ajoute au compte avec lequel on se connecte.    
Si tout marche correctement et qu'on sait se connecter via la clé ssh avec le root et notre compte, on ajoute les droits de root à notre compte pour la question de sécurité.
Après on désactive la connection en root dans le root pour cela il faut aller dans:     
`/etc/ssh/sshd_config`    
Après on change le    
`PermitRootLogin` en no
    
Après on reset le service ssh avec notre compte principal.
Sous centos    
`sudo systemctl restart service.ssh`

Voilà maintenant on peut se connecter avec notre user qu'on a crée avec une clé ssh avec les droits de root et on ne peut plus se connecter sur le compte de root.