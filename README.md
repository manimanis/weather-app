# Weather Application

Progressive web application for viewing current conditions and daily forecasts from OpenWeather. Saved locations and preferences are kept in the browser.

## Configuration

1. Open the application over HTTP or HTTPS.
2. Open **Settings**, enter an OpenWeather API key, choose the units, and save.
3. Add a location using its city name or coordinates.

The API key is stored in the browser's local storage and is used directly by the client when it calls OpenWeather. It is local to that browser and should not be committed to the repository. The account and key must have access to the Current Weather and 5 Day / 3 Hour Forecast APIs.

## API usage

The app gets current conditions and sunrise/sunset from the Current Weather API, and builds daily highs, lows, and conditions by grouping the 5 Day / 3 Hour Forecast data by the city's local date.

```text
https://api.openweathermap.org/data/2.5/weather
https://api.openweathermap.org/data/2.5/forecast
```

These are separate from One Call API 4.0, which requires a One Call by Call subscription. The retired One Call API 2.5 endpoint (`/data/2.5/onecall`) is not used.

## Running and deployment

This is a static application with no build step. Serve the repository root over HTTP or HTTPS, or deploy it to the Firebase Hosting project configured in `.firebaserc` using the Firebase CLI:

```sh
firebase deploy --only hosting
```

## Changes

- Replaced One Call API requests with Current Weather and 5 Day / 3 Hour Forecast requests to avoid requiring the separate One Call by Call subscription.
- Aggregate 3-hour forecasts into daily high/low summaries for the forecast cards.
