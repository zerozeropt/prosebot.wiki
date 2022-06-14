```
|prosebot
  |contexts
    |data_fetcher.php
```

The abstract DataFetcher class provides two static functions for fetching JSON and XML data, respectively, given a $link parameter. The $link parameter can be either a path to a directory of samples (as it is in the version available in the repository) or an API endpoint.

```
protected static function get_json($link);
protected static function get_xml($link);
```

Each context should implement its own \<*Context*\>Fetcher as a subclass of the abstract DataFetcher to fetch the data of a particular domain.

```
|prosebot
  |contexts
    |football
      |fetcher
        |data_fetcher.php (FootballFetcher)

|prosebot
  |contexts
    |weather
      |fetcher
        |data_fetcher.php (WeatherFetcher)
```
