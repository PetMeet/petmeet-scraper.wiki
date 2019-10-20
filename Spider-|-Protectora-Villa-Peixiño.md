# Protectora Vilagarcia
Last Edit: [Saúl Eiros](https://github.com/SaulEiros) - commit [40e6edb](40e6edb0e1dda5950a78744243feba3a5d20d770)

Spider of web: [villapeixiño.es](https://villapeixiño.es/)

File: Not in master yet.

![Status](https://img.shields.io/badge/status-In%20Development-yellow?style=for-the-badge)

## General Information
### Dependencies
```python
import scrapy
from protectoras_scrap.models.Pet import Pet
```

### Spider Info
```python
name = 'protectora_villa_peixiño'
allowed_domains = ['xn--villapeixio-beb.es']
start_urls = ['https://villapeixiño.es/adopciones']
base_url = 'https://villapeixiño.es/'
```

## Scraper
### Navigation
This page dont have an Index of page, all the pets are loading on a single page.

### Fetching the list items
![Pet List](https://i.imgur.com/sUFAkW0.png)

Pet list:
```html
<div class="media-items pet-adopt row" id="MixItUp181D02">
    <div class="col-lg-3 col-md-4 col-sm-6 mix category-Perro" data-ageorder="3" data-genderorder="1" data-sizeorder="1"
        style="display: inline-block; height: 516px;">...</div>

    <div class="col-lg-3 col-md-4 col-sm-6 mix category-Perro" data-ageorder="1" data-genderorder="1" data-sizeorder="1"
        style="display: inline-block; height: 516px;">...</div>

    <div class="col-lg-3 col-md-4 col-sm-6 mix category-Perro" data-ageorder="4" data-genderorder="1" data-sizeorder="1"
        style="display: inline-block; height: 516px;">...</div>  

    ...
    
</div>
```

For retrieve the pet list I focus on the class of the items of the pet lists and retrieve the pet image info.

```html
<div class="pet-image">
    <a href="adopciones/perros/nara" title="Nara - Perros en adopción">
        <img src="includes/img-inc.php?ruta=../img/peixinos/&amp;nombreImagen=nara.jpg&amp;tipoW=Fija&amp;tipoH=Fija&amp;wThumb=255&amp;hThumb=255&amp;recorteW=Si&amp;recorteH=Si&amp;deformarH=No&amp;deformarW=No" alt="Nara - Perros en adopción">
</a>
<a class="adoptada" href="adopciones/perros/nara"></a>
</div>
```

```python
def parse_pets_urls(self, response):
        pet_urls = response.xpath('//div[contains (@class, "col-lg-3 col-md-4 col-sm-6 mix")]//div[@class="pet-image"]')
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