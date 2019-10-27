# Protectora Gatocan
Last Edit: [Bruno López](https://github.com/brunoLPZ)

Spider of web: [gatocan.com](http://www.gatocan.com/)

![Status](https://img.shields.io/badge/status-In%20Development-yellow?style=for-the-badge)

## General Information
### Dependencies
```python
import scrapy
from protectoras_scrap.spiders.protectora_gatocan_spider.constants import *
from protectoras_scrap.models.Pet import Pet
```

### Spider Info
```python
name = 'protectora_gatocan_spider'
allowed_domains = ['www.gatocan.com']
base_url = 'http://www.gatocan.com'
start_urls = ['http://www.gatocan.com/ListaAnimales.php?tipo=G', 'http://www.gatocan.com/ListaAnimales.php?tipo=P']
```

## Scraper
### Navigation
This page shows all pets in a single page, so there's no need for navigation.

### Fetching the list items
![List items](https://i.imgur.com/yCsgNGL.png)

```html
<a class="enDatosAnimal" href="DatosAnimal.php?id=20191027124846&amp;foto=fotos/20191027124846.jpg">Marcos</a>
```

Every pet has it's own ```<a class="enDatosAnimal">``` tag where we can get the href.

```python
def parse_pet_urls(self, response):
    pet_urls = response.xpath(PROTECTORA_GATOCAN_PAGE_DETAILS_LINK_XPATH).getall()

    for url in pet_urls:
        yield scrapy.Request('/'.join([self.base_url, url]), callback=self.parse_pet_info,
                             meta={'pet_type': get_pet_type(response.url)})
```

### Fetching the Pet data
