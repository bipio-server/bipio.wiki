# Getting Started

Assuming you've gone through the Insallation section of [the readme](https://github.com/bipio-server/bipio/blob/master/README.md), have the server running and know what Bipio _is_, nows a good time to come to terms with the general architecture of Bipio and some if its main concepts.  Don't worry, you'll soon be on your way to creating useful graphs!


## Useful why? 

There are many reasons to use an ephemeral graph system, but here's a few highlights

- message delivery implementation, such as transform and fanout can be refactored trivially without changing anything on the client, as vertices can be swapped in-place dynamically.

- vertices in the graphs have no other system concerns but the 'one thing they do well', given knowledge of immediately adjacent edges they have everything they need to scale horizontally and vertically.

- graph structures, coupled with a general [pipe and filter](http://en.wikipedia.org/wiki/Pipeline_(software) pattern are perfect for modeling simple or complex workflows because, as described, individual components can be hoisted out and replaced quite easily.  For example, say you have a workflow that includes cloud based file storage, you can ideally just pull that out and replace it with another service or push to multiple stores simultaneously by simply adding or removing edges.  Even as part of your own application logic.

- once a bip expires or is otherwised removed, replays are impossible.  On expiry, bips disappear forever, this means temporal endpoints cannot be discovered or interrogated. for example : `/bip/http/abc123` may do abc, or 123, or xyz, and it may or may not exist. Similarly nothing about the endpoint needs to have a name with any semantic value because even the underlying delivery strategy for a single endpoint may be constantly changing.

## Authentication

## API

* `/rest/bip`
* `/rest/channel`
* `/rest/account_auth`
* `/rest/domain`
* `/rpc/describe/:model/:submodel`
* `/rpc/render/channel/:channel_id/:renderer`
* `/rpc/oauth/:pod_name/:auth_method`
* `/rpc/pod/:pod_name/:action/:method/:channel_id`
* `/rpc/get_referer_hint`
* `/rpc/create_from_referer`
* `/rpc/get_transform_hint`
* `/rpc/share`
* `/rpc/share/list`
* `/rpc/unshare`
* `/rpc/set_default`
* `/rpc/domain/confirm`


## Architecture

Bipio is a light weight [RESTful](http://en.wikipedia.org/wiki/Representational_state_transfer) [JSON](http://www.json.org/) [API](http://en.wikipedia.org/wiki/Representational_state_transfer#RESTful_web_APIs) which sits ontop of [ExpressJS](http://expressjs.com) for managing the creation of message transformation pipelines and related message distribution.  The API is namespaced like so

* api - `/rest/{resource}` for GET/POST/PUT/DELETE of `bip`, `channel`, `domain`, `account_option` Restful resources
* api - `/rpc/{rpc name}` for invoking helper RPC's, like `create_from_referer`, `describe`, `domain_confirm` or `get_referer_hint` amongst others
* user domain - `/bip/http/{bip name}`

These resources use HTTP Basic Authentication, to provide a basic auth wrapper for interacting with the system.  API resources expect an account username and API Token to authenticate.  Domain level Bips (http bips) can use Username/Token pair, custom username/password or no authentication at all.  By itself, Bipio does not provide SSL termination or any load balancing beyond [node-cluster](http://nodejs.org/api/cluster.html) and this should be delegated to a forward proxy such as NginX, Apache or HAProxy.

It uses MongoDB for data persistence (some Channel's persist directly to disk also), and RabbitMQ for managing message queuing, delivery and [parallelization](http://en.wikipedia.org/wiki/Automatic_parallelization).  The overall architecture ends up looking like so :

<pre>+----------------------+--&gt;+--------------------+--&gt;+---------------------+
|  Proxy               |   |  BipIO API Cluster |   |   RabbitMQ          |
+----------------------+&lt;--+---------|----------+&lt;--+---------------------+
                           +--------\ /---------+
                           |      MongoDB       |
                           +--------------------+</pre>




