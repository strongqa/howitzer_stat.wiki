### Source settings

* **path_to_source** - full path to folder with howitzer project
* **link_to_web_repository** - link to web folder with howitzer project
* **web_repository** - web repository, for instance _github_

### Capistrano settings

* **application** - name of application during deployment, by default _howitzer_stat_
* **domain** - domain for REST service
* **user** - user for deployment, by default **deployer**
* **deploy_to** - destination directory for deployment, be default _/var/www/${application}_

### Unicorn settings

* **worker_processes** - count of unicorn processes, by default _2_
* **port** - port of REST web service, by default _80_