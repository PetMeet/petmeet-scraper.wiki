# RabbitMQ pipeline
Last Edit: [Bruno López](https://github.com/brunoLPZ)

![Status](https://img.shields.io/badge/status-In%20Development-yellow?style=for-the-badge)

## General Information
### Dependencies
```python
import pika
import json
from scrapy.utils.serialize import ScrapyJSONEncoder
```

### Pipeline Info
This pipeline is used in order to push all scraped data into a RabbitMQ pipeline. The pipeline uses the pika module to manage RabbitMQ connection. The parameters for the connection are defined inside the ```settings.py``` file.

```python
RABBITMQ_HOST = 'localhost'            # Name of the host
RABBITMQ_PORT = 5672                   # RabbitMQ port (default one)
RABBITMQ_USER = 'guest'                # RabbitMQ user (default one)
RABBITMQ_PASS = 'guest'                # RabbitMQ password (default one)
RABBITMQ_ROUTING_KEY = 'protectoras'   # Queue name 
```

## Pipeline
### Initialization

The pipeline initialization phase stablishes the connection with RabbitMQ and determines the json encoder that will parse Scrapy models into json. 

```python
    def __init__(self, host, port, user, password, routing_key):
        self.host = host
        self.port = port
        self.user = user
        self.password = password
        self.routing_key = routing_key

        credentials = pika.PlainCredentials(self.user, self.password)

        self.connection = pika.BlockingConnection(pika.ConnectionParameters(host=self.host, port=self.port, credentials=credentials))
        self.channel = self.connection.channel()

        self.channel.queue_declare(queue=self.routing_key)

        self.encoder = ScrapyJSONEncoder(ensure_ascii=False)

    @classmethod
    def from_crawler(cls, crawler):
        return cls(
            host=crawler.settings.get('RABBITMQ_HOST'),
            port=crawler.settings.get('RABBITMQ_PORT'),
            user=crawler.settings.get('RABBITMQ_USER'),
            password=crawler.settings.get('RABBITMQ_PASS'),
            routing_key=crawler.settings.get('RABBITMQ_ROUTING_KEY')
        )
```
It's important that we set the ```ensure_ascii=False```` for the scrapyJsonEncoder in order to avoid non ascii scaped characters.

### Pushing scraped data to queue

The purpose of this pipeline can be summarized in three steps:

* Get scraped data
* Parse data to JSON
* Push data to RabbitMQ queue

```python
def process_item(self, item, spider):
        data = self.encoder.encode(item)
        self.channel.basic_publish(exchange='',
                      routing_key=self.routing_key,
                      body=data)
```

### Ending the pipeline

We need to be sure that the connection with RabbitMQ is closed as soon the pipeline finishes its work

```python
def close_spider(self, spider):
        self.channel.close()
        self.connection.close()
```