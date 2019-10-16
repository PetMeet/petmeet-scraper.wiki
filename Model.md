# Pet model
Last Edit: [Bruno López](https://github.com/brunoLPZ) - commit []()

![Status](https://img.shields.io/badge/status-In%20Development-yellow?style=for-the-badge)

***

This is the base model definition used for Pets.

```python
class Pet(scrapy.Item):
    
    name = scrapy.Field()                      # Pet name
    type = scrapy.Field()                      # Pet type (cat/dog)
    picture = scrapy.Field()                   # Pet picture, (url to the resource)
    breed = scrapy.Field()                     # Pet breed
    sex = scrapy.Field()                       # Pet sex (male/female)
    born_date = scrapy.Field()                 # Born date
    dangerous = scrapy.Field()                 # Pet is dangerous (True/False)
    adopted = scrapy.Field()                   # Pet is already adopted (True/False)
    resource_url = scrapy.Field()              # Url where the resource data is located
    animal_shelter = scrapy.Field()            # Name of animal shelter
    animal_shelter_location = scrapy.Field()   # Animal shelter location (Format to be determined)
    description = scrapy.Field()               # Description offered by the animal shelter
```

