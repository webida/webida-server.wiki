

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

