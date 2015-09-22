## Source
A source refers to a single data source like an [API endpoint](https://www.kimonolabs.com/api/ap7bzdcw), or a page with an [HTML table](http:/www.lml.rivm.nl/tabel/). Sources can contain measurements for more than one location.

## Station
A station refers to a single measuring station. For each station, the following may be captured:

- `country` - the 2-letter [ISO 3166](https://www.iso.org/obp/ui/#iso:code:3166) code of the country
- `city` - the city the station is in
- `location` - a human readable description of the location. Might be a street name, or neighborhood name.
- `coordinates` - latitude and longitude of the station

## Measurement
The measurement is the most granular unit in the system. It contains a value for a particular parameter, from a station.

``` json
{
  location: 'Herenweg',
  unit: 'µg/m3',
  date: Tue Sep 08 2015 09:00:00 GMT-0400 (EDT),
  city: 'Amsterdam',
  parameter: 'pm25',
  value: 4.3
}
```