Bips are ephemeral endpoints which consume or emit messages to be transformed or relayed across many different services over a [graph](http://en.wikipedia.org/wiki/Directed_graph) based <a href="http://en.wikipedia.org/wiki/Pipeline_(software)">pipeline</a> called a (message) hub. They act as a thin layer between the outside world and channels enabled on an account, and orchestrate the interactions between different component services.

A quick at-a-glance API resource spec for 'bips' can be found on the [bipio website](https://bip.io/docs/resource/rest/bip).  In this wiki, we go a little deeper.

![Sample Hub](https://photos-2.dropbox.com/t/0/AABkHRT9RncSn2TP7a1n88jxbWkHu4aBoYmM4LxUllHx0g/12/95203336/png/1024x768/3/1385240400/0/2/bipio_hub_sample_docs.png/jztjTPchgVNB8_PfrQ2J0hdDKHy5lgOWY6RmeXUcMIE)


## Useful why? 

There are many reasons to use an ephemeral graph system, but here's a few highlights

- message delivery implementation, such as transform and fanout can be refactored trivially without changing anything on the client, as vertices can be swapped in-place dynamically.

- vertices in the graphs have no other system concerns but the 'one thing they do well', given knowledge of immediately adjacent edges they have everything they need to scale horizontally and vertically.

- graph structures, coupled with a general [pipe and filter](http://en.wikipedia.org/wiki/Pipeline_(software) pattern are perfect for modeling simple or complex workflows because, as described individual components can be hoisted out and replaced with an alternative.  For example, say you have a workflow that includes cloud based file storage, you can ideally just pull that out and replace it with another service or push to multiple stores simultaneously by simply adding or removing edges.

- once a bip expires or is otherwised removed, replays are impossible.  On expiry, bips disappear forever, this means temporal endpoints cannot be discovered or interrogated. for example : `/bip/http/abc123` may do abc, or 123, or xyz. Nothing about the endpoint is of semantic value.


## 3 Flavors

There's a few different types of bip which you can use to perform work which have been selected to address some common use cases.  They are SMTP (Email), HTTP (Web Hooks) and Triggers (Event Emitters) and indicate which protocol a bip should listen on or which event to fire.  When configuring a bip, the `type` and `config` parameters will indicate the type.

**smtp** is an inbound SMTP endpoint (email address/alias) which acts as any other email address but is 1-way only.  smtp bips accept email and then distribute that message including any attachments across their delivery graph (hub).

**http** is a web hook which can accept GET/POST requests and push whatever messages it receives across the hub.  PUT/DELETE is not supported.

Files can be posted to http bips like any regular http endpoint and they can also honor HTTP Basic Authentication using either your API key or a custom username/password pair for the endpoint (highly recommended).

    curl --form "file=@somefile.jpg" http://username:password@development.local:5000/bip/http/simple_proxy?title=hi there

**trigger** just sits there passively and has no public facing endpoint.  Triggers are bound to a certain class of Channel/component called an emitter, and they fire periodically to poll for changes or new messages from whichever channel they're bound to.

## Attributes

**name** (string, optional) is the unique name which becomes part of the Email, Webook or Trigger endpoint you create.  `name` should be an [RFC821](http://tools.ietf.org/html/rfc821) parsable email address.  Where a name has not been supplied, the system will create a unique short name automatically in its place.

**domain_id** (UUID, optional) Because bips are named enpoints, they can be attached (softly) to specific domains and namespaced to an app or subdomian.  `domain_id` is the id pointer to the domains resource, the bip should listen on.  If `domain_id` is not supplied on bip creation, the default `account_option`.`bip_domain_id` will be applied.

**note** (text, optional) any extra notes you want to attach to this bip can be put here.

**end_life** (object, optional) is a simple expiry structure which indicates at what time, or after how many impressions, this bip should expire.  eg:

    {
      time : '+1d',
      imp : 10
    }

Where `time` is any datejs parsable time or UTC timestamp.  When expiries are saved in a parsable string format, they are automatically converted to UTC. `imp` is an integer which defines the upper limit of impressions for this bip.  When either of these conditions are true, the bip expires based on your default account option setting - ie: it either pauses or deletes.  `end_life` is only enforced if either `time` or `imp` are present.  If they're skipped on POST and you have an `account_option` with a default `end_life` structure, that setting will apply.  To completely skip expiry, set `end_life` and `time` to `0`.

**paused** (boolean, optional) Paused bips are still present in the system but do not actively respond to requests, or in the case of Triggers, do not poll for content or emit events.

**binder**

**icon** (string, optional) Sometimes you can have so many bips that its hard to tell looking at them what they do or where they're from.  You can add an optional icon image to a bip for rendering to make them easier to identify.  If a bip has been created with a HTTP REFERER header, and that referer domain has a favicon.ico, `icon` Bipio will automatically slurp up that icon and inject it into config so you don't have to worry.

**type**

**config**

**hub** (object, optional) The hub is the most complex part of a bip, it does all the work.  Hub is a graph structure where each vertex is a channel, and every edge defines a data transform to have the `export` (output) from one service as the `import` (input) to the next adjacent one.



## Neat Features

Bips have some inbuilt characteristics that make them really fun to work with besides simple time or impressions based expiry.  They're like bastions infront of your protected 'channel' ecosystem and can not only accept messages for processing, but serve your protected content as well, to clients you explicitly authorize.  If it sounds complicated, it isn't.  Here's a sample POST to serve a private RSS container to anyone connecting on the endpoint /bip/http/give_me :

Assmuming this channel has already been set up and seeded with data you want to share!
```
POST /rest/channel

{
  action: "syndication.feed"
  name: "Fine Art NYC"
}

RESPONSE

{
  "id": "41dcc867-bf4a-4e7e-a9a7-cbb6278b0472",
  "name": "Fine Art NYC",
  "action": "syndication.feed",
  "config": {},
  "note": "",
  "created": "1383814120707",
  "_repr": "Create A Feed",
  "_href": "http://localhost:5000/rest/channel/41dcc867-bf4a-4e7e-a9a7-cbb6278b0472",
  "_renderers": {
    "rss": {
      "description": "RSS 2.0",
      "description_long": "Serves stored items as an RSS 2.0 Feed",
      "contentType": "text/xml",
      "_href": "http://admin.localhost/rpc/render/channel/41dcc867-bf4a-4e7e-a9a7-cbb6278b0472/rss"
    },
    "json": {
      "description": "JSON",
      "description_long": "Serves stored items as JSON",
      "contentType": "application/json",
      "_href": "http://admin.localhost/rpc/render/channel/41dcc867-bf4a-4e7e-a9a7-cbb6278b0472/json"
    }
  }
}

```

```
POST /rest/bip

{
 name : "give_me",
 type : "http",
 config : {
   renderer : {
     renderer : "rss",
     channel_id : "41dcc867-bf4a-4e7e-a9a7-cbb6278b0472"
   }
 }
}

RESPONSE 
{
  id: "e5052cdb-afac-48ad-9206-91b8a4c779ce",
  name: "give_me",
  domain_id: "5129117f-ed18-9949-7bb1-0000046dacc2",
  type: "http",
  config: {
    renderer : {
     renderer : "rss",
     channel_id : "41dcc867-bf4a-4e7e-a9a7-cbb6278b0472"
   }
  },
  "hub": {
    "source": {
      "edges": [ ]
    }
  },
  "note": "",
  "end_life": {
    "imp": 0,
    "time": 0
  },
  "paused": false,
  "icon": "",
  "created": "1383814366953",
  "_repr": "http://admin.localhost/bip/http/give_me",
  "_href": "http://localhost:5000/rest/bip/e5052cdb-afac-48ad-9206-91b8a4c779ce"
}
```