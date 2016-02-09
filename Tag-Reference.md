## `<rest>`

This acts as a RESTful client to talk to a REST-compliant server.

Parameters:
* **target**: the url of the REST service
* **method** (defaults to "get"): the method of the REST service that is supported by the server, could be get/post/delete/put
* **headers** : set any custom headers with a map
* **contentType** (defaults to "application/json"): the "Content-Type" header in the request. This value will overrule the "Content-Type" value set in "headers" parameter if any.
* **value**: the request body. If it is Paxml data structure, then this tag will automatically generate and use the xml or json string representation depending on the contentType parameter.
* **xmlRootTag** (defaults to "request"): in case the request body is generated from data structure, this specifies the the root tag of the xml request body.
* **xmlRootListItemTag**: in case the request body is generated from data structure and the data structure is a list, this specifies the list item tag name in the xml. Similar to the rootListItemTag parameter for the toXml tag.
* **username**: the username of HTTP-basic-auth
* **password**: the password of HTTP-basic-auth
* **simple** (defaults to true): runs in simple (true) more or in advanced (false) mode. Simple mode means any 4xx or 5xx HTTP response code from server will cause runtime exception hence terminate execution, and the result of running this tag is the response body. Advanced mode means any HTTP response code will not break the execution, and the result of running this tag is a complex structure which contains peoperties: `.code` (being the response code), `.headers` (being the response headers map), `.body` (being the response body).
* **parseResponse** (defaults to true): true to parse response body into Paxml data structure, false to leave the response body as string.

Example 1, simple mode:
```xml
<!-- the tag below will send the following json string to the server,
 and store the response body in constant "rsp":
{
  "field1":"100",
  "field2":"200"
}
-->
<rest id="rsp" target="http://server/some/resource" method="post" >
  <value>
    <field1>100</field1>
    <field2>200</field2>
  </value>
</rest>
<!-- if the server responds with code in range between 400 and 599, 
 then the execution will fail immediately. -->
<!-- if the server responds with the this json object:
{
  "name":"my name", 
  "age":18
}, 
then rsp.name refers to "my name" and rsp.age refers to 18 -->
<assert expected="my name" actual="${rsp.name}"/> 
<assert expected="18" actual="${rsp.age}"/>
```
Example 2, advanced mode:
```xml
<!-- this will send a "get" request to the server in advanced mode,
 where the "rsp" constant will be a complex structure -->  
<rest id="rsp" target="http://server/some/resource" simple="false" />

<!-- if the server responds with code 503, then the "rsp.code" will be 503.-->
<assert expected="503" actual="${rsp.code}" />

<!-- if the server has no error and responds with the xml string as below:
<user>
  <firstName>John</firstName>
  <lastName>Carter</lastName>
</user>

 then the "rsp.body" will contain the parsed xml, 
 and the following assertions will work -->
<assert expected="John Carter" 
  actual="${rsp.body.user.firstName} ${rsp.body.user.lastName}"/>
<assert expected="200" actual="${rsp.code}"/>
```

## `<toXml>`
This creates xml string representation from a given data structure.

Parameters:
* **value**: the data structure to get xml string from
* **rootTag**: the root tag of the resulting xml. If not given, this defaults to the data structure tag name. If the data structure has no tag name (meaning it is not created from Paxml data structure), then "xml-fragment" is used by default. 
* **rootListItemTag** (defaults to "item"): in case the "value" parameter refers to a list structure, this specifies the tag name of the list items

Example 1:
```xml
<bankUser id="d1" role="admin">
  <name>username1</name>
  <birthdate year="1991" month="10" date="1" />
</bankUser>
<print><toXml value="${d1}" /></print>
<!-- the above will print:
<bankUser role="admin">
  <name>username1</name>
  <birthdate year="1991" month="10" date="1" />
</bankUser> -->
```
Example 2:
```xml
<print>
  <toXml value="${util.list(1,2,3)}" rootListItemTag="num" rootTag="myList" />
</print>
<!-- the above will print:
<myList>
  <num>1</num>
  <num>2</num>
  <num>3</num>
</myList>
-->
```
## `<toJson>`
This creates JSON string from a given data structure.

Parameters:
* **value** : the data structure to get create JSON string from.

For example:
```xml
<data id="myUser">
  <firstName>John</firstName>
  <lastName>Smith</lastName>
</data>
<!-- the following tag will print:
{
  "firstName":"John",
  "lastName":"Smith"
}
-->
<print><toJson value="${myUser}"/></print>
```
## `<fromXml>`
This parses xml string into Paxml data structure.

Parameters:
* **value**: the xml string
* **ignoreRootTag** (defaults to false): false to use the xml root tag name as the root part of the resulting data structure, true to not include it.

Example:
```xml
<literal id="myXml"><root><sub>1</sub></root></literal>

<!-- the following will print the parsed data structure as JSON:
{
  "sub":"1"
}
-->
<fromXml id="myData1" value="${myXml}" ignoreRootTag="true" />
<print><toJson>${myData1}</toJson></print>

<!-- and the following assertion will work -->
<assert expected="1" actual="${myData1.sub}"/>

<!-- the following will print the parsed data structure as JSON:
{
  "root":{
    "sub":"1"
  }
}
-->
<fromXml id="myData2" value="${myXml}" />
<print><toJson>${myData2}</toJson></print>

<!-- and the following assertion will work-->
<assert expected="1" actual="${myData2.root.sub}"/>
```
## `<fromJson>`
This will parse JSON string into Paxml data structure.

Parameters:
* **value**: the JSON string to parse

Example:
```xml
<fromJson id="parsedData">{
  "stock":[
    {"name":"stock1", "price":"12.21"},
    {"name":"stock2", "price":"53.17"} 
  ]
}</fromJson>
<data id="expectedData">
  <stock name="stock1" price="12.21"/>
  <stock name="stock2" price="53.17"/>
</data>
<!-- the following assertion will work
 because the two structures are the same -->
<assert expected="${expectedData}"  actual="${parsedData}"/>
```