# EdekaCrawler

## ~~Scraping the data~~ **DEPRECATED -- USE API**

The Edeka website shows offers for the different stores. The following screenshots show, where the information can be extracted:

### Name of the store as well as the period of validity of all items

![](https://github.com/ChristophKreutzer23/EdekaCrawler/blob/master/documentation/nameAndValidity.png)


### Category

![](https://github.com/ChristophKreutzer23/EdekaCrawler/blob/master/documentation/category.png)

### Single Item

![](https://github.com/ChristophKreutzer23/EdekaCrawler/blob/master/documentation/SingleItem.png)

## Edeka API

The Edeka website uses an internal API to get the offers. The call is a GET request to **https://www.edeka.de/eh/service/eh/offers** which takes the arguments marketId and limit. A call for Edeka Kessler in Eppelborn-Wiesbach looks like this:

**https://www.edeka.de/eh/service/eh/offers?marketId=96229&limit=1000000**

The JSON returned look something like this:

```json
[{
    "angebotid": 2651660,
    "externeid": null,
    "titel": "Kitekat Katzennahrung",
    "preis": 0.39,
    "beschreibung": "verschiedene Sorten, 400-g-Dose, (1 kg = € 0,98)",
    "punkte_deutschlandcard": "0",
    "zusatztext": "Abgabe der Angebote nur in haushaltsüblichen Mengen, solange der Vorrat reicht. Nur in teilnehmenden Märkten. Irrtum vorbehalten. Alle Preise sind in Euro inkl. Mwst angegeben. Artikelangabe ohne Deko. EDEKA Handelsgesellschaft Südwest mbH, Edekastraße 1, 77656 Offenburg",
    "bild_web90": "https://offer-images.api.edeka/bc392fe2-3a2a-4b54-91ed-0fa2fd300c05_4008429039546.jpg",
    "bild_web130": "https://offer-images.api.edeka/83ada178-bb78-4c63-9171-bb1d82c301db_4008429039546.jpg",
    "bild_app": "https://offer-images.api.edeka/677be008-ac5d-4f38-a526-908631fed722_4008429039546.jpg",
    "warengruppe": "Tiernahrung",
    "warengruppeid": 12,
    "kriterien": [
    {
    "id": 4,
    "name": "Superknüller",
    "schieneTyp": "E"
    }
    ],
    "sonderkennzeichen": null,
    "zutaten": null,
    "nachlass": null,
    "genussplus": null,
    "basicPrice": "1 kg = € 0,98",
    "national": false,
    "gueltig_bis": 1588370400000
    }
]
```

## Sending the data to the messaging profile

The information will be send as JSON data:

```json
{
    "name": "Gut & Günstig Gurken",
    "price": 39,
    "valid": {
        "from": 1587808800,
        "to": 1588370400
    },
    "basePrice": {
        "amount": 39,
        "unit": "piece"
    },
    "description": "aus Spanien oder den Niederlanden, Klasse I, St&uuml;ck"
    ,"quantity": {
        "amount": 1,
        "unit": "piece"
    },
    "category": "Molkerei & Käse",
    "image": "https://offer-images.api.edeka/7beac3d6-64b4-4236-af35-a8ea8eaf3ab9_RS6277_4002334113032_Bauer_DGB_250g_SortimentRot_Kirsche_RGB_high.jpg"
}
```