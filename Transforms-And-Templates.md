Transforms are used by Bip `hub` objects to map and combine attributes between adjacent channels.  They are a JSON object where the object keys are the named imports of a target channel on a hub and the value is the data to inject, evaluated as a text template.

eg: say we have an [email.smtp_forward channel](https://bip.io/docs/pods/email) and we want to set two of its imports, `subject` and `body_text`. We can inject custom values like so : 

```
{
  "subject" : "You Got Mail!",
  "body_text" : "An important message"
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