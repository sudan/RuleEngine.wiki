# Creating Some Rules

```bash
rule_id1 = Discount of 10% for Samsung brand with white color in cities Bangalore and Trivandrum on verticals mobile and tablet with boost 1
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