General
This is the reference all internal tags. The list is separated into a few categories by functionality.
Each tag may accept a number of parameter(s). Mandatory parameters are marked in bold, otherwise optional.
All tags (except for the controlling tags, data tags, plan file specific tags, and others specifically noted) accept the "if" and "unless" attribute to conditionally call the tag.
Some tags return a result, some don't. For the ones that do, the result will be explained by each tag.
Selenium tags
Most of the selenium tags accept a mandatory locator parameter which points to the element you perform operations on. The value of this parameter is called selenium locator. The syntax of the selenium locator can be found at http://selenium.googlecode.com/svn/trunk/docs/api/java/com/thoughtworks/selenium/Selenium.html. In addition to the selenium locator syntax, if you do not specify a type of locator followed with equal sign, it will be treated simply as id of the element.
Note that the selenium xpath locator means different things than the Utml xpath selector. The former locates elements in webpage dom tree, whereas the latter selects const tags defined as Utml data.
Whenever a page is reloaded or navigated to, the existence of triple question marks will be checked. If ??? exists anywhere on the page, the test fails. This is used to validate that all terms at least have been supplied with some translation.
<url>
Navigate to a web address in the browser window within the current context;if no browser window exist within the current context then first opens a new browser window. It returns until the dom tree is fully loaded and all jQuery ajax operations are done.
Parameters:
value: The web address, e.g. http://www.google.com If no http:// is given in the value, it will be treated as http:// protocol.
keepSessionOnError: Value "true" to keep the browser window if any test failure occurs; "false" to always close the browser window regardless of failure or success. default to "false"
timeout: Set a numeric timeout value (in milliseconds) waiting for the web page to be opened. Default to 6000 (i.e. 1 minute).
newSession: true to create a new browser session, false to use the existing browser session from the current scenario. Defaults to false
browser: the name of browser if to create a new browser session, e.g. *firefox, defaults to the system wide browser name which is specified by global const selenium.browser
<click>
Click on an element within the web page. It doesn't know if the clicking would result in ajax operations and/or page reload/navigation. It simply waits for any ajax operations on the same page to complete. If a click should result in a page reload/navigation, please use the <clickWait> tag or add a <waitTillLoaded> tag after the <click> tag.
Parameters:
locator : selenium locator.
waitTill : specifies the "expected status". "visible" means the element must be visible on the page before clicking (this is the default value); "present" means the element must be present in the dom tree before clicking; "none" means no wait at all, click immediately.
timeout : the max number of milliseconds to wait (if instructed to wait) before the state "waitTill" specifies is reached. Default value is 5000.
<clickWait>
Click on an element and wait till the page is reloaded or navigated to another page. Do not use this tag if the clicking doesn't result in page reload or navigation. Otherwise it hangs for the maximal timeout period.
Parameters:
locator : selenium locator.
waitTill : specifies the "expected status". "visible" means the element must be visible on the page before clicking (this is the default value); "present" means the element must be present in the dom tree before clicking; "none" means no wait at all, click immediately.
timeout : the max number of milliseconds to wait (if instructed to wait) before the state "waitTill" specifies is reached. Default value is 5000.
pageLoadTimeout : the max number of milliseconds to wait before the page is loaded. Default to 60000, which is 1 minute.
snapshotBeforePageLoad : true to take a snapshot right before clicking, false not to take snapshot. Default to false. You can set this value as a global property, so it globally switches on or off this feature for all <clickWait> tags in scope.
navigateBackAfterLoad : true to let the framework simulate a browser backbutton click right after the page has loaded, false if no backbutton action needs to be done. Default is true.
<waitTillLoaded>
This waits until a page reload or navigation is done. Do not use it when there is no page reload or navigation. It treats a page as loaded in the same way as the <url> tag does.
Parameters:
timeout : wait timeout in milliseconds, by default 1 minute.
<waitFor>
This waits for either the existence of an element in the dom tree, or a javascript evaluation returning true .
Parameters:
locator: selenium locator pointing to an expected element.
js: javascript expression that is to be evaluated. The presence of this attribute overrules the presence of the "locator" attribute.
timeout : max number in milliseconds to wait, by default 1 minute. After the timeout if the element still doesn't exist in dom tree or the javascript still doesn't evaluate to true, the test fails.
checkInterval: the interval in milliseconds to recheck the existence of the element if the locator is give. This attribute has no effect if the tag evaluates javascript. Default value is 1000 which is 1 second.
waitTill : specifies the "expected status". "visible" means the element must be visible on the page; "present" means the element must be present in the dom tree (this is the default value).
hard : "true" to fail the execution if timeout is reached but the expected status of the element is not reached, "false" to happily continue after timeout is reached but the expected status of the element is not reached. Default value is true. And this has no effect if the expected status of the element is reached before timeout is reached.
<waitForAjax>
This waits for the jQuery ajax operations to finish, by checking the value of window.jQuery.active. 
Parameters:
timeout : max number in milliseconds to wait, by default 1 minute.
hard : "true" to fail the execution if timeout is reached and ajax is still not done, "false" to happily continue after timeout is reached. Default value is true. And this has no effect if ajax is done before the timeout is reached.
<type>
Type text into an element and fire the "blur" dom event for that element.
Parameters:
locator : selenium locator.
value : the text to type.
waitTill : specifies the "expected status". "visible" means the element must be visible on the page before typing in it (this is the default value); "present" means the element must be present in the dom tree before typing in it; "none" means no wait at all, type immediately.
timeout : the max number of milliseconds to wait (if instructed to wait) before the state "waitTill" specifies is reached. Default value is 5000.
<pick>
Get the text of any element or the value of an input element.
Parameters:
locator : selenium locator.
waitTill : specifies the "expected status". "visible" means the element must be visible on the page before picking its value (this is the default value); "present" means the element must be present in the dom tree before picking its value; "none" means no wait at all, pick value immediately.
timeout : the max number of milliseconds to wait (if instructed to wait) before the state "waitTill" specifies is reached. Default value is 5000.
Result: the text of an element or the value of an input element.
<select>
Select an option within a combo box.
Parameters:
locator : selenium locator.
value : if set, it will select the option by its value
label : if set, it will select the option by its label; otherwise will select the option by its value.
waitTill : specifies the "expected status". "visible" means the element must be visible on the page before selecting an option (this is the default value); "present" means the element must be present in the dom tree before selecting an option; "none" means no wait at all, select an option immediately.
timeout : the max number of milliseconds to wait (if instructed to wait) before the state "waitTill" specifies is reached. Default value is 5000.
<attachFile>
Select a file in the <input type="file" /> for uploading.
Parameters:
locator : selenium locator pointing to the file <input> element.
value : the classpath path to the file you want to upload, or a url, or a string content.
content : true means the value parameter is string content, false means it is a file path or url. Default to false.
Result:
It returns the exact value of the value if the value is a url. Otherwise, it returns a dynamically composed url of the classpath path to the file.
Note that this tag only works when the browser is unsecured firefox, which is set by the following property. The best place to set this property is in the test plan file, wither in global system properties tag or properties tag that is specific to a certain group.
selenium.browser=*chrome
In case of setting the value to a classpath path, since a browser could start on any machine that is different than the current machine where this tag is run, letting a remote browser access a file under the current machine's classpath is not very easy. To address this, the <attachFile> tag automatically starts a HTTP file server on the current machine and then publishes the classpath file with a downloadable URL. And it sends the URL to the selenium node that runs on the same machine of the remote browser and controls the browser. The selenium node will then download from the current machine's HTTP server and save on the remote machine's local disk, then the selenium node controls the browser to choose the downloaded file from the same disk.
Due to the fact that a machine could have multiple network cards and hence multiple ip addresses, the <attachFile> tag has no way to know which one is accessible to the remote browser's machine. In most cases, it will just magically work. In rare cases where it does not, you can explicitly set a system property for the JVM you run the <attachFile> tag to let it use the given address instead of working out an unusable one. The system property is:
utml.attachFile.preferredHostAddress=%IP_OR_NAME%
where %IP_OR_NAME% is the ip address or machine name that is accessible to the remote browsers' machines.
If this system property is not set, it will do automatic detection on the current machine's ip address.
In case you already use http:// as the value of this tag, the selenium node will directly download from the url. It wouldn't try to contact the HTTP server that is started by the <attachFile> tag.
<selectFrame>
Switches the current context to a different iframe or frame.
Parameters:
locator : the selenium locator pointing to the iframe/frame.
target : the target iframe/frame, this is the shorthand notation for the 'locator' parameter. Either the 'locator' or the 'target' parameter has to be given. The 'target' parameter can take 3 types of values:
parent: goes to the parent iframe/frame
top: goes to the top iframe/frame
an integer numver: 0-based index of the iframe/frame within the current iframe/frame that is the direct parent of the target iframe/frame.
wait : true to wait till the iframe/frame is fully loaded; false not to wait. Defaults to false.
<javascript>
Execute a piece of javascript immediately. This is useful to get the values from the page elements that are difficult to get by other means.
Parameters:
value : the javascript.
Result: the result of the last javascript statement.
<assertVisible>
Assert that an element is visible.
Parameters:
locator : selenium locator.
<assertNotVisible>
Assert that an element is either not present or present but invisible.
Parameters:
locator : selenium locator.
<assertVisibility>
Assert if an element is visible or not. But if it isn't even present, assertion always fails.
Parameters:
locator : selenium locator.
expected : true means the element must be visible (equivalent to the <assertVisible> tag); false means the element must be present and not visible (equivalent to the <assertNotVisible> tag). Defaults to true.
<assertPresent>
Assert that an element is present. This won't wait for any ajax operation.
Parameters:
locator : selenium locator.
<assertNotPresent>
Assert that an element is not present. This won't wait for any ajax operation.
Parameters:
locator : selenium locator.
<assertPresence>
Assert that an element's presence. This won't wait for any ajax operation.
Parameters:
locator : selenium locator.
expected : true means the element must exist in the dom tree (equivalent to the <assertPresent> tag); false means the element must not exist in the dom tree (equivalent to the <assertNotPresent> tag). Defaults to true.
<assertValue>
Assert that an element's value is as expected. This won't wait for any ajax operation.
Parameters:
locator : selenium locator.
expected : the expected value.
value : the error message if assertion fails. If not given, basic message will be generated.
trim : true to trim off the value before comparison; false not to trim, default is false.
<assertText>
Assert that an element's text is as expected. This won't wait for any ajax operation.
Parameters:
locator : selenium locator.
expected : the expected text.
value : the error message if assertion fails. If not given, basic message will be generated.
trim : true to trim off the text before comparison; false not to trim, default is false.
Assertion tags
With assertion tags, you can compare any value against other value, without having to use the <assertXXX> tags under the selenium category. This gives more flexibility. For instance, you can do some manipulation on a piece of text you pick from browser before you do a comparison.
<assert> or <assertEqual>
Assert the equality of two values. If not equal, test fails.
Parameters:
expected : expected value.
actual : actual value
strict : true to compare the value and type; false only compare the string representation of the values. Default to false.
value : the error message if assertion fails
<assertNot> or <assertNotEqual>
Assert the unequality of two values. If equal, test fails.
Parameters:
expected : expected value.
actual : actual value
strict : true to compare the value and type; false only compare the string representation of the values. Default to false.
value : the error message if assertion fails
<assertNull>
Assert that a value is null. If not null, test fails.
Parameters:
actual : actual value
value : the error message if assertion fails
<assertNotNull>
Assert that a value is not null. If null, test fails.
Parameters:
actual : actual value
value : the error message if assertion fails
<assertTrue>
Assert that a value is true. If not true, test fails.
Parameters:
actual : actual value
value : the error message if assertion fails
<assertFalse>
Assert that a value is false. If not false, test fails.
Parameters:
actual : actual value
value : the error message if assertion fails
<fail>
Fails the test. You can set the if attribute or unless attribute or enclose this tag by a <if> or <else> tag to conditionally fail the test.
Parameters:
value : the error message of the failure
Controlling tags
These tags control the execution flow of a test scenario. The "if" and "unless" attributes do not apply to these tags. And the parameters for these tags must be given as attributes, not sub tags.
<if>
Conditionally do something.
Parameters:
test : the condition expression, if it evaluates to true then tags enclosed by the <if> tag will be executed, otherwise they will not be executed.
<else>
The negated condition of <if> tag. It accepts no parameters and it must immediately follow a <if> tag. If the preceding <if> tag executes, then the <else> will not be executed, wise-versa.
An <else> tag also supports "test" attribute where you can put cascading conditions to ressamble the if-elseif-elseif-else logic chain. For example:
<if test="${abc}">
 ...
</if>
<else test="${xyz}">
 ...
</else>
<else test="${xxx}">
 ...
</else>
<else >
 ...
</else>
<iterate>
The tag that traverses a collection of values by visiting each element within the collection. Upon each visitation, the enclosed tags will be executed sequentially for once with a different context containing the element being visited. The following consts are automatically available and given dynamic values upon each visitation:
var: the value of the element being visited.
name: the name of the element being visited.
index: the 0-based index denoting the sequence of the visitation.
Note that the above constants only reflect the visitation of their direct parent <iterate> tag, in case of nested <iterate> tags.
One of the following parameters must be given to a <iterate> tag:
times : a number value to visit from 1 to this number. So this will make the execution of the enclosed tags for N times where N is the given number. Upon each visit, the name const will be the string form of the index const, the var const will be exactly equal to the index const.
list : a list value to traverse. if a non-list value is give, it will be treated as a list with this value as the only element within. Upon each visitation, the name const will be the string form of the index const, and the var const will be the element being visited.
xpath : an xpath value to compose a list of const data with, as if the composed list is given into the "list" parameter.
map : a map value to traverse. if a non-map value is given, it will be treated as a map with this value as the only element within. Upon each visitation, the name const will be the key of the map entry being visited, and the value const will be the value of the map entry being visited.
bean : a Java bean object whose bean properties will be traversed as if these properties are first collected into a map and given to the "map" parameter. Only the 1st level properties will be visited.
Note that you are not allowed to define a new constant within a <iterate> tag, unless there is only one iteration. Otherwise you get an error message saying the constant with the same id is redefined.
But sometimes, you do want to define a constant per iteration. For instance, when you write nested <iterate> tags and you need the code within the inner <iterate> to access the "var" value of the outer <iterate> tag, you would want to apply this workaround: define a list before the outer <iterate> tag and clean the list in the beginning of each iteration of the outer <iterate> tag, and then immediately add the "var" of the outer <iterate> tag into the list, then access the list's only item within the inner <iterate> tag. For example:
<!-- this defines an empty list -->
<data id="myList" >${util.list()}</data>

<iterate times="10">
  <!-- make sure the list always contains the $var as the only item -->
  <expression>${myList.clear()}</expression>
  <expression>${myList.add(var)}</expression>

  <iterate times="5">
    <!-- refer to the outer "var" as myList[0] and the inner "var" -->
    <log>${myList[0] * var}</log>
  </iterate>
  
</iterate>
<die>
This tag immediately terminates the execution of the test without failing it.
Database tags
<sql>
You can run one or more sql statements against a database with this tag. The database you run against should have a JDBC driver on Utml classpath. This means you need to put necessary JDBC driver artifact as dependency in the pom.xml file of your project.
Parameters:
value: one or more sql statements separated by semicolon to execute.
file : a file that contains only sql statements. If this parameter is given, all statements from that file will be executed before any statement specified in the "value" parameter.
jdbcTemplate : This is the identifier of database against which the sql statements will be run. It accepts an object of Java type org.springframework.jdbc.core.JdbcTemplate which is preloaded into the context. The recommended way of preloading such an object is to construct this object in Spring xml and load the Spring xml before calling the <sql> tag. For instance, you define a Spring bean with id "aedilesJdbcTemplate" in ODSs.xml file like below:
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xmlns:p="http://www.springframework.org/schema/p" xmlns:util="http://www.springframework.org/schema/util"
  xsi:schemaLocation="http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
           http://www.springframework.org/schema/util
           http://www.springframework.org/schema/util/spring-util-2.0.xsd">


  <bean id="propertyConfigurer" class="org.springframework.beans.factory.config.PropertyPlaceholderConfigurer">
    <property name="location">
      <value>classpath:configuration.properties</value>
    </property>
  </bean>

  <bean id="aedilesDS" class="org.apache.commons.dbcp.BasicDataSource" 
    p:driverClassName="oracle.jdbc.OracleDriver"
    p:url="${DB_URL}" 
    p:username="AED_${DB_USR_SUFFIX}" 
    p:password="aediles" />

  <bean id="aedilesJdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate" 
    p:dataSource-ref="aedilesDS" p:queryTimeout="30" />

......


In a scenario file, you can do this:
<scenario>
  <!-- load the spring bean "aedilesJdbcTemplate" by calling the entire spring file -->
  <ODSs/>
 
  <!-- put the selection results into const "rs" -->
  <sql jdbcTemplate="${aedilesJdbcTemplate}" id="rs">
    select c1,c2 from tableX where c1 is not null;
    insert into table1 values (1,2,3);
    delete from table2 ;
  </sql>

  <!-- traverse the result -->
  <iterate list="${rs}">
    <print>${var}</print>
  </iterate>
</scenario>
Obviously, you need to make sure ODSs.xml file is made accessible in the plan file's <resource> tag.
Result:
The result of executing a <sql> tag is the last select statement of the enclosed statement list. If the "file" parameter is given, and there is no select select statement in the "value" parameter, the last select statement from that sql file will determine the result. If there is no select statement at all. The result will be null.
If it returns a result, the structure of the result is always a list. The list contains the select results of the statement. Each element in the list is a map where the keys are the column names and the values are column values. Takes the above code for example, the result of <sql> tag is put to const "rs" which is being traversed with the <iterate> tag and printed out. The rows of the tableX are printed out as map each row. The map keys are "c1" and "c2", because you let it "select c1,c2 from tableX".
You can make use of the result combined with assertion tags to check the database states.
<ddl>
This tag executes ddl creation and/or update based on ddl file naming convention.
Parameters:
action : accepts three possible values: "clean" cleans the schema with the jdbcTemplate; "create" creates the schema with the jdbcTemplate; "update" updates the schema with the jdbcTemplate;
dir : a spring resource path pointing to a dir or a zip file that contains sql files.
include : ant style file name patterns for sql file inclusion under the path given by the dir parameter. For example:
  <ddl action="create">
    <include>sql/aediles-*.sql</include>
  </ddl>

  <!-- or for multiple patterns: -->
  <ddl action="create">
    <include>sql/ebanking-*.sql</include>
    <include>sql/connector-*.sql</include>
  </ddl>

exclude : ant style file name patterns for sql file exclusion under the path given by the dir parameter.
cleanSchemasql : mandatory when action="clean". The sql statement(s) used to clean the schema.
fromVersion : version number or sql statement that queries a version number string. Sql files with higher version in name will be executed.
toVersion : version number or sql statement that queries a version number string. Sql files with lower or equal version in name will be executed.
singleStatement : true means not to break as multiple statements, false means not to break at all. Defaults to true. False may become handy when executing non-ansi standard database scripts.
jdbcTemplate : This is the identifier of database against which the sql statements will be run. Like the <sql> tag, it accepts an object of Java type org.springframework.jdbc.core.JdbcTemplate.
The sql naming convention is: %SCHEMA%-%COMMAND%-%VERSION%-.%EXTENSION% where:
%SCHEMA% : the database schema name
%COMMAND% : the command string being either of these: create-ddl, create-data, update-ddl, update-data
%VERSION% : the version with any number of sections (delimited by dot) where each section is a number.
%EXTENSION% : the file extension
The ordering of executing the files is:
Each section (from left to right ) of the %VERSION% will be examined.
If %VERSION% are the same, then %COMMAND% will be examined. The priority of command execution is: create-ddl > create-data > update-ddl > update-data
Constant creation tags
These tags are handy when you need to create special types of constants or do type conversions.
<default>
This tag makes sure that a constant has a default value if not defined or having null value in the context.
Parameters:
id : the id of the constant you want to guarantee the default value for.
value : the default value if not yet set in the context
For instance:
<scenario param="this is an optional parameter">

  <!-- this gives default 100 to const 'param' if not passed in -->
  <default id="param">100</default>

  <print>${param}</print>

</scenario>
<findData>
This tag defines a constant by copying another constant with given id. This tag is useful when you need to refer to a constant of which you only know the id. This is equivalent to calling the util.getConst(...) method.
Parameters:
id : the id of the new constant to define.
byId : the id of the existing constant to copy value from.
ignoreParentContext : "true" to only search in the current context, "false" to also look from parent contexts. Defaults to "false".
<date>
This tag does the following things in a sequence:
converts a given value into java.util.Date
optionally adds a number of year/month/day
returns the java.util.Date object or further converts to a string.
It takes these values as input for the 1st step:
string
number
java.util.Date: in this case, it does no convertion for the 1st step.
java.util.Calendar
java.sql.Date
java.sql.Timestamp
any other type will be treated as string
Parameters:
value : a value to take as input for the 1st step. If it is null, then the value will be the current date and time of the system of java.util.Date type.
fromFormat : a string value denoting the format of the "value" parameter when the "value" parameter is treated as string. This parameter will be ignored if the "value" parameter is not treated as string. This parameter also works for the 1st step. If this value is not given and the "value" parameter is treated as string, then the standard xml datetime format will be used. If value is given, then follow the standard java date format syntax.
addYear : a number to add on the year part, minus number means to deduct the year, this works for the 2nd step
addMonth : a number to add on the month part, minus number means to deduct the month, this works for the 2nd step
addDay : a number to add on the day part, minus number means to deduct the day, this works for the 2nd step
toFormat : a string value denoting the format of the result, this works for the 3rd step. If this parameter is not given, then no to-string conversion will be done. The syntax is standard java date format syntax.
Result: either a java.sql.Date object or a string if the "toFormat" parameter is given.
<properties>
This tag puts name-value pairs as constants into the current context. Each pair will be transformed into a const definition, where the name will be the id of the const, and value will be the const value.
Parameters:
value : the name-value pairs one pair in a separate line.
file : a properties file that contains the name-value pairs.
Result: a map containing all name-value pairs.
<bundle>
This tag acts in a similar way as the <properties> tag. It loads a Java resource bundle (which is essentially a properties file) and treats the properties file as if <properties> tag is given a file parameter.
Parameters:
basename: the basename of a resource bundle
locale : the locale of the resource bundle
Reslt: a map containing all name-vale pairs from the loaded resource bundle.
<xpathSelect>
This tag selects constants or inner structures of constants by xpath.
Parameters:
value : the xpath value
from : a constant to evaluate the xpath as root, if not given, the use the current context as root.
alwaysList : true to always return a list of results even if the xpath can only select one thing
Result: a single value or a list of values.
<flatten>
Flattens a nested list into one big list. It will find all nested lists and further nested lists of a nested list to bring all items on the same top level.
Parameters:
value : a list value that contains nested lists
Result: a list of values where the elements of all nested list is flattened out into one list. If the "value" parameter is not given a list, then the result will be the same as the given value.
<random>
This creates a random number within the provided range.
Parameters:
low : the low bound of the random range
high : the high bound of the random range
fractional : true to generate fractional number, false only generate integer numbers. Default to false.
Result: a random number within the given range, or a system time stamp if both the "low" and "high" parameters are given value 0.
<uuid>
This creates a UUID in string format.
Result: a uuid in string format.
<literal>
Creates a constant with xml string without having to escape the xml.
All content enclosed within a <literal> tag will be the string value of this tag. But it requires the inner content be valid xml, otherwise the entire scenario file becomes invalid xml.
For example:
<scenario>
  <literal id="s">
    <x> 
     <y/>
    </x>
  </literal>
  <print>${s}</print>
</scenario>
If you need to use invalid xml as string with or without the <literal> tag, use <![CDATA[ and ]]> to quote.
Http tags
These tags allow you to do http operations.
<http>
This tag creates a http connection and send request to an address and get back response.
Parameters:
url : the address of the server in url format.
(warning) Note that the url attribute only works as an attribute because it conflicts with the <url> element otherwise.
method : the http method, supports: GET or POST
body : this can exist only when "method" is POST. It is a POST request body. If a map value is given, then each entry will be taken out from the map and put as a post parameter. If a list of map is given, then the value will be converted to a map of list first. Otherwise, the value will be put as the entire string of the post request body.
query : This will be appended as the query string after the given "url" parameter. If a map value is given, then each entry will be taken out from the map and put as a url query parameter. If a list of map is given, then the value will be converted to a map of list first. Otherwise, the value will be put as the entire string as the url query string.
header : the http request header, this should be a map value
responseless : true to wait for no response from the server. false to wait for the response. Default to false.
Result:
If "responseless" is false, the result will be a map, with these entries:
code: the http response code
body: the http response body
all: an object with full details of the request and the response. The inner structure of the object is described by this java doc: https://hc.apache.org/httpclient-3.x/apidocs/org/apache/commons/httpclient/HttpMethodBase.html
If "responseless" is true, it won't wait for the response to be fully transferred, it will quickly return the http response code.
You can use <http> tag to send soap messages, for instance:
<scenario>
    
  <http url="http://www.webxml.com.cn/webservices/weatherwebservice.asmx" method="POST" id="x" >
    <!-- specify the header -->
    <header>
      <SOAPAction>"http://www.webserviceX.NET/GetWeather"</SOAPAction>
      <Content-Type>text/xml; charset=utf-8</Content-Type>
    </header>    
    <body>
      <!-- you can use a "literal" tag to specify the body -->
      <literal>
      
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <GetWeather xmlns="http://www.webserviceX.NET">
      <CityName>Hoofddorp</CityName>
      <CountryName>The Netherlands</CountryName>
    </GetWeather>
  </soap:Body>
</soap:Envelope>

      </literal>
    </body>
  </http>
   
  <!-- print the response body -->
  <print>${x.body}</print>
  <!-- print all the response headers -->
  <iterate list="${x.all.responseHeaders}">
    <print>${var}</print>
  </iterate>
</scenario>
Or post a simple form:
<http method="POST" url="${AUT.domain}/jmsSpy/jmsSender" >
    <query queue="jms/quaestorEvent"
           message="id:1 type:Q236ADLS payload:${commandGroupId}"
           sign="false" />
</http>
File read/write tags
<readFile>
Reads a whole file's content as string.
Parameters:
file : the absolute path to the file
encoding : the encoding of the file content, by default, UTF-8.
Result: the string content of the file.
<writeFile>
Write a string to a file.
Parameters:
value : the string content to write
file : the absolute path to the file
encoding : the encoding of the file content, by default, UTF-8.
append : true to append to an existing file, false to overwrite. Default to false.
Result: the string content written to the file.
Plan file specific tags
These tags are only valid in plan files.
<execute>
Specifies a scenario group to execute.
Parameters:
group : a wildcard matcher for the group names defined by the <scenario> tags in the same plan file.
<scenario>
Specifies a scenario group.
Parameters:
group : the name of the scenario group.
path : wildcard scenario file path matcher. It puts the matching scenario under this group It should always start with * and should not contain the .xml extension in the end.
name : wildcard scenario name matcher. It puts the matching scenario under this group. It matches the scenario names without the .xml extension.
<factor>
Specifies a factor for any execution.
Parameters:
name : the name of the factor, string
value : a list value, or a comma separated string which will be treated as a list where elements are the string values between commas.
<resource>
Specifies the set of xml files as accessible resource for the plan file, so that the scenario files triggered by the plan file can call other scenario files specified within the resource set. It only accepts two kinds of children tags:
<include> : Spring wildcard resource path, pointing to xml files to include in the set. Put the value as text of the tag. Multiple such tags can exist.
<exclude> : Spring wildcard resource path, pointing to xml files to exclude from the included set. Put the value as text of the tag. Multiple such tags can exist.
<library>
This tag loads a internal tag library implementation in Java. Put the Java fully qualified class name as text of the tag. Multiple such tags can exist.
A tag library implements this Java interface: nl.allshare.utml.tag.ITagLibrary
<listener>
This tag loads a Utml listener implemented in Java. Put the Java fully qualified class name as the text of the tag. Multiple such tags can exist.
A listener implements either of these Java interfaces:
nl.allshare.utml.core.ITagExecutionListener
nl.allshare.utml.core.IEntityExecutionListener
nl.allshare.utml.core.IUtmlExecutionListener
Miscellaneous tags
<print>
This prints a line of text on screen.
Parameters:
value : the content to print
Result: exactly the same as the "value" parameter
<log>
This outputs into log using apache commons logging. The logger is on class: nl.allshare.utml.tag.bean.LogTag
Parameters:
value : the content to log
level : the log level. Available values are: ERROR, WARN, INFO, DEBUG where INFO is the default.
fullResourceName : true to log the full utml resource file's path where the <log> tag is put, false not to. Default to false.
Result: exactly the same as the "value" parameter
<pause>
This pauses the execution of Utml for a certain period.
Parameters:
value : number of milliseconds to pause
<result>
This creates a result for the current scenario/data-set file's execution if the current file is called by another file.
Parameters:
value : the result of the current file
Result: the same as the "value" parameter.
<return>
This creates a result for the current scenario/data-set file's execution and immediately exits the current file execution.
Parameters:
value : the result of the current file
Result: the same as the "value" parameter.
<call>
This calls another file tag by a given name, without having to write a static tag name down. This is useful in creating some dynamic invocation logic.
Parameters:
tag : another tag's name to call
args : the arguments to call another tag with. This should be a map value.
Result: the invocation result of another tag.
For example, you have a scenario file called "DoAdd", like below:
<scenario a="param1" b="param2">
  <result>${a+b}</result>
</scenario>
In another file, you write something like below to call the DoAdd file.
<scenario>
  <DoAdd a="3" b="7" id="r1"/>
  <!-- this should be the same as the above DoAdd tag -->
  <call tag="DoAdd" id="r2">
    <args a="3" b="7"/>
  </call>      
  <assert expected="${r1}" actual="${r2}"/>
</scenario>
Obviously, the benefit will show if you give the "tag" parameter a dynamic value.
<run>
This tag runs a string as Utml code. It is usually used together with the <literal> tag which allows you to write Utml tags without escaping xml control characters.
Parameters:
value : Utml code string to run
For example:
<scenario>
  <data id="someUtml">
    <literal>
      <print>123</print>
      <print>456</print>
    </literal>
  </data>
  <!-- this will print 123 and 456 -->
  <run>${someUtml}</run>
</scenario>
<groovy>
Run groovy code.
Parameters:
value : the groovy code. Note that groovy also uses the ${ syntax for string interpolation, which conflicts with the expression syntax of Utml. To solve this problem, use the expression escaper syntax, i.e. put $ right before ${
Result: the last statement's value of the groovy code.
<ant>
Call another ant file.
Parameters:
file : the path to the ant file. It should start with "classpath:" when pointing to a file on classpath; or it can be an absolute system path; otherwise it is resolved based on the dir parameter. Defaults to "build.xml".
dir : the basedir of the ant execution. When not given, the basedir will be the current dir. It should start with "classpath:" when pointing to a dir on classpath.
target : the name of the target to call, defaults to the default target of the ant file. Multiple target names can be supplied, separated by comma.
shareContext : boolean, true means to propagate the Utml context constants as ant properties, false means not to. Defaults to true.
failOnError : boolean, true to fail the current test when ant execution has an error, false to ignore the ant error. Defaults to true.
Result: boolean, true means no error happened during ant execution, false means error happened.