# Getting Started

Assuming you've gone through the Insallation section of [the readme](https://github.com/bipio-server/bipio/blob/master/README.md) and have the server running, nows a good time to come to terms with the general architecture of Bipio and some if its main concepts.  Don't worry, you'll soon be on your way to creating useful graphs!

## Architecture

Bipio is a light weight [RESTful](http://en.wikipedia.org/wiki/Representational_state_transfer) [JSON](http://www.json.org/) [API](http://en.wikipedia.org/wiki/Representational_state_transfer#RESTful_web_APIs) which sits ontop of [ExpressJS](http://expressjs.com) for managing the creation of message transformation pipelines and related message distribution.  The API is namespaced like so

* api - `/rest/{resource}` for GET/POST/PUT/DELETE of `bip`, `channel`, `domain`, `account_option` Restful resources
* api - `/rpc/{rpc name}` for invoking helper RPC's, like `create_from_referer`, `describe`, `domain_confirm` or `get_referer_hint` amongst others
* user domain - `/bip/http/{bip name}`

These resources use HTTP Basic Authentication, to provide a basic auth wrapper for interacting with the system.  API resources expect an account username and API Token to authenticate.  Domain level Bips (http bips) can use Username/Token pair, custom username/password or no authentication at all.  By itself, Bipio does not provide SSL termination or any load balancing beyond [node-cluster](http://nodejs.org/api/cluster.html) and this should be delegated to a forward proxy such as NginX, Apache or HAProxy.

It uses MongoDB for data persistence (some Channel's persist directly to disk also), and RabbitMQ for managing message queuing, delivery and [parallelization](http://en.wikipedia.org/wiki/Automatic_parallelization).  The overall architecture ends up looking like so :

<pre>
+----------------------+   +--------------------+   +---------------------+
|  Proxy               |-->|   BipIO API        |-->|   RabbitMQ          |
+----------------------+   +--------------------+   +---------------------+
                                     |
                           +---------|----------+
                           |   MongoDB          |
                           |--------------------|
                           |                    |
                           |                    |
                           |                    |
                           +--------------------+</pre>