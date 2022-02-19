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

## GKE Setup
### Set-up onlinebotique GKE cluster
Get our fork from the [microservice-demo](https://github.com/Continious-Software-Engineering/google-microservices-demo) up and running by following the quick start instructions described in the readme.
###
### Clone repo
```sh
$ git clone https://github.com/Continious-Software-Engineering/review-service.git
$ cd review-service
```
### Deploy reviewservice
```sh
$ kubectl apply -f deployment.yaml
$ kubectl apply -f service.yaml
```
### Wait for Pods to be ready
```sh
$ kubectl get pods
```