## native

Server Config : 
```
"auth" : {
  "type" : "native"
}
```

## ldap

```
"auth": {
        "type": "ldap",
        "config": {
            "server": {
                "url": "ldap://ldap.example.org"
            },
            "base": "dc=example,dc=org",
            "search": {
                "filter": "(uid={{username}})",
                "scope": "sub"
            },
            "auto_sync": {
                "mail_field": "mail"
            }
        }
    }
```

## http_basic

```
"auth": {
        "type": "http_basic",
        "config": {
            "url": "http://auth.example.org/login",
            "auto_sync": {
                "mail_field": "none"
            }
        }
    }
```
