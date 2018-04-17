Dependency management
Added dependency management for Camel

```
<dependencyManagement>
    <dependencies>
        <!-- Camel BOM -->
        <dependency>
            <groupId>org.apache.camel</groupId>
            <artifactId>camel-spring-boot-dependencies</artifactId>
            <version>2.21.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```
...
        <dependency>
            <groupId>org.apache.camel</groupId>
            <artifactId>camel-core</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.camel</groupId>
            <artifactId>camel-spring</artifactId>
        </dependency>

        <dependency>
            <groupId>org.apache.camel</groupId>
            <artifactId>camel-jaxb</artifactId>
        </dependency>

        <dependency>
            <groupId>org.apache.camel</groupId>
            <artifactId>camel-ibatis</artifactId>
        </dependency>
...
Added required Boot Starters for Camel and CXF integrations

```xml
<dependencies>
    <dependency>
        <groupId>org.apache.cxf</groupId>
        <artifactId>cxf-spring-boot-starter-jaxws</artifactId>
        <version>3.2.4</version>
    </dependency>
    <dependency>
        <groupId>org.apache.camel</groupId>
        <artifactId>camel-cxf-starter</artifactId>
    </dependency>
    <dependency>
        <groupId>org.apache.camel</groupId>
        <artifactId>camel-spring-boot-starter</artifactId>
    </dependency>
</dependencies>
```
Upgrade eclipse compiler used by Drools

```xml
<dependency>
    <groupId>org.eclipse.jdt.core.compiler</groupId>
    <artifactId>ecj</artifactId>
    <version>4.3.1</version>
</dependency>
```xml

Exclude outdated conflicting transient dependencies. For example, servlet api spec.

```xml
<exclusion>
    <groupId>org.apache.geronimo.specs</groupId>
    <artifactId>geronimo-servlet_2.5_spec</artifactId>
</exclusion>
```
Analyze dependency tree, and exclude conflicting, or not used transient dependencies of proprietary libraries.

```xml
<dependency>
    <groupId>com.ubs.wma.services.account-service</groupId>
    <artifactId>account-service</artifactId>
    <version>2.0.26</version>
    <exclusions>
        <exclusion>
            <groupId>org.milyn</groupId>
            <artifactId>milyn-smooks-camel</artifactId>
        </exclusion>
        <exclusion>
            <groupId>org.milyn</groupId>
            <artifactId>milyn-smooks-javabean</artifactId>
        </exclusion>
        <exclusion>
            <groupId>org.milyn</groupId>
            <artifactId>milyn-smooks-validation</artifactId>
        </exclusion>
        <exclusion>
            <groupId>org.freemarker</groupId>
            <artifactId>com.springsource.freemarker</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

Spring Beans Changes
Declare local DataSource beans instead of OSGI reference from ServiceMix.

Remove unnecessary Camel/CXF integration beans. These resources are provided from Spring/CXF/Camel autoconfiguration.

In general, make sure that all OSGI references are substituted with local Spring beans.

Code Changes
Substitute OSGI Camel Route with Local Route

Create dummy route with the same name as OSGI route
Mock the response from the SOAP Call
Change mocked SOAP Call with actual implementation
Configuration
Add cxf root and service location to application.properties
```
cxf.path=/services
service.location.abilityservice=abilityService