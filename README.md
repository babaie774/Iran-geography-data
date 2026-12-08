# Iran Geography Data

This repository contains provinces, cities and neighborhoods of Iran in JSON format, each with a center point. The data can be used for a variety of purposes, such as geospatial analysis, location-based services, or demographic studies.

## File Overview

| File | Records | Fields |
|------|---------|--------|
| `provinces.json` | 31 provinces | `id`, `name`, `slug`, `parent`, `point` |
| `city.json` | 385 cities | `id`, `name`, `slug`, `parent` (province `id`), `isProvince`, `point` |
| `neighborhoods.json` | 1084 neighborhoods | `value` (id), `display` (name), `slug`, `cityId` (city `id`), `point` |

`point` is `{ "latitude": number, "longitude": number }`. Names are in Persian. City ids are unique inside `city.json`.

### Coordinates

Points are taken from [OpenStreetMap](https://www.openstreetmap.org/copyright) and rounded to six decimals:

- **Provinces**: all 31. A province's point is the point of its capital city.
- **Cities**: 370 of 385, matched by name, province and place type.
- **Neighborhoods**: 864 of 1084, matched by name inside their city.

The other 15 cities and 220 neighborhoods had no reliable match and keep an older, unverified point. Corrections are welcome.

Neighborhoods are available for eight cities: Tehran (339), Isfahan (200), Shiraz (173), Mashhad (146), Karaj (86), Rasht (59), Tabriz (45) and Qom (36).

## Features
- **Three levels**: province, city and neighborhood, linked by `parent` and `cityId`.
- **JSON Format**: Easy-to-use, human-readable, and compatible with most programming languages and tools.
- **Geographical Information**: A center point for every record. Boundaries are not included.

## Usage

### Prerequisites
To use the data, you'll need basic knowledge of JSON and access to tools or programming languages that can parse JSON, such as:
- Python
- JavaScript
- R
- GIS software like QGIS or ArcGIS

### Accessing the Data
Clone this repository to your local machine:
```bash
git clone https://github.com/babaie774/Iran-geography-data.git
```

Navigate to the file location:
```bash
cd Iran-geography-data
```

### Sample Usage
#### Python Example
```python
import json

def load(name):
    with open(name, 'r', encoding='utf-8') as file:
        return json.load(file)

cities = load('city.json')
neighborhoods = load('neighborhoods.json')

# Example: Print all neighborhoods of a city
city = next(c for c in cities if c['slug'] == 'tehran')
for neighborhood in neighborhoods:
    if neighborhood['cityId'] == city['id']:
        print(neighborhood['display'])
```

#### JavaScript Example
```javascript
const provinces = require('./provinces.json');
const cities = require('./city.json');

// Example: Filter cities by province
const province = provinces.find(p => p.slug === 'tehran-province');
const filtered = cities.filter(c => c.parent === province.id);
console.log(filtered.map(c => c.name));
```

### GIS Software
The files are plain JSON, not GeoJSON. Convert each record's `point` to a GeoJSON `Point` feature for use in GIS applications such as QGIS or ArcGIS.

## Contributing
Contributions to enhance the data or add new features are welcome! Please follow these steps:
1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Commit your changes and push them to your fork.
4. Open a pull request with a detailed description of your changes.

## License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for more details.

Coordinates are © OpenStreetMap contributors and are available under the [Open Database License](https://opendatacommons.org/licenses/odbl/). If you use them, credit OpenStreetMap.

## Acknowledgments
Special thanks to contributors who have helped curate and maintain this dataset.

---

### Contact
For questions, suggestions, or issues, please open an [issue](https://github.com/babaie774/Iran-geography-data/issues) or contact the repository owner.

---

Enjoy exploring Iran's neighborhoods with this dataset!
