# Protectora APADAN
Last Edit: [Bruno López](https://github.com/brunoLPZ)

Spider of web: [apadan.net](http://www.apadan.net/)

![Status](https://img.shields.io/badge/status-In%20Development-yellow?style=for-the-badge)

## General Information
### Dependencies
```python
import scrapy
from protectoras_scrap.models.Pet import Pet
from protectoras_scrap.spiders.protectora_apadan_spider.constants import *
import re
```

### Spider Info
```python
name = 'protectora_apadan_spider'
allowed_domains = ['www.apadan.net']
 base_url = 'http://www.apadan.net'
start_urls = ['http://www.apadan.net/nuestros_perros']
```

## Scraper
### Navigation
![Pagination](https://i.imgur.com/89y7WEa.png)

```html
<ul class="pager"><li class="pager-current first">1</li>
	<li class="pager-item"><a href="/nuestros_perros?page=1" title="Ir a la página 2" class="active">2</a></li>
	<li class="pager-item"><a href="/nuestros_perros?page=2" title="Ir a la página 3" class="active">3</a></li>
	<li class="pager-item"><a href="/nuestros_perros?page=3" title="Ir a la página 4" class="active">4</a></li>
	<li class="pager-next"><a href="/nuestros_perros?page=1" title="Ir a la página siguiente" class="active">siguiente ›</a></li>
	<li class="pager-last last"><a href="/nuestros_perros?page=3" title="Ir a la última página" class="active">última »</a></li>
</ul>
```

Current page is inside a ```<li class="pager-current">``` so we just need to get the next sibling of this element.

**XPATH**
```python
PROTECTORA_APADAN_NEXT_PAGE_XPATH = "//li[contains(@class, 'pager-current')]/following-sibling::li[1]/a/@href"
```

**Python Code**
```python
def get_next_page(response):
    return response.xpath(PROTECTORA_APADAN_NEXT_PAGE_XPATH).get()
```

### Fetching the list items
![Items](https://i.imgur.com/FAYQ3ev.png)

```html
<td class="views-field views-field-title">
    <a href="/ninfa">NINFA</a>
</td>
```

All links to the pet details page are inside a ```<td class="views-field views-field-title">```. We just need to get the ```<a>``` tag inside them and then the href.

**XPATH**
```python
PROTECTORA_APADAN_PAGE_DETAILS_LINK_XPATH = "//td[@class='views-field views-field-title']/a/@href"
```

**Python Code**
```python
pet_urls = response.xpath(PROTECTORA_APADAN_PAGE_DETAILS_LINK_XPATH).getall()

for url in pet_urls:
    yield scrapy.Request(self.base_url + url, callback=self.parse_pet_info)
```

### Fetching the Pet data
