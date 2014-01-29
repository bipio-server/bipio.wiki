Rendering a HTTP Bip to a connecting client means that you are responding to them with internal, formatted rendering data, with a certaint Content Type and encoding.  It's a way of surfacing otherwise protected channel content without relinquishing sensitive information about your account or application.  Rendering channel data also means you can server that data while inheriting the core features of a bip... authentication, client binding, domain name-spacing and lifetime.

Without a renderer, HTTP Bips will simply respond with a JSON packet that says '200 OK'.

You can set the preferred renderer for your HTTP bips by setting the `renderer` config option for bips of `type : "http"`, with the target  `channel_id` and system defined `renderer` string :

```
"config": {
  "auth": "none",
  "renderer" : {
    "channel_id" : "d4dc7bbc-226f-444b-a68d-9024c0fcd34d",
    "renderer" : "rss"    
  }
}
```

Available renderers can be retrieved by either describing the entire pod via `/rpc/describe/pod/{pod name}` or retrieving the target channel with `/rest/channel/{channel id}`.  The `renderer` name in the http bip config, will be the renderer key.

### Do Rendering Bips still have hubs?

Yes they can, but they're not mandatory.  A HTTP Bip with a renderer behaves just like any normal http endpoint, whatever the client posts to a rendered HTTP Bip will still be processed by the configured hub if one is present.  The renderer will just respond to them in a different way (perhaps by serving a file, or giving a hit count etc).


