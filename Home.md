# Creating Some Rules

```bash
### rule_id1 = Discount of 10% for Samsung brand with white color in cities Bangalore and Trivandrum on verticals mobile and tablet with boost 1
http://localhost:5000/rules [POST request]
{
    "name": "Samsung",
    "description": "Samsung",
    "version": "0.0.1",
    "owner": "sudan",
    "boost": 1,
    "discount": 10,
    "is_active": false,
    "properties": {
        "brand": ["Samsung"],
        "color": ["White"]
    },
    "region_list": {
        "countries": ["India"],
        "states": ["Karnataka", "Kerala"],
        "cities": ["Bangalore", "Trivandrum"],
        "areas": [],
        "pincodes": []
    },
    "category_list": {
        "main_categories": ["Mobile & Accessories"],
        "sub_categories": [],
        "verticals": ["mobile", "tablet"],
        "product_ids": []
    }
}
```

```bash
### rule_id2 = Discount of 15% for brands Nokia and LG in Bangalore and Mysore over verticals mobile and tablet with a boost 1
http://localhost:5000/rules [POST request]
{
    "name": "Other brands",
    "description": "Other brands",
    "version": "0.0.1",
    "owner": "sudan",
    "boost": 1,
    "discount": 15,
    "is_active": false,
    "properties": {
        "brand": ["LG", "Nokia"]
    },
    "region_list": {
        "countries": ["India"],
        "states": ["Karnataka"],
        "cities": ["Bangalore", "Mysore"],
        "areas": [],
        "pincodes": []
    },
    "category_list": {
        "main_categories": ["Mobile & Accessories"],
        "sub_categories": [],
        "verticals": ["mobile", "tablet"],
        "product_ids": []
    }
}
```

```bash
### rule_id3 = General discount of 5% for all mobiles without any region specification with a boost of 0.
http://localhost:5000/rules [POST request]
{
    "name": "General Mobile",
    "description": "Other brands",
    "version": "0.0.1",
    "owner": "sudan",
    "boost": 0,
    "discount": 5,
    "is_active": false,
    "properties": {},
    "region_list": {
        "countries": [],
        "states": [],
        "cities": [],
        "areas": [],
        "pincodes": []
    },
    "category_list": {
        "main_categories": [],
        "sub_categories": [],
        "verticals": ["mobile", "tablet"],
        "product_ids": []
    }
```
