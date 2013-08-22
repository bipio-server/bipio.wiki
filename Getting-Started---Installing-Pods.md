

    $ npm install bip-pod-email
    bip-pod-email@0.0.3 node_modules/bip-pod-email
    ├── pkginfo@0.2.3
    ├── ejs@0.7.1
    └── nodemailer@0.5.2 (simplesmtp@0.3.8, mailcomposer@0.2.1)


    $ ./tools/pod-install.js -a email
    Wrote to config/default.json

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