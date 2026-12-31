# Changelog

## [Unreleased]

### Added
- Initial public repository
- Expo React Native project skeleton
- CI workflow (expo-doctor + web export)
- Dockerfile for web build
- MIT License
- Live traffic / Waze integration plan (third-party API + deep links)
- Authentication (Google/Gmail, Apple/iCloud, Email)
- Guest mode
- Admin dashboard and visit stats (NoSQL / Firestore)
- Admin account: vamsee2010@gmail.com
- `.gitignore` for dependencies, build output, and local environment files

### Fixed
- CI failing at Node setup because no `package-lock.json` was committed
- Web export failing because `react-dom` and `react-native-web` were missing from `package.json`
