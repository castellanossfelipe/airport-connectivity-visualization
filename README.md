# Where Can You Go? Airport Connectivity Map

An interactive world map of commercial air travel. Every airport is a bubble sized and colored by how many routes leave it, so the world's hubs stand out at a glance.

**[Open the live map](https://castellanossfelipe.github.io/projects/airport-vis/index.html)**

![Bubble map of the world where each airport is a circle sized and colored by its number of routes](https://castellanossfelipe.github.io/images/airport-visualization.webp)

Built for a Data Visualization course at Davidson College (Spring 2025) by Felipe Castellanos Suárez and Charlie Ratliff.

## Features

- **Proportional symbol map:** bubble size and color show each airport's number of outgoing routes.
- **Connection-range filter:** a slider hides airports below a minimum number of routes, to focus on hubs.
- **Tooltips:** airport name, IATA code and route count on hover.
- **Accessibility:** colorblind-safe [ColorBrewer](https://colorbrewer2.org/) palette, a grayscale mode, ARIA labels, keyboard navigation between airports with the arrow keys, and fixes from a [WAVE](https://wave.webaim.org/) accessibility audit.

## Data

[OpenFlights](https://openflights.org/) data, via a [Kaggle compilation](https://www.kaggle.com/datasets/ahmadrafiee/airports-airlines-planes-and-routes-update-2024): 7,698 airports and 67,663 route records.

[`data/data_cleanup.py`](data/data_cleanup.py) counts outgoing routes per airport, joins each count to the airport's name, city and coordinates, and drops airports with no location. The result is 3,252 route-serving airports in [`data/cleaned_airport_data.csv`](data/cleaned_airport_data.csv).

## Who did what

- **Felipe:** all data processing, the choice of D3 and Leaflet, building and iterating on the map, and the accessibility work.
- **Charlie:** the course report and the landing page.

## Tech stack

- [D3.js v7](https://d3js.org/) for the bubbles, legend and interactions
- [Leaflet](https://leafletjs.com/) for the base map
- Plain HTML, CSS and JavaScript, no build step
- Python for data cleaning

The bubble-map approach follows the [D3 Graph Gallery bubble map](https://d3-graph-gallery.com/bubblemap.html) tutorial.

## Run it locally

```bash
git clone https://github.com/castellanossfelipe/airport-connectivity-visualization.git
cd airport-connectivity-visualization
python3 -m http.server
```

Then open <http://localhost:8000>. To rebuild the cleaned data, run `python3 data/data_cleanup.py` from the repo root.

## License

[MIT](LICENSE)
