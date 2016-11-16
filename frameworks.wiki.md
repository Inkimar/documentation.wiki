#maven
http://maven.apache.org/

#maven surefire-plugin
[maven-surefire-plugin](http://maven.apache.org/surefire/maven-surefire-plugin/index.html) <br>
The Surefire Plugin is used during the test phase of the build lifecycle to execute the unit tests of an application. It generates reports in two different file formats:

#maven-surefire-report-plugin
[maven-surefire-report-plugin](http://maven.apache.org/surefire/maven-surefire-report-plugin/)<br>
Then execute `mvn site` for the report generation.<br>
It can also be set via command line with the standalone goal:<br>
`mvn surefire-report:report -DshowSuccess=false`

#maven-shade plugin
[maven-shade-plugin](https://maven.apache.org/plugins/maven-shade-plugin/) <br>
This plugin provides the capability to package the artifact in an **uber-jar**, including its dependencies and to shade - i.e. rename - the packages of some of the dependencies.