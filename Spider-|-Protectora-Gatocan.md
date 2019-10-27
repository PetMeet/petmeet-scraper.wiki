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

**XPATH**

```python
PROTECTORA_GATOCAN_PAGE_DETAILS_LINK_XPATH = "//a[@class='enDatosAnimal']/@href"
```

**Python Code**

```python
def parse_pet_urls(self, response):
    pet_urls = response.xpath(PROTECTORA_GATOCAN_PAGE_DETAILS_LINK_XPATH).getall()

    for url in pet_urls:
        yield scrapy.Request('/'.join([self.base_url, url]), callback=self.parse_pet_info,
                             meta={'pet_type': get_pet_type(response.url)})
```

### Fetching the Pet data

```html
<table class="tbDatosAnimal">
    <tbody>
    <tr>
        <td class="tdDatosAnimal"><b>Nome:</b>&nbsp;Marcos</td>
    </tr>
    <tr>
        <td class="tdDatosAnimal"><b>Raza:</b>&nbsp;Cruce de Siamés</td>
    </tr>
    <tr>
        <td>
            <table cellpadding="0" cellspacing="0">
                <tbody>
                <tr>
                    <td style="padding-bottom: 4px;padding-top: 0px;" class="tdDatosAnimal"><b>Sexo:</b>&nbsp;Macho</td>
                    <td class="tdDatosAnimal">&nbsp;&nbsp;&nbsp;&nbsp;<b>Esterilizado/a:</b>&nbsp;Non</td>
                </tr>
                </tbody>
            </table>
        </td>
    </tr>
    <tr>
        <td class="tdDatosAnimal"><b>Data&nbsp;Nac.&nbsp;Aproximada:</b>&nbsp;10/09/2019</td>
    </tr>
    <tr>
        <td class="tdDatosAnimal"><b>Descripción:</b>&nbsp;</td>
    </tr>
    <tr>
        <td class="tdDatosAnimal" style="text-align:justify;">Son un gatiño tremendamente guapo e cariñoso que busca un
            bo fogar<br>
            <br>
        </td>
    </tr>
    <tr>
        <td class="tdDatosAnimal" style="text-align:justify;">Máis fotos e información en:&nbsp;<a
                href="http://gatocan.forosactivos.net/t4340-marcos#17408"
                target="target=&quot;_blank&quot;">Marcos_Foro</a></td>
    </tr>
    </tbody>
</table>
```

The pet data is inside a table ```<table class="tbDatosAnimal">```. The interesting data for us belongs to the columns ```td class='tdDatosAnimal'```.

**XPATH**

```python
PROTECTORA_GATOCAN_PET_DATA_XPATH = "//table[@class='tbDatosAnimal']//tr//td[@class='tdDatosAnimal']/text()"
```

** Python Code**

```python
def parse_pet_info(self, response):

    data = [d.replace(u'\xa0', '').strip() for d in response.xpath(PROTECTORA_GATOCAN_PET_DATA_XPATH).getall()]

    pet = Pet()

    pet['name'] = data[0]
    pet['pet_type'] = response.meta['pet_type']
    pet['picture'] = get_pet_picture_url(self.base_url, response)
    pet['breed'] = data[1]
    pet['sex'] = get_pet_sex(data[2])
    pet['born_date'] = data[5] if pet['pet_type'] == 'CAT' else data[8]
    pet['dangerous'] = '-'
    pet['adopted'] = '-'
    pet['resource_url'] = response.url
    pet['animal_shelter'] = PROTECTORA_GATOCAN_NAME
    pet['animal_shelter_location'] = PROTECTORA_GATOCAN_LOCATION
    pet['description'] = data[7] if pet['pet_type'] == 'CAT' else data[10]

    yield pet
```