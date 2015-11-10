## Run Webida Server

#### Running in single process
You can simply run all servers with following command.

    $ cd /home/weibida/webida-server/src/server 
    $ sudo -u webida node unit-manager.js

unit-manager.js loads configuration file and run all server instance which specified in the configuration file.
In other words, all server runs in single process. and you can see all server's log in single log file, nimbus.log 

#### Running in multiple processes 

If you want to run each server as different process, you can specify the server instance name as "svc" when you run server as follow.

    $ sudo -u webida node unit-manager.js svc=auth0

"auth0" is instance name of service that specified in conf.js in src/server/conf directory. We recommendd you not change the name of each service instances. 

#### Error with sqlite3 module running unit-maniger

```
Error: Cannot find module '/home/webida/webida-server/src/server/node_modules/connect-sqlite3/node_modules/sqlite3/lib/binding/node-v46-linux-x64/node_sqlite3.node'
    at Function.Module._resolveFilename (module.js:337:15)
    at Function.Module._load (module.js:287:25)
    at Module.require (module.js:366:17)
    at require (module.js:385:17)
    at Object.<anonymous> (/home/webida/webida-server/src/server/node_modules/connect-sqlite3/node_modules/sqlite3/lib/sqlite3.js:4:15)
    at Module._compile (module.js:435:26)
    at Object.Module._extensions..js (module.js:442:10)
    at Module.load (module.js:356:32)
    at Function.Module._load (module.js:311:12)
    at Module.require (module.js:366:17)
    at require (module.js:385:17)
```
If your server fails to start with the error above, it means that node cannot find sqlite3 module for the connect-sqlite3 module is not corretlcy installed via npm. See [[Installation]] to install sqlite3 module manually. 

#### Adding upstart configurations  

As a sane operator, you may want to run/stop webida server after/before booting/shutting-down your system & want to respawn server process(es) on accidental crash. There are some sample upstart configuration files to install, in src/system-configs/upstart-configs/ 

To run the webida server in single, all-in-one process, edit webida.conf & copy it to /etc/init. For service-per-process mode, edit & copy files in src/system-configs/upstart-configs/units (You can't install both of them in a same host). Be sure to have right configuration, enabled reverse proxy & proxy unit in webdia server configuration file. 

Finally, as for other upstart jobs, you should run initctl to apply new configuration scripts. 
```
$ sudo /sbin/initctl reload-configuration
```

