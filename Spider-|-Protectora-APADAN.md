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

![Pet data](https://i.imgur.com/TDwdbPn.png)

```html
<div class="field-item odd">
    <div class="field-label-inline-first">
        Sexo:&nbsp;
    </div>
    Hembra
</div>
```

Some pet data is inside ```<div class="field-item odd">```. We can get this data as follows:

**XPATH**
```python
PROTECTORA_APADAN_PET_DATA_XPATH = "//div[@class='field-item odd']/text()"
```

**Python Code**
```python
data = [re.sub(r'\s', '', d) for d in response.xpath(PROTECTORA_APADAN_PET_DATA_XPATH).getall()]
data = list(filter(lambda element: element != '' and not re.fullmatch(r'\s+', element), data))
```

We need to format a little bit this data, as most of strings are empty strings or whitespaces.

The pet name is in an specific div.

```html
<div class="node-title">
    NINFA
</div>
```
**XPATH**
```python
PROTECTORA_APADAN_PET_NAME_XPATH = "//div[@class='node-title']/text()"
```

**Python Code**
```python
pet['name'] = re.sub(r'\s', '', response.xpath(PROTECTORA_APADAN_PET_NAME_XPATH).get())
```
We also need to get rid of whitespaces.

Breed is also retrieved from another specific tag.

```html
<li class="taxonomy_term_2 first last">
    <a href="/raza/caza" rel="tag" title="Caza">Caza</a>
</li>
```
**XPATH**
```python
PROTECTORA_APADAN_PET_BREED = "//div[@class='taxonomy']//li[contains(@class, 'first last')]/a/text()"
```

**Python Code**
```python
pet['breed'] = response.xpath(PROTECTORA_APADAN_PET_BREED).get()
```

Description is a generic ```<p>``` tag. The solution is to get the previous html element and then get the next sibling ```<p>```.

```html
<fieldset class="fieldgroup group-datos-perro">
    ...
</fieldset>
<p>Esta podenca campanera fue utilizada en una rehala en Castilla, y durante esa etapa le cortaron las orejas y la cola, lo que unido al abandono la ha convertido en una perrita extraordinariamente desconfiada. Tuvo a sus cachorros en la calle, y fue recogida por una persona que consiguió ganarse su confianza y nos la trajo desde Ávila. Ahora que sus peques han encontrado buenos hogares, se recupera con nosotras y está aprendiendo a ser perro de verdad: aprende a recibir caricias, a jugar con otros perros, a caminar con corrrea... ¿Querrías ayudarla a aprender lo que es un verdadero hogar?</p>
```
**XPATH**
```python
PROTECTORA_APADAN_PET_DESCRIPTION = "//fieldset/following-sibling::p/text()"
```

**Python Code**
```python
pet['description'] = response.xpath(PROTECTORA_APADAN_PET_DESCRIPTION).get()
```
