This project is an XPath extension function for [Saxon](http://www.saxonica.com/welcome/welcome.xml) XPath / XQuery / Xslt processor.

It allows to query a remote [BaseX](http://basex.org/) server, and get the result.

Function arguments are the XQuery expression, and an connection token. There are two different signatures :
```
declare namespace tmx = "top:marchand:xml:extfunctions" ;

tmx:basex-query(query as xs:string, connection as element()) as item()*
```
where `connection` must be in form of :
```xml
<any-element>
  <server>server_name_or_IP</server>
  <port>1984</port>
  <user>user</user>
  <password>xxx</password>
</any-element>
```
server, port, user and password must be in the default namespace

Since 1.1.0-RC1, a new signature is provided :
```
declare namespace tmx = "top:marchand:xml:extfunctions" ;

tmx:basex-query(query as xs:string, server as xs:string, port as xs:string, user as xs:string, password as xs:string) as item()*
```

To declare this extension function in Saxon :
```
configuration.registerExtensionFunction(new fr.efl.saxon.basex.BaseXQuery());
```

If you search for a Marklogic XPath extension, have a look at [Axel Court](https://github.com/AxelCourt) great project : [saxon-marklogic-ext](https://github.com/AxelCourt/saxon-marklogic-ext)