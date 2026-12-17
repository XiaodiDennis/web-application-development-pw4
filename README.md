# Waymark · Practical Work 4

Web Application Development · Travel wishlist

Live city lookup complements the local wishlist. Only **Add place** saves a result to `waymark.places`. Clearing results leaves stored places intact.

## Run

From this directory with Node.js and npm installed:

```sh
npx http-server . -p 8000 -c-1
```

Open [localhost:8000](http://localhost:8000/).

## Destination rules

Name: 2–80 characters. Country: 2–60. Both need a letter. Duration: 1–90 whole days. Stage: saved, planned or visited. A name and country together must be unique, ignoring case.

## Place search

[Open-Meteo geocoding](https://open-meteo.com/en/docs/geocoding-api) · [Example request for Bergen](https://geocoding-api.open-meteo.com/v1/search?name=Bergen&count=3&language=en&format=json)

Search submits the city name to the API, not the wishlist. Results show name, country, time zone and coordinates. **Use in form** copies the name and country. **Sample** reads the local file `sample-places.json` without contacting the provider. Try a one-letter query to see input validation.

Location data: [GeoNames](https://www.geonames.org/) via Open-Meteo, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The sample contains selected fields; displayed coordinates are rounded.
