Transforms are used by Bip `hub` objects to map and combine attributes between adjacent channels.  They are a JSON object where the object keys are the named imports of a target channel on a hub and the value is the data to inject, evaluated as a text template.

eg: say we have an [email.smtp_forward channel](https://bip.io/docs/pods/email) and we want to set two of its imports, `subject` and `body_text`. We can inject custom values like so : 

```
{
  "subject" : "You Got Mail!",
  "body_text" : "An important message"
}
```

Templates can also be interpolated with variables from upstream channels or metadata if they take the form 

`[%(source|_client|_bip|channel id)#export_attribute%]`

"export attribute" in the example means the name of an attribute exported by an upstream channel, keyed by either an explicit channel id, or `source` (ie: whatever the bip receives or generates). This means you can concatenate exports and text together to create a custom import.  With the previous email example, lets assume we're using an `smtp` bip and want to pass through some of the details to an email channel on its hub : 

```
{
  "subject" : "[%source#subject%]",
  "body_text" : "I got an email from [%_client#repr%] : [%source#body_text%]"
}
```
## Bip metadata exports (_bip|_client)

Additional metadata exports are available depending on the type of Bip that is evaluating. These exports are set in `_bip` and `_client` exports which can be discovered by calling the [`/rpc/describe/bip`](https://github.com/bipio-server/bipio/wiki/Describing-Models) RPC.

