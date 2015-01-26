This is a brief documentation of Joomla Java Api. With Joomla Java Api it is possible manage a Joomla CMS web site from a Java application.
With Maven
Build the project:
hg clone https://castronu@bitbucket.org/castronu/joomlajavaapi
cd joomlajavaapi
mvn clean install
All tests should pass.
Maven Dependency:
After building the project, add in your pom.xml:
        <dependency>
            <groupId>com.castronu.opensource</groupId>
            <artifactId>joomla-java-api</artifactId>
            <version>1.0.0-SNAPSHOT</version>
        </dependency>
Without Maven
Download the jar from the downloads section of this project and add it to your classpath.
Usage:
In your classpath you need a file named joomlajavaapi.properties containing the configuration of the Joomla DB:
jdbc.driverClassName=com.mysql.jdbc.Driver
jdbc.url=jdbc:mysql://127.0.0.1:8889/joomlajavaapi?zeroDateTimeBehavior=convertToNull
jdbc.username=joomlajavaapi
jdbc.password=joomlajavaapi
joomladb.prefixtable=[prefix table installation without "_", eg r7t61]
Then simply use static method of the class JoomlaJavaApiStandalone.
String category = "Developers web sites";
        JoomlaJavaApiStandalone.createCategoryWithMenu(category);
        JoomlaJavaApiStandalone.createArticleWithMenu("Diego Castronuovo Web Site","This is the content of the article","www.diegocastronuovo.com",category,"This is the description of the article","keywords");
JoomlaJavaApiStandalone.finalizeJob();
JoomlaJavaApi use Spring 3.1. To integrate it in an existing Spring application:
@Autowired
JoomlaJavaApi joomlaJavaApi;

public void method(){
       joomlaJavaApi.createArticleWithMenu("Diego Castronuovo Web Site","This is the content of the article","www.diegocastronuovo.com",category,"This is the description of the article","keywords");
       joomlaJavaApi.finalizeJob();
}
