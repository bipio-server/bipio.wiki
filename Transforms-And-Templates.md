Transforms are used by Bips to map and combine attributes between adjacent channels.  They are a basic object structure where the object keys are the target channels named imports, and the value is the data to inject, evaluated as a text template.

eg: say we have a channel with two imports, "foo" and "bar", we can inject custom values like so : 

```
{
  "foo" : "!some foo value",
  "bar" : "some bar value!"
}
```

Templates can also be interpolated with variables from upstream channels or metadata if they take the form 

`[%(source|channel id)#export_attribute%]`

"export attribute" in the example means the name of an attribute exported by an upstream channel, keyed by either an explicit channel id, or `source` (ie: whatever the bip receives or generates).

For example `[%source#subject%]`.  This means you can concatenate exports together to create an import, and include your own text :

```
{
  "body_text" : "I got an email from [%_client#repr%] with the subject [%source#subject%]!!"
}
```