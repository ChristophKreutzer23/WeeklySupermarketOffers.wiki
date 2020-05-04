# Scrapers

The scrapers get the important information from the different websites (supermarkets). The scrapers should return a list of items containing the following fields:
  - Name of the item
  - Price of the item in cents
  - Global Market Id
  - Period of validity of the item
  - Base price (price per kg, l, or similar)
  - Description
  - Size or quantatiy (if available)
  - Category (if available)
  - Image URL (if available)
  - Additional Info?


The returned JSON will look something like this:

```json
{
  "name": "Gut & Günstig Gurken",
  "price": 39,
  "marketId": 96229,
  "valid": {
    "from": 1587808800,
    "to": 1588370400
  },
  "basePrice": {
    "amount": 39,
    "unit": "piece"
  },
  "description": "aus Spanien oder den Niederlanden, Klasse I, St&uuml;ck",
  "quantity": [{
    "totalAmount": 1,
    "amount": 1, // can be something like 2 x 150-g
    "unit": "piece"
  }],
  "category": "Molkerei & Käse",
  "image": "https://offer-images.api.edeka/7beac3d6-64b4-4236-af35-a8ea8eaf3ab9_RS6277_4002334113032_Bauer_DGB_250g_SortimentRot_Kirsche_RGB_high.jpg"
}
```
**TODO**: This list will be extended as new requirements arise.