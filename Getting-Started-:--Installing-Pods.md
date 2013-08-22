Generally the pattern for installing a pod is to manually request it via npm from the bipio server root, like so :

    $ npm install bip-pod-email
    bip-pod-email@0.0.3 node_modules/bip-pod-email
    ├── pkginfo@0.2.3
    ├── ejs@0.7.1
    └── nodemailer@0.5.2 (simplesmtp@0.3.8, mailcomposer@0.2.1)

Once installed, enable it!

    $ ./tools/pod-install.js -a email
    Wrote to config/default.json

The initial install of a pod will populate your environment config file with a sparse 'default' configuration.  Check in the 'pods' container and configure where necessary before restarting the server.

    $ cat config/default.json
    .....
    "pods": {
        "email": {
            "mailer": {
                "host": "localhost",
                "port": 25
            }
        }
    }