## On Server

```
$ sudo adduser -m deployer  
$ sudo passwd deployer  
$ sudo visudo
// put next line to the end of file: deployer ALL=(ALL) NOPASSWD: ALL  
$ su deployer  
$ mkdir ~/.ssh  
$ touch ~/.ssh/authorized_keys2  
$ chmod -R 0700 ~/.ssh  
// copy your public key and paste it into the authorized_keys2 file  
$ service sshd start 
$ sudo mkdir /var/www/howitzer_stat  
$ sudo chown deployer:apache /var/www/howitzer_stat
```

## On Local PC

1. Clone a project and install gems:
  ```  git clone git@github.com:romikoops/howitzer_stat.git
       bundle install
  ```
2. Override the default settings in the custom.yml with the correct values, e.g.:
  ```
     path_to_source: /home/deployer/howitzer_project
     domain: strongqa.com
     port: 8080
  ```
3. Execute commands from the howitzer_stat folder.
  ```
  cap deploy:setup
  cap deploy:update
  cap deploy:start
  ```