# Weather OnRoute

Cross-platform React Native (Expo) app that provides real-time weather updates and road closure alerts along driving routes for drivers and travelers.

## Stack

- **React Native** with **Expo** (~58)
- React 19 / React Native 0.88

## MVP Features

- Route entry (origin + destination, optional current location)
- Weather conditions along the path (sampled and timed to ETA)
- Road closures and incident alerts displayed on a map and in a list
- Live traffic updates (Waze community data via third-party API + optional deep link to Waze app)

## Data Sources (planned)

| Purpose              | Source                          | Notes                          |
|----------------------|---------------------------------|--------------------------------|
| Weather forecasts    | Open-Meteo                      | No API key required            |
| US weather alerts    | National Weather Service        | api.weather.gov                |
| Road closures        | CommuteScout / Road511          | Official DOT feeds             |
| Live traffic         | WazeAPI.com (or similar)        | Community alerts; free tier available |
| Routing              | OpenRouteService or OSRM        | Free tiers on OSM data         |

## Getting Started

```bash
npm install
npx expo start
```

## Docker (Web)

```bash
docker build -t weather-onroute .
docker run -p 8080:80 weather-onroute
```

## CI

GitHub Actions workflow runs on push/PR to `main`: dependency install, `expo-doctor`, and web export.

## License

MIT License. See [LICENSE](LICENSE).

---

**Implementation & analysis** are maintained in the private repository: [vamsee2010/weather-onroute](https://github.com/vamsee2010/weather-onroute)
