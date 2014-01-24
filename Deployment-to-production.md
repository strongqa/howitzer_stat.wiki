$ sudo adduser -m deployer  
$ sudo passwd deployer  
$ sudo visudo deployer ALL=(ALL) NOPASSWD: ALL  
$ su deployer  
$ mkdir ~/.ssh  
$ touch ~/.ssh/authorized_keys2  
$ chmod -R 0700 ~/.ssh  
// copy your public key and paste it into the authorized_keys2 file  
$ service sshd start 
$ sudo mkdir /var/www/howitzer_stat  
$ sudo chown deployer:apache /var/www/howitzer_stat