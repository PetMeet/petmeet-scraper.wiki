# HOW TO: Setup a docker environment

This are the steps to create a docker environment to execute this project without having to install too much stuff. Just docker and we are ready to go.

## Requirements
As mentioned before, we just need to install docker. Take a look at the [docker official page](https://www.docker.com/).

## Setting up RabbitMQ
Take it easy! Use the official [RabbitMQ docker image](https://hub.docker.com/_/rabbitmq). Use the management image if you want to use the graphical interface to see the queue status.

Run this command to have a running RabbitMQ container:

```docker run -d --hostname my-rabbit --name some-rabbit -p 8080:15672 -p 5672:5672 rabbitmq:3.8.0-management```

### Running the scrapers
PetMeet-scraper already has a Dockerfile which builds an environment with the required dependencies. You only need to execute from the project root directory the following commands to run a specific scraper.

* ```docker build -t "scrapy_env" .```, this will build the docker image
* ```docker run -e SPIDER="protectora_lugo_spider" --net="host" --name "scrapy" scrapy_env```, this will run the *protectora_lugo_spider* giving the name "scrapy" to the container and allowing the access to our host network with the ```--net="host"``` option (required to communicate with RabbitMQ container)