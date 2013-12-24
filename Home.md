# Getting Started

Assuming you've gone through the Insallation section of [the readme](https://github.com/bipio-server/bipio/blob/master/README.md), have the server running and know what Bipio _is_, nows a good time to come to terms with the general architecture of Bipio and some if its main concepts.  Don't worry, you'll soon be on your way to creating useful graphs!

## Contents

* [API](https://github.com/bipio-server/bipio/wiki#api)
 * [Authentication](https://github.com/bipio-server/bipio/wiki#authentication)
 * [REST Endpoints](https://github.com/bipio-server/bipio/wiki#rest)
 * [RPC Endpoints](https://github.com/bipio-server/bipio/wiki#rpc)

## Useful why? 

There are many reasons to use an ephemeral graph system, but here's a few highlights

- message delivery implementation, such as transform and fanout can be refactored trivially without changing anything on the client, as vertices can be swapped in-place dynamically.

- vertices in the graphs have no other system concerns but the 'one thing they do well', given knowledge of immediately adjacent edges they have everything they need to scale horizontally and vertically.

- graph structures, coupled with a general [pipe and filter](http://en.wikipedia.org/wiki/Pipeline_(software) pattern are perfect for modeling simple or complex workflows because, as described, individual components can be hoisted out and replaced quite easily.  For example, say you have a workflow that includes cloud based file storage, you can ideally just pull that out and replace it with another service or push to multiple stores simultaneously by simply adding or removing edges.  Even as part of your own application logic.

- once a bip expires or is otherwised removed, replays are impossible.  On expiry, bips disappear forever, this means temporal endpoints cannot be discovered or interrogated. for example : `/bip/http/abc123` may do abc, or 123, or xyz, and it may or may not exist. Similarly nothing about the endpoint needs to have a name with any semantic value because even the underlying delivery strategy for a single endpoint may be constantly changing.

## API

HTTP Endpoints have been namespaced as RESTful resources, and RPC's with `/rest` and `/rpc` respectively. [JSONP](http://en.wikipedia.org/wiki/JSONP) is supported with a `callback=your_function` GET parameter.

### Authentication

The BipIO HTTP API uses [HTTP Basic Authentication](http://en.wikipedia.org/wiki/Basic_access_authentication) where username is the account username, and password is a generated API token.  

`curl http://admin:4a4b27ec88763a3c371916d2e23a2000@bipio.local:5000/rest/bip/637658bb-eb15-4d59-9e0e-abb39021e40e`

When you set up BipIO for the first time, take note of the generated token for your primary account.  If a token has been misplaced, run `tools/token_regen.js {account uuid}` to regenerate a token for the target account uuid.

### REST

  [REST Resources](http://en.wikipedia.org/wiki/Representational_state_transfer) honor GET/POST/PUT/DELETE.  

* [`/rest/account_option/:id?`](https://github.com/bipio-server/bipio/wiki/Account-Options) POST/DELETE is not supported for `account_option`.
* [`/rest/bip/:id?`](https://github.com/bipio-server/bipio/wiki/Bips)
* [`/rest/channel/:id?`](https://github.com/bipio-server/bipio/wiki/Pods-and-Channels)
* [`/rest/domain/:id?`](https://github.com/bipio-server/bipio/wiki/Domains)

#### Collections

Where `id` has been omitted, GET will return a list collection.  Lists accept `page`, `page_size`, `order_by` GET parameters.

```
GET /rest/domain?page=1&page_size=10&order_by=recent

{
  "page": 1,
  "page_size": 10,
  "num_pages": 1,
  "order_by": "recent",
  "total": 2,
  "data": [
    {
      "id": "664616d3-5caf-ab09-b398-000012b5e920",
      "name": "docuser.bip.io",
      "_repr": "docuser.bip.io",
      "_href": "https://api.bip.io/rest/domain/664616d3-5caf-ab09-b398-000012b5e920"
    },
    {
      "id": "61bea7bc-37dd-3368-9b36-00006fa6319e",
      "name": "mydomain.com",
      "_repr": "mydomain.com",
      "_href": "https://api.bip.io/rest/domain/61bea7bc-37dd-3368-9b36-00006fa6319e"
    }
  ]
}
```

### RPC 

[RPC's](http://en.wikipedia.org/wiki/Remote_procedure_call) provide certain behaviors and helpers for performing work, negotiating authentication or generating content.

* [`/rpc/describe/:model/:submodel`](https://github.com/bipio-server/bipio/wiki/Describing-Models)
* [`/rpc/render/channel/:channel_id/:renderer`](https://github.com/bipio-server/bipio/wiki/Pods-and-Channels#channel-renderers)
* [`/rpc/oauth/:pod_name/:auth_method`](https://github.com/bipio-server/bipio/wiki/Pods-and-Channels#oauth)
* [`/rpc/issuer_token/:pod_name/:auth_method`](https://github.com/bipio-server/bipio/wiki/Pods-and-Channels#issuer-tokens)
* [`/rpc/get_referer_hint`](https://github.com/bipio-server/bipio/wiki/RPC-Get-Referer-Hint)
* [`/rpc/create_from_referer`](https://github.com/bipio-server/bipio/wiki/RPC-Create-From-Referer)
* `/rpc/get_transform_hint`
* `/rpc/share`
* `/rpc/share/list`
* `/rpc/unshare`
* `/rpc/set_default`
* [`/rpc/domain/confirm`](https://github.com/bipio-server/bipio/wiki/Domains#rpc--domain-confirm)

## Architecture

Bipio is a light weight [RESTful](http://en.wikipedia.org/wiki/Representational_state_transfer) [JSON](http://www.json.org/) [API](http://en.wikipedia.org/wiki/Representational_state_transfer#RESTful_web_APIs) which sits ontop of [ExpressJS](http://expressjs.com) for managing the creation of message transformation pipelines and related message distribution.  The API is namespaced like so

* api - `/rest/{resource}` for GET/POST/PUT/DELETE of `bip`, `channel`, `domain`, `account_option` Restful resources
* api - `/rpc/{rpc name}` for invoking helper RPC's, like `create_from_referer`, `describe`, `domain_confirm` or `get_referer_hint` amongst others
* user domain - `/bip/http/{bip name}`

These resources use HTTP Basic Authentication, to provide a basic auth wrapper for interacting with the system.  API resources expect an account username and API Token to authenticate.  Domain level Bips (http bips) can use Username/Token pair, custom username/password or no authentication at all.  By itself, Bipio does not provide SSL termination or any load balancing beyond [node-cluster](http://nodejs.org/api/cluster.html) and this should be delegated to a forward proxy such as NginX, Apache or HAProxy.

It uses MongoDB for data persistence (some Channel's persist directly to disk also), and RabbitMQ for managing message queuing, delivery and [parallelization](http://en.wikipedia.org/wiki/Automatic_parallelization).  

The overall architecture is fairly basic, ends up looking like so :

<pre>+----------------------+--&gt;+--------------------+--&gt;+---------------------+
|  Proxy               |   |  BipIO API Cluster |   |   RabbitMQ          |
+----------------------+&lt;--+---------|----------+&lt;--+---------------------+
                           +--------\ /---------+
                           |      MongoDB       |
                           +--------------------+</pre>

### So how does it work?

When you define a bip, you are defining the characteristics of a named graph.  SMTP and HTTP bip payloads are normalized for each respective protocol, and trigger content is normalized from the channel that is invoked.  SMTP/HTTP bips are 'on-demand' and they fire whenever a new message is received.  Triggers are fired whenever the periodic scheduler requests it.

Each edge in the graph is processed in the following way :

message received > exports unpacked > discover next edge > send to rabbit > received by queue > transforms applied > channel invoked










