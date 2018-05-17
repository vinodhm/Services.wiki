+++
categories = ["recipes"]
tags = ["[vault]"]
summary = "Vault Configuration with Spring Boot"
title = "Vault Integration"
date = 2018-05-17T10:25:37-04:00
+++

# Configuration example using Spring Boot
You may save all usernames, passwords, envronment variables etc.

Add vault dependencies

```xml
        <!--- Property -->
        
        <spring-cloud-vault-spring-connector.version>***Lookup Current Version***</spring-cloud-vault-spring-connector.version>
        <!-- Vault dependencies-->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-vault-config</artifactId>
            <version>***Lookup Current Version***</version>
        </dependency>
        <dependency>
            <groupId>io.pivotal.spring.cloud</groupId>
            <artifactId>spring-cloud-vault-spring-connector</artifactId>
            <version>${spring-cloud-vault-spring-connector.version}</version>
        </dependency>
        <dependency>
            <groupId>io.pivotal.spring.cloud</groupId>
            <artifactId>spring-cloud-vault-cloudfoundry-connector</artifactId>
            <version>${spring-cloud-vault-spring-connector.version}</version>
        </dependency>
```

Set the username and password in Vault

- Please get the backends:generic value from the environment variable of the Vault service. This will be used for setting the values in Vault.

```bash
cf env <appName>
....
  "hashicorp-vault": [
   {
    "credentials": {
     "address": "http://10.20.0.4:8200/",
     "auth": {
      "accessor": "35fc87d2-029d-7eba-36c2-9fd4bd6991ac",
      "token": "52e98e00-8997-9ec6-74e0-49bdb63bfe4f"
     },
     "backends": {
      "generic": "cf/2926fdcd-2224-4f0b-9897-00fcac66180e/secret",
      "transit": "cf/2926fdcd-2224-4f0b-9897-00fcac66180e/transit"
     },
     "backends_shared": {
      "organization": "cf/2db25b40-7aac-4aa1-a125-2ecfe4d690b3/secret",
      "space": "cf/ab946c74-d449-4050-a874-300b2821d3b6/secret"
     }
    }
....
```

##Download Vault

[Download latest Vault Executable](https://www.vaultproject.io/downloads.html) and put the downloaded executable into your PATH.

##Configure Vault Environment

```bash
export VAULT_SKIP_VERIFY=true
export VAULT_ADDR="https://vault.apps.pivotal.nj.labs.ubs.net"
export VAULT_TOKEN=<VAULT_TOKEN>
```
Get the VAULT_TOKEN for your information from the cloud foundry environment.

```bash
cf env <application-name>
```

Also, get the path to your application's vault from cf env. 

```bash
#Example setting spring datasource properties in vault. We are using hikari to overwrite the default test connection query (hikari is faster/better anyway :)).
vault write cf/<your-application-vault-path>/secret/<spring.application.name> spring.datasource.url=<jdbc-url> spring.datasource.username=<username> spring.datasource.password=<password> spring.datasource.hikari.connection-test-query="SELECT 'world' FROM sysibm.sysdummy1 WITH UR"
```



- Once its written in Vault and its encrypted and applications on cloud would not need to keep the pwds in clear text in any property file. The applications can now access the username and passwords as shown below:

```java

@Configuration
@Profile("cloud")
public class CloudConfig extends AbstractCloudConfig {

    @Value("${db.username}")
    private String username;

    @Value("${db.pwd}")
    private String password;

    @Bean
    public DataSource dataSource() {
            
        Map<String, Object> properties = new HashMap<String, Object>();
        properties.put("username", username);
        properties.put("password", password);
        DataSourceConfig serviceConfig = new DataSourceConfig(properties);
        return connectionFactory().dataSource(serviceConfig);
    }

}

```



