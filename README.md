# Real-Time Location Tracking App

A comprehensive location tracking application built with Expo and React Native. Features GPS tracking, route history, geofencing alerts, and real-time map updates.

## Features

- **Live Location Tracking**: Real-time GPS tracking with visual map display
- **Route History**: View and analyze past location data by date
- **Geofencing**: Create virtual boundaries and receive enter/exit alerts
- **Secure Authentication**: Email/password authentication with Supabase
- **Cross-Platform**: Works on iOS, Android, and Web (with limitations on web)

## Tech Stack

- **Frontend**: React Native, Expo SDK 54
- **Navigation**: Expo Router
- **Maps**: React Native Maps
- **Database**: Supabase (PostgreSQL)
- **Authentication**: Supabase Auth
- **Location Services**: Expo Location

## Prerequisites

- Node.js 18+
- npm or yarn
- Expo CLI
- Supabase account (database is already configured)

## Installation

1. Install dependencies:
```bash
npm install
```

2. Environment variables are pre-configured in `.env`

3. Start the development server:
```bash
npm run dev
```

## Usage

### Authentication
1. Create an account using the Sign Up screen
2. Sign in with your credentials

### Location Tracking
1. Navigate to the "Track" tab
2. Tap "Start Tracking" to begin GPS tracking
3. Grant location permissions when prompted
4. View your live location on the map
5. Tap "Stop Tracking" to end the session

### Route History
1. Navigate to the "History" tab
2. Use the date selector to view locations from specific dates
3. View statistics including total points and distance traveled
4. See detailed location data with timestamps and accuracy

### Geofencing
1. Navigate to the "Geofences" tab
2. Tap the "+" button to create a new geofence
3. Enter a name and radius (meters)
4. The geofence is created at your current location
5. Toggle geofences active/inactive using the bell icon
6. View recent enter/exit events in the events section

## Database Schema

- **profiles**: User profiles with tracking preferences
- **locations**: GPS coordinates with timestamps and metadata
- **geofences**: Virtual boundaries with radius and activation status
- **geofence_events**: Historical record of boundary crossings

## Platform Notes

### Web
- Location tracking requires HTTPS in production
- Background tracking is not supported
- Some features may have limited functionality

### iOS/Android
- Full GPS and background tracking support
- Push notifications for geofence events (can be added)
- Better battery optimization

## Security

- Row Level Security (RLS) enabled on all tables
- Users can only access their own data
- Secure authentication with Supabase
- Location data encrypted in transit

## Development

### Type Checking
```bash
npm run typecheck
```

### Build for Web
```bash
npm run build:web
```

### Linting
```bash
npm run lint
```

## License

MIT
