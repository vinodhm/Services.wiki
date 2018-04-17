+++
categories = ["recipes"]
tags = ["[jndi]", "[spring]"]
summary = "Recipe Summary"
title = "Refactoring Jndi Resources"
date = 2018-04-06T11:33:38-04:00
+++

Legacy J(2)EE applications tend to heavily rely on JNDI lookups to access resources such as DataSources, Properties, etc.

Several options are available to replatform applications that rely on looking up resources from JNDI to run on Cloud Foundry.

### Using TomEE Buildpack.

TomEE Buildpack allows the definition of JNDI resources consumed by application by defining resources in WEB-INF/resources.xml.

Using TomEE buildpack in lieu of standard Tomcat provided by Standard Java Buildpack creates a snowflake environment and should be given a serious thought by organizations.

### Using Standard Java Buildpack With Embedded Tomcat.

With this approach, Tomcat configuration is extended programmatically with additional settings defined in context.xml file packaged with an application. setRelativeWebContentFolder() method sets the location of context.xml

```
tomcatConfigurer = new TomcatLaunchConfigurer(configServerUrl, "hello-tomcat", new String[] { "development", "db" });
tomcatConfigurer.setRelativeWebContentFolder("src/main/webapp");
```

Furthermore, context.xml defines JNDI property.

```
<Context>
...
<Environment name="maxConnections" value="10"
type="java.lang.Integer" override="false"/>
...
</Context>
```

..that is referred to in web.xml

```
<resource-ref id="connections">
  <description>Max Db Connections</description>
  <res-ref-name>java/maxConnections</res-ref-name>
  <res-type>java.lang.Integer</res-type>
  <res-auth>Container</res-auth>
</resource-ref>
```

### Refactoring Out JNDI In Favor Of Spring Beans.

Preferred method however is to refactor JNDI references in favor of Spring Beans.
Mocking all JNDI resources in Spring Configuration bean is a good first step in this refactoring.
At this point, JNDI references can be removed in stages by substituting them by Spring Beans.

```
@Slf4j
@Configuration
public class JndiContextMock {

public void init() {
  try {
    SimpleNamingContextBuilder builder = new SimpleNamingContextBuilder();
    builder.bind( "jdbc/mydb" , new ImaginaryDataSource() );
    builder.bind("jms/myConnectionFacory", new RMQConnectionFactory());
    builder.activate();
  } catch (NamingException e) {
    String message = "Error activating DataSource";
    log.error(message);
    throw new RuntimeException(message);
    }
  }
}
```
