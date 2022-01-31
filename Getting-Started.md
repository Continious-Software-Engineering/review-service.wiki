## Prerequisites
* Java 11
* Maven

## Setup
### Authenticating with Personal Access Token
To use the GitHub Packages repository for downloading artifacts, update your _~/.m2/settings.xml_ file.
If the file does not exist, simply create one. Replace USERNAME with your username and ACCESS_TOKEN with your Personal Access Token.
This is necessary to resolve the maven dependencies.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
  <activeProfiles>
    <activeProfile>github</activeProfile>
  </activeProfiles>
  <profiles>
    <profile>
      <id>github</id>
      <repositories>
        <repository>
          <id>central</id>
          <url>https://repo1.maven.org/maven2</url>
        </repository>
        <repository>
          <id>github</id>
          <url>https://maven.pkg.github.com/continious-software-engineering/review-service-api</url>
          <snapshots>
            <enabled>true</enabled>
          </snapshots>
          <releases>
            <enabled>true</enabled>
          </releases>
        </repository>
      </repositories>
    </profile>
  </profiles>

  <servers>
    <server>
      <id>github</id>
      <username>USER_NAME</username>
      <password>ACCESS_TOKEN</password>
    </server>
  </servers>

</settings>
```
### Clone repo and install dependencies
```sh
$ git clone https://github.com/Continious-Software-Engineering/review-service.git
$ cd review-service
$ mvn clean install
```

### Run Service
```sh
$ mvn spring-boot:run
```
