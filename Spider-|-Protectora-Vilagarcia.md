# Protectora Vilagarcia
Last Edit: [Saúl Eiros](https://github.com/SaulEiros) - commit [40e6edb](40e6edb0e1dda5950a78744243feba3a5d20d770)

Spider of web: [protectoravilagarcia.org](http://protectoravilagarcia.org/)

File: Not in master yet.

![Status](https://img.shields.io/badge/status-In%20Development-yellow?style=for-the-badge)

## General Information
### Dependencies
```python
import scrapy
import re
from protectoras_scrap.models.Pet import Pet
```

### Spider Info
```python
name = 'protectora_vilagarcia_spider.py'
allowed_domains = ['protectoravilagarcia.org']
base_url = 'http://protectoravilagarcia.org/'
start_urls = ['http://protectoravilagarcia.org/listado/']
```

## Scraper
### Navigation
![Page Navigation Index](https://i.imgur.com/dXbv1fO.png)

```html
<div class="contNavPaginado">
    <span class="navPaginado">
        <span class="conteoPaginador">Página 1 de 13 ¬</span>
        <strong>1</strong> 
        <a href="/listado.php?p=2">2</a>
        <a href="/listado.php?p=3">3</a> 
        ...
        <a href="/listado.php?p=2" title="Página siguiente">»</a>  
        <a href="/listado.php?p=13" title="Última página">Último</a> 
    </span>
</div>
```

Navigation trough this pages was a bit tricky. Pagination list is on the bottom of the list and has a list of buttons to change between the page index, go next, go back and go to the last page. 

In a first approach, I tried to get the next button getting it by his title property:

![Next Page Link](https://i.imgur.com/qiq4iRD.png)

```html
<a href="/listado.php?p=2" title="Página siguiente">»</a>
```

```python
def get_next_page(self, response):
    return response.xpath("//span[@class='navPaginado']/a[@title='Página siguiente']").attrib['href']
```

This approach was working apparently, but in the page 2 a issue (yet undiscovered why) was binding the next page to the first one.

In order to solve this I made a function to retrieve the total index of the page list, get a template of the next page URL and route to the next page manually. This fix works fine, but maybe it is improvable.

![Page Navigation Total Pages](https://i.imgur.com/zR9bX0A.png)

```html
<span class="conteoPaginador">Página 1 de 13 ¬ </span>
```

```python
index = 1
total_pages = None

...

def get_total_pages(self, response):
    last_url = response.xpath("//span[@class='navPaginado']/a[@title='Última página']").attrib['href']
    return int(re.search(r'\d+', last_url).group())
```

```python
def parse_pets_urls(self, response):

    if not (self.total_pages):
        self.total_pages = self.get_total_pages(response)

    ...

    if (self.index < self.total_pages ):
        self.index += 1 
        next_page = self.navigation_template + str(self.index) 
        yield scrapy.Request(self.base_url + next_page, callback = self.parse_pets_urls)
```

### Fetching the list items
![Pet List](https://i.imgur.com/NfwKugR.png)

Pet list:
```html
<div id="principal_contenidos"> 

    ...

    <div class="cuadro_listado cuad1">...</div>
    <div class="cuadro_listado cuad2">...</div>
    <div class="cuadro_listado cuad1">...</div>
    <div class="cuadro_listado cuad2">...</div>

    ...

</div>
```

For retrieve the pet list I pick all the `divs` with an anchor inside the `div` of the list. Then for every item retrieved, i search his `href` that is the link for the pet page.

```html
<div class="cuadro_listado cuad2">
    <a href="ficha/1977/">
        <img src="imas/animales/_1977/thumbnail.jpg" alt="Nacar" title="Nacar">
    </a>
    <h2>Nacar</h2>
    <strong class="estado estado2">en adopción</strong>
    <p>Edad: 5 meses  y  1 día</p>
    <p class="leer_completo">
        <a href="ficha/1977/">Ver a Nacar</a>
    </p>
    <hr class="limpia">
</div>
```

```python
def parse_pets_urls(self, response):
        
    ...
       
    pet_urls = response.xpath("//div[@id='principal_contenidos']/div/a")

    for url in pet_urls:
        pet_page = url.attrib['href']
        yield scrapy.Request(self.base_url + pet_page, callback = self.parse_pet_info)

    ...

```

### Fetching the Pet data
![Pet Page](https://i.imgur.com/ox5Ljsp.png)

```html
<div id="principal_contenidos"> 
   
    ...
    
    <strong class="estado estado2"><span>en adopción</span></strong>

    <dl>
        <dt class="ficha_tipo">Clase </dt>
	<dd class="ficha_tipo">Gato</dd>
	<dt class="ficha_nombre">Nombre:</dt>
	<dd class="ficha_nombre">Nacar</dd>
	<dt class="ficha_desde">Desde </dt>
	<dd class="ficha_desde">6-6-2019</dd>
	
        ...
	
    </dl>
            
    ...

</div>
```

Once navigated to a Pet page, I can retrieve the information with accessing the desired `<dt>` because they all are marked with an unique class.

```python
def parse_pet_info(self, response):
   
    ...
    
    pet = Pet()

    pet['name'] = response.xpath("//dd[@class='ficha_nombre']/text()").get()
    pet['breed'] = response.xpath("//dd[@class='ficha_raza']/text()").get()
    pet['sex'] = response.xpath("//dd[@class='ficha_sexo']/text()").get()
    pet['born_date'] = response.xpath("//dd[@class='ficha_nacimiento']/text()").get()
    pet['dangerous'] = None
    pet['aptitude'] = None
    pet['adult_weight'] = response.xpath("//dd[@class='ficha_peso']/text()").get()
```

## Further Work
Further work may be adapt the Pet model and retrieve all the possible data required for the model.