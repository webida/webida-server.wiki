

default-conf.js

    systemApps: [
        {
            id: 'webida-client',
            oAuthClientId: 'CLIENT_TO_BE_SET',
            oAuthClientSecret: 'CLIENT_SECRET_TO_BE_SET',
            redirectUrl: '/auth.html',
            domain: 'ide',
            appType: 'html',
            name: 'Webida IDE',
            desc: 'Webida client application for Editing',
            status: 'running'
        },
        {
            id: 'app-dashboard',
            oAuthClientId: 'DASHBOARD_CLIENT_ID',
            oAuthClientSecret: 'DASHBOARD_CLIENT_SECRET',
            redirectUrl: '/pages/auth.html',
            domain: '',
            appType: 'html',
            name: 'Webida Dashboard',
            desc: 'Webida client application for management information',
            status: 'running'
        }
    ],

If you want, you can add your own system application like below:

conf.js

    systemApps: [
        ...,
        {
            id: 'app-your-own',
            oAuthClientId: 'YOUR_APP_CLIENT_TO_BE_SET',
            oAuthClientSecret: 'YOUR_APP_CLIENT_SECRET_TO_BE_SET',
            redirectUrl: '/auth.html',  // redirect path relative with your app root directory. It should start with slash("/").
            domain: 'myapp',
            appType: 'html',
            name: 'My app',
            desc: 'This is my app',
            status: 'running'
        }
    ],

And run this command.

    $ update-system-apps.sh

Above command will get submodules from git repository and, run "npm install" & "npm update" command to update submodules of system application.
Then you can access app-your-own by url(http(s)://myapp.webida.mine/). If you use `path` deploy option, the url will be (http(s)://webida.mine:5001/-/myapp/).

 
### Setup Linux Container and File System

#### Configure Linux Container path
There is a section(lxc) for linux container in server config file.
Each attributes in lxc section means as follow :
* useLxc - whether lxc will be used
* confPath - config file path that used when lxc running
* rootfsPath - specified container image path.
* containerNamePrefix - reversed
* userid - userid used in Linux container

Please refer to lxc section in following sample.

    services: {
    ....
    ....
    fs : {
        serviceType: 'fs',
        fsPath: process.env.WEBIDA_FS_PATH || path.normalize(__dirname + '/../fs/fs'),

        fsAliasUrlPrefix: '/webida/alias',
        /*
         * Module name for handling lowlevel linux fs.
         * The modules are located in lib/linuxfs directory.
         * Currently two filesystems are implemented.
         * 'default': Use basic linux fs. Any POSIX fs can be used. This does not support quota.
         * 'btrfs': Use Btrfs. This supports quota.
         */
        linuxfs: 'default',
        /*
        * Settings for using LXC(Linux Containers)
        */
        lxc: {
            useLxc: true,
            confPath: path.normalize(__dirname + '/../fs/lxc/webida/webida.conf'),
            rootfsPath: path.normalize(__dirname + '/../fs/lxc/webida/rootfs'),
            containerNamePrefix: 'webida',
            userid: 'webida'
        },

#### Setup the lxc directory that used in Linux Container
Create or Download rootfs file and move it to `rootfsPath` pre-configured.
If you don't have webida rootfs file, you can create one by reference to [LXC Guide](./lxc-guide.md).

#### Choosing file system type
You can choose the file system used by our file system server. The default file system doesn't support quota for each user's file system size.
On the above code block, you can specify file system type at "services.fs.linuxfs" section.
Currently, three file Systems are implemented.

* default: Use basic linux fs. Any POSIX fs can be used. This does not support quota.
* btrfs: Use Btrfs. This supports quota.
* XFS: Use XFS. This supports quota.

If you want to use QUOTA, then you can choose XFS file system that's what we recommended.
Each modules of file system's implementation are located in src/server/fs/lib/linuxfs directory.

If you select XFS, then you should prepare XFS file system and also modify configuration file(<source dir>/src/server/conf/default-conf.js).
Refer to [XFS Guide](./xfs-guide.md) document.

#### File System Path
Before using XFS file system, that should be mounted to your local file system as XFS. This can be specified in services.fsPath section in above code block.
How to mount XFS file system described at prerequisites.

Create file system folder which is used each user's file system.

    $ cd src/server/fs
    $ mkdir fs

This path also specified as "fsPath" variable in default-conf.js

### Setup Reverse Proxy
If you'd like to use reverse proxy for servers, modifying configurations is the only thing you should do before installation.

conf/default-conf.js

    ...
    var useReverseProxy = true;
    ...
    units: [ 'auth0', 'fs0', 'ntf0', 'conn0', 'buildjm0', 'build0', 'app0', 'proxy0' ],
    ...

Then the default applications is automatically going to see the proxy server.
If you have already installed webida-server, you should uninstall first. Check this [section](#Uninstallation).


