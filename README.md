# Naqaa Mobile

React Native (Expo) car-management app for managing cars and related services on the go, with a companion Next.js admin dashboard.

## My role

I built this mobile app, including its navigation, forms, state management, and integration with the Naqaa backend services.

## Stack

- React Native with Expo (Expo Router for file-based navigation)
- TypeScript throughout
- NativeWind (Tailwind CSS for React Native) for styling
- Zustand for client state and TanStack Query for server state
- Axios for API requests
- React Hook Form with Zod validation
- Expo Secure Store for sensitive on-device storage, Async Storage for persistence, and NetInfo for connectivity awareness
- Expo Image, Linear Gradient, and Reanimated for UI polish

## Key features

- Car-management flows in a native mobile interface
- File-based navigation with Expo Router, including tab layouts
- Form-heavy screens validated with Zod schemas
- Secure storage for sensitive values and offline/connectivity awareness with NetInfo
- Companion admin dashboard for managing the platform from the web

## Technical highlights

- Separating server state (TanStack Query) from client state (Zustand) on mobile, mirroring the patterns used in my web projects.
- Using Expo Secure Store instead of plain storage for tokens and other sensitive data.
- Handling connectivity changes with NetInfo so the app reacts gracefully when the network drops.
- Styling with NativeWind to keep a Tailwind-like workflow consistent across web and mobile codebases.

## Local setup

```bash
git clone https://github.com/Emshaty68/Naqaa-Mobile.git
cd Naqaa-Mobile
npm install
```

Create a local `.env` file if your environment needs API endpoints configured (placeholder only — never commit real values):

```bash
EXPO_PUBLIC_API_BASE_URL=https://your-api.example.com
```

Start the Expo development server and open the app in Expo Go, an Android emulator, or an iOS simulator:

```bash
npm run start
```

Other scripts from `package.json`:

```bash
npm run android  # start on Android
npm run ios      # start on iOS
npm run web      # start the web build
npm run lint     # run Expo lint
```
