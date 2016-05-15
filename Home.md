# Prerequisites

```bash
1. Installation of Scala, SBT (Simple Build Tool), Redis and MongoDB
2. Copy config.properties.dist to config.properties and update the config for redis, mongodb and app
3. sbt compile (To compile the project)
4. sbt run (Port to be configured to 5000 for following examples)
```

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

```bash
rule_id2 = Discount of 15% for brands Nokia and LG in Bangalore and Mysore over verticals mobile and tablet with a boost 1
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
rule_id3 = General discount of 5% for all mobiles without any region specification with a boost of 0.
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

```bash
rule_id4 = Special discount of 12% on product id PRO1234567890 in Bangalore and Mysore with a boost 2
http://localhost:5000/rules
{
    "name": "Samsung Special",
    "description": "Samsung Special",
    "version": "0.0.1",
    "owner": "sudan",
    "boost": 2,
    "discount": 12,
    "is_active": false,
    "properties": {},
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
        "verticals": ["mobile"],
        "product_ids": ["PRO1234567890"]
    }
}
```

```bash
rule_id5 = Discount of 17% on brands Nike and Puma in Bangalore and Hyberabad over verticals t-shirts,shoes and socks with a boost 0
http://localhost:5000/rules [POST request]
{
    "name": "Clothing",
    "description": "Clothing Brands",
    "version": "0.0.1",
    "owner": "sudan",
    "boost": 0,
    "discount": 17,
    "is_active": false,
    "properties": {
        "brand": ["Nike", "Puma"]
    },
    "region_list": {
        "countries": ["India"],
        "states": ["Karnataka", "Andhra Pradesh"],
        "cities": ["Bangalore", "Hyderabad"],
        "areas": [],
        "pincodes": []
    },
    "category_list": {
        "main_categories": ["Clothing"],
        "sub_categories": [],
        "verticals": ["t-shirts", "shoes", "socks"],
        "product_ids": []
    }
}
```

```bash
rule_id6 = General discount of 5% for all products in Maharastra with a boost 0
http://localhost:5000/rules [POST request]
{
    "name": "General",
    "description": "Others",
    "version": "0.0.1",
    "owner": "sudan",
    "boost": 0,
    "discount": 5,
    "is_active": false,
    "properties": {},
    "region_list": {
        "countries": [],
        "states": ["Maharastra"],
        "cities": [],
        "areas": [],
        "pincodes": []
    },
    "category_list": {
        "main_categories": [],
        "sub_categories": [],
        "verticals": [],
        "product_ids": []
    }
}
```

# Creating Some Campaigns

```bash
campaign_id1
http://localhost:5000/campaigns [POST request]
{
    "rule_ids": ["rule_id1", "rule_id2", "rule_id3", "rule_id4", "rule_id6"],
    "start_date": "2016-02-03",
    "end_date": "2016-02-04",
    "relationships": ["rule_id4 and rule_id6"]
}
Combine rule_id4 and rule_id6 to get sum of discounts

campaign_id2
http://localhost:5000/campaigns [POST request]
{
    "rule_ids": ["rule_id5"],
    "start_date": "2016-02-04",
    "end_date": "2016-02-05",
    "relationships": []
}
```

# Creating a sale and starting it

```bash
sale_id1 = 
http://localhost:5000/sales [POST request]
{
    "campaign_ids": ["campaign_id1", "campaign_id2"]
}
```

```bash
Starting the sale
http://localhost:5000/sales/{sale_id1}/start [POST request]
```

# Lets try out examples

```bash
http://localhost/discount [POST request]

{
    "region": {
        "country": "",
        "state": "",
        "city": "",
        "area": "",
        "pincode": ""
    },
    "category": {
        "main_category": "",
        "sub_category": "",
        "vertical": "",
        "product_id": ""
    },
    "properties": {}
}

region, category and properties are empty. So discount is 0
Discount : 0.0

{
    "region": {
        "country": "India",
        "state": "",
        "city": "",
        "area": "",
        "pincode": ""
    },
    "category": {
        "main_category": "",
        "sub_category": "",
        "vertical": "",
        "product_id": ""
    },
    "properties": {}
}

No generic rule applied for country:India . So discount is 0
Discount : 0.0

{
    "region": {
        "country": "India",
        "state": "Karnataka",
        "city": "",
        "area": "",
        "pincode": ""
    },
    "category": {
        "main_category": "",
        "sub_category": "",
        "vertical": "",
        "product_id": ""
    },
    "properties": {}
}

No generic rule applied for state: Karnataka. So discount is 0
Discount : 0.0

{
    "region": {
        "country": "India",
        "state": "Kerala",
        "city": "",
        "area": "",
        "pincode": ""
    },
    "category": {
        "main_category": "",
        "sub_category": "",
        "vertical": "",
        "product_id": ""
    },
    "properties": {}
}

No generic rule applied for state: Kerala. So discount is 0
Discount : 0.0

{
    "region": {
        "country": "",
        "state": "",
        "city": "",
        "area": "",
        "pincode": ""
    },
    "category": {
        "main_category": "",
        "sub_category": "",
        "vertical": "mobile",
        "product_id": ""
    },
    "properties": {}
}

Generic rule is applied for vertical mobile in rule_id3. So discount is 5
Discount : 5.0

{
    "region": {
        "country": "",
        "state": "",
        "city": "",
        "area": "",
        "pincode": ""
    },
    "category": {
        "main_category": "",
        "sub_category": "",
        "vertical": "mobile",
        "product_id": ""
    },
    "properties": {"brand": "Samsung"}
}

Generic rule is applied for vertical mobile in rule_id3 and no rule applied specific to brand Samsung.(with region is included in rule_id1 but cannot be used here since region filter is empty here). So discount is 5
Discount : 5.0

{
    "region": {
        "country": "",
        "state": "",
        "city": "Bangalore",
        "area": "",
        "pincode": ""
    },
    "category": {
        "main_category": "",
        "sub_category": "",
        "vertical": "mobile",
        "product_id": ""
    },
    "properties": {"brand": "Samsung"}
}

Filter matches rule_id1 giving discount 10
Discount : 10

{
    "region": {
        "country": "",
        "state": "",
        "city": "Bangalore",
        "area": "",
        "pincode": ""
    },
    "category": {
        "main_category": "",
        "sub_category": "",
        "vertical": "tablet",
        "product_id": ""
    },
    "properties": {"brand": "Samsung"}
}

Filter matches rule_id1 giving discount 10
Discount : 10

{
    "region": {
        "country": "",
        "state": "",
        "city": "Bangalore",
        "area": "",
        "pincode": ""
    },
    "category": {
        "main_category": "",
        "sub_category": "",
        "vertical": "mobile",
        "product_id": "PRO1234567890"
    },
    "properties": {"brand": "Samsung"}
}

Filter matches rule_id4 giving discount 12. Brand is excluded when product id is mentioned specifically.
Discount : 12

{
    "region": {
        "country": "",
        "state": "",
        "city": "Bangalore",
        "area": "",
        "pincode": ""
    },
    "category": {
        "main_category": "",
        "sub_category": "",
        "vertical": "mobile",
        "product_id": "PRO1234567890"
    },
    "properties": {}
}

Filter matches rule_id4 giving discount 12.
Discount : 12

{
    "region": {
        "country": "",
        "state": "",
        "city": "Bangalore",
        "area": "",
        "pincode": ""
    },
    "category": {
        "main_category": "",
        "sub_category": "",
        "vertical": "shoes",
        "product_id": ""
    },
    "properties": {}
}

Matches rule_id5
Discount : 17

{
    "region": {
        "country": "",
        "state": "",
        "city": "Bangalore",
        "area": "",
        "pincode": ""
    },
    "category": {
        "main_category": "",
        "sub_category": "",
        "vertical": "mobile",
        "product_id": ""
    },
    "properties": {"brand": "LG"}
}

Matches rule_id2
Discount : 15

{
    "region": {
        "country": "",
        "state": "Maharastra",
        "city": "",
        "area": "",
        "pincode": ""
    },
    "category": {
        "main_category": "",
        "sub_category": "",
        "vertical": "",
        "product_id": "PRO1234567890"
    },
    "properties": {}
}

Matches rule_id4(12) and rule_id6(5) and they have a composition rule defined in campaign_id1 giving discount of 12+5 = 17
Discount : 17
```