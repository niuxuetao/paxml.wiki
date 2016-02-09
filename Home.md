## Install and run Paxml as system command

* Download the latest [release](https://github.com/niuxuetao/paxml/releases) and unpack the file.
* Set system environment variable PAXML_HOME to the folder that contains paxml.sh and paxml.bat
* Add PAXML_HOME into PATH enironment variable so that the `paxml` command is available from any location.
* To execute a Paxml scenario or plan file, put the file name (without the .xml extension) after the paxml command, then the given file will be searched from the current directory including all subfolders. For example:
```bat
paxml MyScenarioFile
```
## Use Paxml as maven dependency

```xml
<dependency>
	<groupId>org.paxml</groupId>
	<artifactId>paxml-all</artifactId>
	<version>2.0.2</version>
</dependency>
```