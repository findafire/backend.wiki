# API v1

## Requests available

### Get all fire places

`http://api.findafire.org/v1/fire_places?param1=value1&param2=value2&...`

#### Params available

* `from_date=2015-01-01` — Get all fire places starting this day.
* `to_date=2015-02-01` — Get all fire places before this day.
* `country_code=UA` — Get fire places only for selected country. // would be available later

#### Response
```json
{ "fire_places":
  {
    "2015-01-01": {
      "1": {
        "type": "Feature",
        "geometry": {
          "type": "Polygon",
          "coordinates": [[[30, 10], [40, 40], [20, 40], [10, 20], [30, 10]]]
        },
        "properties": {
          "id": 1,
          "area": 23.05,
          "danger_level": "low"
        }
      },
      "2": {
        ...
      } 
    },
    "2015-01-02": {
       ...
    },
    "2015-01-03": {
       ...
    }
  },

  "meta": {
    "from_date": "2015-01-01",
    "to_date": "2015-01-03",
    "country_code": null,
    "number_of_records": 1234
  }
}
```

### Get all fires

Fires area grouped fire places, base on their place & duration.
Each Fire have polygon and additional date for each date of it existence.

This part of API would be available later.