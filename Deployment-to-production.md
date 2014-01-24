## On server

```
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
```

## On local pc

Override default settings in custom.yml with correct values
```
cap deploy:setup
cap deploy:update
cap deploy:start
```

## On server again

```
cd /var/www/howitzer_stat/shared
mkdir config
touch ./config/custom.yml
```
Put correct path_to_source in the file
