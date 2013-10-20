Basic graph setups.  Response packet examples just contain id+representation for brevity.

### Email Repeater

Create a SMTP Forwarder Channel :
```
POST /rest/channel
{
 action : "email.smtp_forward",
 name : "Helo FuBa"
 config : {
   rcpt_to : "foo@bar.net"
 }
}

RESPONSE
{
 id : "email channel id"
}
```

Create a SMTP bip with a source edge pointing to "Helo FuBa" :
```
POST /rest/bip
{
 type : "smtp",
 hub : {
   "source" : {
      edges : [ "email channel id" ]
   }
 }
}

RESPONSE
{
 name : "lcasKQosWire22" // auto generated
 _repr : "lcasKQosWire22@yourdomain.net"
}
```

### Email Repeater with Template

Create a SMTP Forwarder Channel :
```
POST /rest/channel
{
 action : "email.smtp_forward",
 name : "Helo FuBa"
 config : {
   "rcpt_to" : "foo@bar.net"
 }
}

RESPONSE
{
 id : "email channel id"
}
```

Create a Template Channel
```
POST /rest/channel
{
 action : "template.text_template",
 name : "Generic Wrapper"
 config : {
 }
}

RESPONSE
{
 id : "template channel id"
}
```

Create a SMTP  bip with a source edge pointing to My Template, who has an edge to "Helo FuBa"
```
POST /rest/bip
{
 type : "smtp",
 hub: {
  source: {
   transforms: {
    "template channel id": {
     "message": "Here's a template wrapper for the email, which says : '[%source#body_text%]'"
    }
   },
   "edges": [ "template channel id" ]
  },
  "template channel id": {
    "transforms": {
      "email channel id": {
        "body_html": "[%template channel id#message%]",
        "subject": "[%source#subject%]"
      }
    },
    "edges": [ "email channel id" ]
  }
 }
}

RESPONSE
{
 name : "lcasKQosWire22" // auto generated
 _repr : "lcasKQosWire22@yourdomain.net"
}
```

### Email to RSS

Create a RSS Feed Channel :
```
POST /rest/channel
{
 action : "syndication.feed",
 name : "Email > RSS Feed"
 config : {
 }
}

RESPONSE
{
 id : "rss channel id"
}
```

Create a SMTP  bip with a source edge pointing to RSS Feed
```
POST /rest/bip
{
 type : "smtp",
 hub: {
  source: {
    transforms: {
      "rss channel id": {
        description: "[%source#body_html%]",
        title: "[%source#subject%]"
      }
    },
    edges: [ "rss channel id" ]
  }
}
}

RESPONSE
{
 name : "lcasKQosWire22" // auto generated
 _repr : "lcasKQosWire22@yourdomain.net"
}
```

### Web Hook templated body to Facebook and Twitter

Create a Template Channel
```
POST /rest/channel
{
 action : "template.text_template",
 name : "Generic Wrapper"
 config : {
 }
}

RESPONSE
{
 id : "template channel id"
}
```

Create a Facebook Wall Post Channel
```
POST /rest/channel
{
 action : "facebook.post_timeline_mine",
 name : "Post To My Timeline"
 config : {
 }
}

RESPONSE
{
 id : "facebook channel id"
}
```

Create a Twitter Status Update
```
POST /rest/channel
{
 action : "twitter.status_update",
 name : "Twitter Status Update"
 config : {
 }
}

RESPONSE
{
 id : "twitter channel id"
}
```

Create a HTTP bip with a source edge pointing to Templater, with 2 edges pointing to Facebook + Twitter
```
POST /rest/bip
{
 type : "http",
  "hub": {
    "template channel id": {
      "transforms": {
        "facebook channel id": {
          "message": "[%template channel id#message%]"
        },
        "twitter channel id": {
          "status": "[%template channel id#message%]"
        }
      },
      "edges": [
        "twitter channel id",
        "facebook channel id"
      ]
    },
    "source": {
      "transforms": {
        "template channel id": {
          "message": "New Status  [%source#title%]"
        }
      },
      "edges": [
        "template channel id"
      ]
    }
  }
}

RESPONSE
{
 name : "J6J5IVA" // auto generated
 _repr : "http://localhost/bip/http/J6J5IVA"
}
```
you can then fanout a message by calling http://localhost/bip/http/J6J5IVA?title=hi there!









