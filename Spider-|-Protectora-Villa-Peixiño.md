# Protectora Villa Peixiño
Last Edit: [Saúl Eiros](https://github.com/SaulEiros) - commit [8816d26](8816d264ac3bfe18c1c8a96e0a5bf8937ed4c1d0)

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

Some pets have the status 'adoptada' or 'preadoptada'. This data can't be found on the pet page, so I need to catch this information for this page, before to route to the pet info page. 

```python
def parse_pets_urls(self, response):
    ...

     for url in pet_urls:
            status = None

            adopted = url.xpath('a[@class="adoptada"]').get()
            if (adopted != None):
                status = 'adopted'
            
            pre_adopted = url.xpath('a[@class="preadoptada"]').get()
            if (pre_adopted != None):
                status: 'preadopted'
            
            pet_page = url.xpath('a').attrib['href']
            
            request = scrapy.Request(self.base_url + pet_page, callback= self.parse_pet_info)
            request.cb_kwargs['status'] = status

            yield request 
```

### Fetching the Pet data
![Pet Page](https://i.imgur.com/ox5Ljsp.png)

```html
<div class="pet-single-info animate-onscroll">

    <div class="row">
        <div class="col-md-5">

            <!--<h6 class="pet-name"></h6>-->
            <ul class="pet-info-list">
                <li><span>Nombre:</span>GRUMPY</li>
                <li><span>Tipo:</span>Gato</li>
                <li><span>Sexo:</span>Hembra</li>


            ...

        </div>
    </div>

</div>
```

Once navigated to a Pet page, I can retrieve the information with accessing the list of items. Due to this list is not allways complete, the data is not always retrieve in the same position. In order do pass over this, I check manually al the attributes of the page.

```python
def parse_pet_info(self, response, status):
        #img = response.xpath('//a[@data-fancybox=""]/img').attrib['src']

        #keys = response.xpath('//ul[@class="pet-info-list"]//span/text()').extract()
        data = response.xpath('//ul[@class="pet-info-list"]/li')

        pet = Pet()

        for index, value in enumerate(data):
            if index == len(data) - 1:
                break
            
            field = value.xpath('span/text()').get()
            
            if (field == 'None'):
                field = None

            contain = value.xpath('text()').get()

            self.write_pet(pet, field, contain)
```

```python
def write_pet(self, pet, field, contain):
        if (field == 'Nombre:'):
            pet['name'] = contain
        elif (field == 'Tipo:'):
            return
        elif (field == 'Sexo:'):
            pet['sex'] = contain
        elif (field == 'Nacimiento:'):
            pet['born_date'] = contain
        elif (field == 'Edad:'):
            return
        elif (field == 'Peso:'):
            pet['adult_weight'] = contain
        elif (field == 'Esterilizado:'):
            return
        elif (field == 'Chip:'):
            return
        elif (field == 'Vacunado:'):
            return
        elif (field == 'Observaciones:'):
            return
```

## Further Work
Further work may be adapt the Pet model and retrieve all the possible data required for the model.