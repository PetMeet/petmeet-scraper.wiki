# Project structure
Last Edit: [Bruno López](https://github.com/brunoLPZ)

![Status](https://img.shields.io/badge/status-In%20Development-yellow?style=for-the-badge)

## Main packages

![Project root](https://i.imgur.com/iSRSW6F.png)

The project is divided in three main packages

* **models**: main models used by the spiders (Pet model for the moment)
* **spiders**: spider implementations
* **tests**: unit tests for spiders

In the root folder we have also have common files used by Scrapy Framework:

* **middlewares**: middlewares used by spiders to process responses (we are using default ones)
* **pipelines**: pipelines used by spiders (we are using a custom pipeline for RabbitMQ[RabbitMQ](https://github.com/PetMeet/petmeet-scraper/wiki/))
* **settings**: several configurations regarding scrapy framework

## Models package

As mentioned before we only have the Pet model for the moment. Take a look at [Pet](https://github.com/PetMeet/petmeet-scraper/wiki)

## Spiders package

![Spiders package](https://i.imgur.com/MNT2RRU.png)

The spiders package contains all the implemented spiders. Every spiders has is own folder with its implementation and a `constants.py` file were all constants used by the spider are saved.

## Tests package

