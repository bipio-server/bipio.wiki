`get_referer_hint`

Given a HTTP Referer header or explicit referer argument, returns a usable referer name.  You can use either a Referer header or a referer argument.  Referer argument takes precedence.

```
GET /rpc/get_referer?referer=http://news.ycombinator.com/user?id=feralmoan HTTP/1.1
Referer: http://news.ycombinator.com/user?id=feralmoan
```

```
200 OK

{
    hint: "ycombninator",
    referer: "http://news.ycombinator.com/user?id=feralmoan",
    scheme : "http"
}
```