# Protectora Lugo
Last Edit: [Bruno López](https://github.com/brunoLPZ) - commit []()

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

```python
PROTECTORA_LUGO_PAGE_LINK_XPATH = "/html/body/table[@class='paginacion'][1]/tr/td[@class='paginator']/span/following::a[1]/@href"

def get_next_page(self, response):
        return response.xpath(PROTECTORA_LUGO_PAGE_LINK_XPATH).get()
```

### Fetching the list items
![List items](https://i.imgur.com/UKzmOLr.png)

