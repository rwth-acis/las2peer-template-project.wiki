The RESTMapper provides a command line tool that helps with the debugging.
Just invoke the main method of `i5.las2peer.restMapper.tools.CommandLine`.

To create a XML from an existing class (it must be in the classpath) use:

`create <className> <output>`

className must be the full qualifier for the class.
output specifies the output xml file.

To validate a XML file use:

`validate <xmlFile>`

Where xmlFile is the path to the XML file to validate.
The console output will contain errors found while validating or a "valid!", if the XML file is correct.
Validation checks the XML using a [[XSD-Schema|REST-Mapper:-XML]] file and additionally checks for correct formatting of @Path i.e. if braces are set correctly and if variables used by @PathParam are included in @Path.


### Examples
This .bat file first creates a XML and then validates it:

```bat
cd %~dp0
cd ..
mkdir XMLOutput
set BASE=%CD%
set CLASSPATH="%BASE%/lib/*;%BASE%/export/jars/*"

cd %~dp0

java -cp %CLASSPATH% i5.las2peer.restMapper.tools.CommandLine  create i5.las2peer.restMapper.tools.ExampleClass %BASE%/XMLOutput/xml1.xml
java -cp %CLASSPATH% i5.las2peer.restMapper.tools.CommandLine  validate %BASE%/XMLOutput/xml1.xml
pause
```
