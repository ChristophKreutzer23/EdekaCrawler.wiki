# EdekaCrawler

## Edeka API

The Edeka website uses an internal API to get the offers. The call is a GET request to **https://www.edeka.de/eh/service/eh/offers** which takes the arguments marketId and limit. A call for Edeka Kessler in Eppelborn-Wiesbach looks like this:

**https://www.edeka.de/eh/service/eh/offers?marketId=96229&limit=1000000**

The JSON returned look something like this:

```json
[
  {
    "angebotid": 2651672,
    "externeid": null,
    "titel": "Gut & Günstig Gurken",
    "preis": 0.39,
    "beschreibung": "aus Spanien oder den Niederlanden, Klasse I, St&uuml;ck",
    "punkte_deutschlandcard": "0",
    "zusatztext": "Abgabe der Angebote nur in haushaltsüblichen Mengen, solange der Vorrat reicht. Nur in teilnehmenden Märkten. Irrtum vorbehalten. Alle Preise sind in Euro inkl. Mwst angegeben. Artikelangabe ohne Deko. EDEKA Handelsgesellschaft Südwest mbH, Edekastraße 1, 77656 Offenburg",
    "bild_web90": "https://offer-images.api.edeka/53c69cb0-f23e-46c3-ba6d-b17096dfec52_028_iq_1.jpg",
    "bild_web130": "https://offer-images.api.edeka/2634bcd1-4151-4d0f-8ae2-cf5094dfb52b_028_iq_1.jpg",
    "bild_app": "https://offer-images.api.edeka/582ea3c5-cc5c-41bb-8178-baa24816b01b_028_iq_1.jpg",
    "warengruppe": "Obst & Gemüse",
    "warengruppeid": 4,
    "kriterien": [
      {
        "id": 4,
        "name": "Superknüller",
        "schieneTyp": "E"
      }
    ],
    "sonderkennzeichen": [
      {
        "bild": "https://offer-images.api.edeka/8e8f48f9-2c40-4332-83ed-2581fdbc1e7f_gut___guenstig_rgb2.jpg"
      }
    ],
    "zutaten": null,
    "nachlass": null,
    "genussplus": null,
    "basicPrice": null,
    "national": false,
    "gueltig_bis": 1588370400000
  }
]
```

## Sending the data to the messaging profile

The information will be send as JSON data, the general definition of what will be sent can be found [here](https://github.com/ChristophKreutzer23/WeeklySupermarketOffers/wiki/Scraper).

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
  "quantity": {
    "totalAmount": 1,
    "amount": 1,
    "unit": "piece"
  },
  "category": "Molkerei & Käse",
  "image": "https://offer-images.api.edeka/7beac3d6-64b4-4236-af35-a8ea8eaf3ab9_RS6277_4002334113032_Bauer_DGB_250g_SortimentRot_Kirsche_RGB_high.jpg"
}

```