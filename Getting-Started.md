## Prerequisites
* Java 11
* Maven

## Lokal Setup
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
## Docker Setup
### Pull and run Docker Image
```sh
$ docker pull robinsadeghpour/cse:main
$ docker run robinsadeghpour/cse:main
```