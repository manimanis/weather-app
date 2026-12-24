# Weather Application

Progressive web application for viewing current conditions and daily forecasts from OpenWeather. Saved locations and preferences are kept in the browser.

## Configuration

1. Open the application over HTTP or HTTPS.
2. Open **Settings**, enter an OpenWeather API key, choose the units, and save.
3. Add a location using its city name or coordinates.

The API key is stored in the browser's local storage and is used directly by the client when it calls OpenWeather. It is local to that browser and should not be committed to the repository. The account and key must have access to One Call API 4.0; newly generated keys may take time to activate.

## API usage

Forecast requests use the One Call API 4.0 endpoint:

```text
https://api.openweathermap.org/data/3.0/onecall
```

The `3.0` path is the endpoint version used by OpenWeather for One Call API 4.0. City-name lookup uses the separate Current Weather API endpoint at `/data/2.5/weather`; it is not a One Call request.

## Running and deployment

This is a static application with no build step. Serve the repository root over HTTP or HTTPS, or deploy it to the Firebase Hosting project configured in `.firebaserc` using the Firebase CLI:

```sh
firebase deploy --only hosting
```

## Changes

- Updated forecast requests from the retired One Call API 2.5 endpoint (`/data/2.5/onecall`) to the One Call API 4.0 endpoint (`/data/3.0/onecall`).
