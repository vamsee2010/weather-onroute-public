# Weather OnRoute

Cross-platform React Native (Expo) app that provides real-time weather updates and road closure alerts along driving routes for drivers and travelers.

## Stack

- **React Native** with **Expo** (~58)
- React 19 / React Native 0.88
- Firebase Auth + Firestore (NoSQL)

## Features

- Route entry, weather along path, closure/alert display
- Live traffic (Waze community data)
- **Authentication**: Google (Gmail), Apple (iCloud), Email/Password
- **Guest mode** for users who prefer not to sign in
- **Admin dashboard** (vamsee2010@gmail.com) with user and visit stats

## Data Sources

| Purpose              | Source                          | Notes                          |
|----------------------|---------------------------------|--------------------------------|
| Weather forecasts    | Open-Meteo                      | No API key required            |
| US weather alerts    | National Weather Service        | api.weather.gov                |
| Road closures        | CommuteScout / Road511          | Official DOT feeds             |
| Live traffic         | WazeAPI.com (or similar)        | Community alerts               |
| Routing              | OpenRouteService or OSRM        | Free tiers on OSM data         |
| Auth & stats         | Firebase Auth + Firestore       | NoSQL                          |

## Getting Started

```bash
npm install
npx expo start
```

## License

MIT License. See [LICENSE](LICENSE).

---

**Implementation & analysis** are maintained in the private repository: [vamsee2010/weather-onroute](https://github.com/vamsee2010/weather-onroute)
