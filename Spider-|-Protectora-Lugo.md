# Protectora Lugo
Last Edit: [Bruno López](https://github.com/brunoLPZ)

Spider of web: [protectoralugo.org](http://www.protectoralugo.org/)

File: Not in master yet.

![Status](https://img.shields.io/badge/status-In%20Development-yellow?style=for-the-badge)

## General Information
### Dependencies
```python
import scrapy
import re

from protectoras_scrap.spiders.constants import *
from protectoras_scrap.models.Pet import Pet
```

### Spider Info
```python
name = 'protectora_lugo_spider'
allowed_domains = ['www.protectoralugo.org']
base_url = 'http://www.protectoralugo.org'
start_urls = ['http://www.protectoralugo.org/templates/jt001_j25/html/com_wrapper/wrapper/adopciones.php?username=&email=&nombreusuario=&password=&pruebas='] 
```

## Scraper
### Navigation
![Page Navigation Index](https://i.imgur.com/hwO4R0P.png)

```html
<table class="paginacion">
    <tbody>
        <tr>
            <td><b><span style="color: #3f9a13;">316 &nbsp;Resultados</span></b><br><span style="color: #555555;">Página
                    <b>1</b> de <b>36</b><br>Desde el <b>1</b> hasta el <b>9</b></span></td>
            <td class="paginator"><span id="pagina_actual" class="paginator">1</span> |
                <a class="paginator"
                    href="/templates/jt001_j25/html/com_wrapper/wrapper/adopciones.php?username=&amp;email=&amp;nombreusuario=&amp;password=&amp;pruebas=&amp;_pagi_pg=2">2</a>
                |
                <a class="paginator"
                    href="/templates/jt001_j25/html/com_wrapper/wrapper/adopciones.php?username=&amp;email=&amp;nombreusuario=&amp;password=&amp;pruebas=&amp;_pagi_pg=3">3</a>
                |
                <a class="paginator"
                    href="/templates/jt001_j25/html/com_wrapper/wrapper/adopciones.php?username=&amp;email=&amp;nombreusuario=&amp;password=&amp;pruebas=&amp;_pagi_pg=4">4</a>
                |
                <a class="paginator"
                    href="/templates/jt001_j25/html/com_wrapper/wrapper/adopciones.php?username=&amp;email=&amp;nombreusuario=&amp;password=&amp;pruebas=&amp;_pagi_pg=5">5</a>
                |
                <a class="paginator"
                    href="/templates/jt001_j25/html/com_wrapper/wrapper/adopciones.php?username=&amp;email=&amp;nombreusuario=&amp;password=&amp;pruebas=&amp;_pagi_pg=2">Siguiente
                    »
                </a>
                |
                <a class="paginator"
                    href="/templates/jt001_j25/html/com_wrapper/wrapper/adopciones.php?username=&amp;email=&amp;nombreusuario=&amp;password=&amp;pruebas=&amp;_pagi_pg=36">Última
                    »»
                </a>
            </td>
        </tr>
    </tbody>
</table>
```

Navigation in this page is quite simple, we just pick the current page which is the only ```<span>``` tag inside the paginator and then we look for the next sibling. If there isn't any more siblings we have reached the last page.

**XPATH**
```python
PROTECTORA_LUGO_PAGE_LINK_XPATH = "/html/body/table[@class='paginacion'][1]/tr/td[@class='paginator']/span/following::a[1]/@href"
```

**Python Code**
```python
def get_next_page(self, response):
        return response.xpath(PROTECTORA_LUGO_PAGE_LINK_XPATH).get()
```

### Fetching the list items
![List items](https://i.imgur.com/UKzmOLr.png)

```html
<tr>
    <td>
        <div class="box_listado"><a
                href="http://www.protectoralugo.org/index.php?option=com_content&amp;view=article&amp;id=67&amp;ref=14322&amp;especie=FELINA&amp;nombre_animal=RABUDA&amp;pagina=1"
                target="_parent" "="">
                ...
            </a>
        </div>
    </td>
    <td>
        <div class="box_listado"><a
                href="http://www.protectoralugo.org/index.php?option=com_content&amp;view=article&amp;id=67&amp;ref=14320&amp;especie=CANINA&amp;nombre_animal=FUSCA&amp;pagina=1"
                target="_parent" "="">
                ...
            </a>
        </div>
    </td>
    <td>
        <div class="box_listado"><a
                href="http://www.protectoralugo.org/index.php?option=com_content&amp;view=article&amp;id=67&amp;ref=14321&amp;especie=FELINA&amp;nombre_animal=ROMI&amp;pagina=1"
                target="_parent" "="">
                ...
            </a>
        </div>
    </td>
</tr>
```

Quite simple process again, every ```<tr>``` inside the main table has a ```<div class="box_listado">``` that contains the ```<a>``` tag with the url that we need. We just need to search for those divs with that specific class and then we will get the urls.

**XPATH**
```python
PROTECTORA_LUGO_PAGE_DETAILS_LINK_XPATH = "//div[@class='box_listado']/a/@href"
```

**Python Code**
```python
pet_urls = response.xpath(PROTECTORA_LUGO_PAGE_DETAILS_LINK_XPATH).getall()
        
        for url in pet_urls:
            yield scrapy.Request(url, callback=self.parse_pet_info)
```

### Fetching the Pet data

![Pet data](https://i.imgur.com/LEr7TNF.png)

```html
<div class="item-page">
    <div>...</div>
    <div>...</div>
    <div style="width: 300px">
        Historia&nbsp;<b>14322</b><br>Nombre&nbsp;<b>RABUDA</b><br>Raza&nbsp;<b>Europeo</b><br>Sexo&nbsp;<b>Hembra</b><br>Fecha
        de nacimiento&nbsp;<b>05/12/2018</b><br>Potencialmente peligroso&nbsp;<b>NO</b><br>Adoptable desde
        el&nbsp;<b>25/10/2019</b><br>Aptitud&nbsp;<b>Compañía</b><br>Peso adulto&nbsp;<b>hasta 5 kg.</b><br></div>
   <div>...</div>
</div>
```

Quite easy again, the data is wrapped inside a ```div class="item-page">``` tag that contains the desired data. The pet informatiojn is inside the 7th div and the relevant elements appear inside the ```<b>``` tags. Once we have this information we just need to adapt it a little bit to match model specification.

**XPATH**
```python
PROTECTORA_LUGO_PET_DATA_XPATH = "//div[@class='item-page']/div[7]/b/text()"
```

**Python Code**
```python

data = response.xpath(PROTECTORA_LUGO_PET_DATA_XPATH).getall()

        pet = Pet()

        pet['name'] = data[1]
        pet['pet_type'] = self.__get_pet_type(response)
        pet['picture'] = self.__get_pet_picture_url(response)
        pet['breed'] = data[2]
        pet['sex'] = self.__get_pet_sex(data[3])
        pet['born_date'] = data[4]
        pet['dangerous'] = self.__is_pet_dangerous(data[5])
        pet['adopted'] = self.__is_pet_adopted(response)
        pet['resource_url'] = response.url
        pet['animal_shelter'] = PROTECTORA_LUGO_NAME
        pet['animal_shelter_location'] = PROTECTORA_LUGO_LOCATION 
        pet['description'] = ''
```