# Protectora Vilagarcia
Last Edit: [Saúl Eiros](https://github.com/SaulEiros) - commit [40e6edb](40e6edb0e1dda5950a78744243feba3a5d20d770)

State: In development.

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
        <span class="conteoPaginador">Página 1 de 13 ¬ 
        </span>
        <strong>1</strong> 
        <a href="/listado.php?p=2">2</a>
        <a href="/listado.php?p=3">3</a> 
        ...
        <a href="/listado.php?p=2" title="Página siguiente">»</a>  
        <a href="/listado.php?p=13" title="Última página">Último</a> 
    </span>
</div>
```


In this page, navigation was a bit trycky

