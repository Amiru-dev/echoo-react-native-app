<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/logo.png" />
    <img src="assets/logo.png" alt="Echoo logo" width="140" />
  </picture>
</p>

<h1 align="center">Echoo</h1>

<p align="center">
  A real-time mobile chat app built with React Native and Expo.
</p>

> **Echoo has two repositories — you need both to run the app**
>
> | Repository | What it is |
> | --- | --- |
> | [echoo-react-native-app](https://github.com/Amiru-dev/echoo-react-native-app) | Mobile client (React Native + Expo, TypeScript) |
> | [echoo-backend](https://github.com/Amiru-dev/echoo-backend) | Backend REST + WebSocket API (Java, GlassFish, Hibernate, MySQL) |
>
> **Run order:** set up and start the backend first, then point the mobile app's `.env` at it.

## About

Echoo is a React Native (Expo) chat application written in TypeScript. It connects to a REST + WebSocket backend to handle accounts, contacts and real-time one-to-one messaging.

This repository contains the **mobile client**. The backend (REST API + WebSocket server) is configured through environment variables and is not part of this repository.

## Features

- Phone-number sign-up and sign-in flow (country picker, contact number, avatar or custom profile photo)
- Real-time one-to-one messaging over WebSockets
- Chat list and contacts management (search users, add new contacts)
- Profile screen with profile image upload
- Chat, Status and Calls tabs
- Light / dark / system theme, persisted locally with AsyncStorage
- Animated splash screen with app owner and version information
- Runs on Android, iOS and web via Expo

## Tech stack

- [React Native](https://reactnative.dev/) 0.81 + [Expo](https://expo.dev/) SDK 54
- TypeScript
- React Navigation (native stack + bottom tabs)
- NativeWind (Tailwind CSS) for styling
- WebSocket API for real-time data
- AsyncStorage for local persistence
- Expo Camera, Image Picker and Media Library

## Step 0 — Start the backend

The mobile app talks to the **[echoo-backend](https://github.com/Amiru-dev/echoo-backend)** repository, so set it up and start it before running the app. Full instructions (MySQL schema, `.env`, NetBeans/GlassFish setup, troubleshooting) are in the [backend README](https://github.com/Amiru-dev/echoo-backend#readme).

1. **Clone both repositories side by side:**
   ```bash
   git clone https://github.com/Amiru-dev/echoo-backend.git
   git clone https://github.com/Amiru-dev/echoo-react-native-app.git
   ```
2. **Backend — database and server:** create the MySQL `echoo` database using [`db/schema.sql`](https://github.com/Amiru-dev/echoo-backend/blob/main/db/schema.sql), copy `.env.example` → `.env` and fill in your MySQL credentials, then open the project in NetBeans and run it on GlassFish (serves `http://localhost:8080/Echoo`).
3. **Expose GlassFish through ngrok:** run `ngrok http 8080` and copy the `https://<something>.ngrok-free.app` host. An HTTPS tunnel is required because the app connects over `https://` and `wss://`.
4. **App:** follow [Getting started](#getting-started) below — `npm install`, copy `.env.example` → `.env`, put the ngrok host in `EXPO_PUBLIC_APP_URL` (with `https://`, no trailing slash) and `EXPO_PUBLIC_WS_URL` (host only), then `npm start`.

## Getting started

### Prerequisites

- Node.js 20.19+ and npm
- [Expo Go](https://expo.dev/go) on a physical device, or Android Studio / Xcode for an emulator or simulator
- The backend running — see [Step 0 — Start the backend](#step-0--start-the-backend)

### Setup

```bash
# 1. Install dependencies
npm install

# 2. Create your local environment file
cp .env.example .env   # Windows: copy .env.example .env

# 3. Edit .env with your backend URLs (see the table below)

# 4. Start the Expo dev server
npm start
```

Then press `a` for Android, `i` for iOS, or `w` for web — or scan the QR code with Expo Go.

Other scripts:

| Command | Description |
| --- | --- |
| `npm start` | Start the Expo development server |
| `npm run android` | Build and run the native Android app |
| `npm run ios` | Build and run the native iOS app |
| `npm run web` | Run the app in the browser |

## Environment variables

All configuration lives in a local `.env` file (ignored by git). Copy `.env.example` to get started.

| Variable | Required | Description |
| --- | --- | --- |
| `EXPO_PUBLIC_APP_OWNER` | No | Name shown as "POWERED BY" on the splash screen |
| `EXPO_PUBLIC_APP_VERSION` | No | Version label shown on the splash screen |
| `EXPO_PUBLIC_APP_URL` | Yes | Base URL of the backend REST API, including scheme and no trailing slash. Requests go to `${EXPO_PUBLIC_APP_URL}/Echoo/...` |
| `EXPO_PUBLIC_WS_URL` | Yes | Backend WebSocket host **without** a scheme. The app connects to `wss://${EXPO_PUBLIC_WS_URL}/Echoo/chat?userId=<id>` |

> **Important:** Variables prefixed with `EXPO_PUBLIC_` are inlined into the JavaScript bundle at build time and can be read by anyone who inspects the app. Never put API keys, passwords, tokens or other secrets in `.env` — keep secrets on the backend.

If you expose a local backend with ngrok, put the public host in both variables (for example `https://abcd1234.ngrok-free.app` for `EXPO_PUBLIC_APP_URL` and `abcd1234.ngrok-free.app` for `EXPO_PUBLIC_WS_URL`). Free ngrok URLs expire when the tunnel restarts, so remember to update `.env` when that happens.

## Backend API

The client expects the following contract under the `/Echoo` prefix.

### REST endpoints

| Method | Path | Body (`multipart/form-data`) | Response |
| --- | --- | --- | --- |
| `POST` | `/UserController` | `firstName`, `lastName`, `countryCode`, `contactNo`, `profileImage` | JSON with `status`, `userId`, `message` |
| `POST` | `/AuthController` | `countryCode`, `contactNo` | JSON with `status`, `userId`, `message`, `user` |
| `POST` | `/ProfileController` | `userId`, `profileImage` | JSON with the updated profile |

### WebSocket messages

The client connects with `wss://<EXPO_PUBLIC_WS_URL>/Echoo/chat?userId=<userId>` and exchanges JSON messages of the form `{ "type": string, "payload"?: unknown, ... }`.

Client requests:

- `get_chat_list`, `get_single_chat` (`friendId`), `get_friend_data` (`friendId`), `get_all_users`
- `set_user_profile`, `send_message` (`toUserId`, `message`), `save_new_contact` (`user`)
- `PING` (keep-alive)

Server responses:

- `friend_list`, `single_chat`, `friend_data`, `all_users`, `user_profile`
- `new_message`, `new_contact_response_text` (`{ responseStatus, message }`)
- `PONG`

## Project structure

```text
.
├── App.tsx                 # Root providers, navigation stack and auth routing
├── index.ts                # Expo entry point
├── app.json                # Expo app configuration
├── global.css              # Tailwind / NativeWind entry stylesheet
├── src/
│   ├── api/                # REST calls (account creation, profile image upload)
│   ├── components/         # AuthProvider, UserContext, camera/status UI components
│   ├── screens/            # Sign in/up, chats, contacts, profile, settings, splash, ...
│   ├── socket/             # WebSocket provider and hooks for chats, users and contacts
│   ├── theme/              # Light / dark / system theme provider
│   └── util/               # Validation and date formatting helpers
├── assets/                 # Logos, icons and avatar images
└── .env.example            # Template for local environment variables
```

## Security notes

- `.env` is git-ignored. Only `.env.example` (with placeholder values) is committed. If you ever commit a real secret, rotate it immediately and remove it from the git history.
- The app's sign-in flow is demo-level: it identifies users by phone number, stores the returned `userId` locally, and connects to the WebSocket with `?userId=`. There is no password, OTP or session token, and the client does not enforce server-side authorization. Do not use this setup with real user data without adding proper server-side authentication.
- `android/` and `ios/` native projects are generated by Expo and ignored by git (avoid committing signing keys or `google-services.json`).

## License

[MIT](LICENSE) © Amiru Upek
