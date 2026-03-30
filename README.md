# 🚨 Expo Commands I Keep Forgetting (So Future Me Doesn’t Panic)

> The practical Expo cheat sheet I actually use across projects.


## 0) One-time setup (per machine)

| Command | What it does |
|---|---|
| `pnpm add -g eas-cli` | Installs EAS CLI globally (for cloud builds, submit, updates). |
| `pnpm dlx expo --version` | Checks Expo CLI version. |
| `eas --version` | Checks EAS CLI version. |
| `eas login` | Logs into your Expo account. |


## 1) Create or open a project

| Command | What it does |
|---|---|
| `pnpm create expo-app my-app` | Creates a new Expo app. |
| `pnpm create expo-app my-app -t` | Creates from a template (you’ll be prompted). |
| `cd my-app` | Move into project folder. |
| `pnpm install` | Installs dependencies. |


## 2) Run development server (the one I always forget)

| Command | What it does |
|---|---|
| `pnpm dlx expo start` | Starts Expo dev server. |
| `pnpm dlx expo start --tunnel` | Starts dev server with tunnel (works on different networks). |
| `pnpm dlx expo start --lan` | Starts with LAN mode (same Wi-Fi network). |
| `pnpm dlx expo start --localhost` | Starts with localhost only. |
| `pnpm dlx expo start -c` | Starts and clears Metro cache. |


## 3) Open app on device/simulator quickly

| Command | What it does |
|---|---|
| `pnpm dlx expo start --android` | Opens app on Android emulator/device. |
| `pnpm dlx expo start --ios` | Opens app on iOS simulator (macOS only). |
| `pnpm dlx expo start --web` | Opens app in browser. |
| `a` (inside Expo terminal) | Shortcut: open Android. |
| `i` (inside Expo terminal) | Shortcut: open iOS (macOS). |
| `w` (inside Expo terminal) | Shortcut: open web. |
| `r` (inside Expo terminal) | Reload app. |


## 4) Install packages the Expo-safe way

| Command | What it does |
|---|---|
| `pnpm dlx expo install <package>` | Installs package with Expo-compatible version. |
| `pnpm add <package>` | Normal package install (use for pure JS libs). |
| `pnpm dlx expo install react-native-reanimated` | Example Expo-managed install. |


## 5) Native project generation (when needed)

| Command | What it does |
|---|---|
| `pnpm dlx expo prebuild` | Generates native `ios/` and `android/` folders. |
| `pnpm dlx expo run:android` | Builds + runs native Android app locally. |
| `pnpm dlx expo run:ios` | Builds + runs native iOS app locally (macOS). |


## 6) Build production app with EAS

| Command | What it does |
|---|---|
| `eas build:configure` | Sets up EAS Build in project (`eas.json`, config). |
| `eas build --platform android` | Cloud build for Android. |
| `eas build --platform ios` | Cloud build for iOS. |
| `eas build --platform all` | Cloud build for both. |
| `eas build --platform android --profile preview` | Preview/internal Android build. |
| `eas build --platform android --profile production` | Production Android build. |
| `eas build:list` | Lists your builds. |
| `eas build:view <build-id>` | Views a specific build. |


## 7) Submit to stores

| Command | What it does |
|---|---|
| `eas submit --platform android` | Submits Android build to Google Play. |
| `eas submit --platform ios` | Submits iOS build to App Store Connect. |
| `eas submit --platform android --latest` | Submit latest Android build. |
| `eas submit --platform ios --latest` | Submit latest iOS build. |


## 8) OTA updates (update app without full store release)

| Command | What it does |
|---|---|
| `eas update:configure` | Sets up EAS Update once. |
| `eas update --branch production --message "fix: login bug"` | Pushes live JS/asset update to production branch. |
| `eas channel:list` | Lists channels. |
| `eas branch:list` | Lists update branches. |


## 9) Health checks / debugging

| Command | What it does |
|---|---|
| `pnpm dlx expo-doctor` | Checks project for Expo config/package issues. |
| `pnpm dlx expo config --type public` | Shows resolved public Expo config. |
| `pnpm dlx expo whoami` | Shows currently logged-in Expo user. |


## 10) Handy “I’m stuck” commands

| Command | What it does |
|---|---|
| `pnpm dlx expo start -c` | Clear Metro cache + restart. |
| `rm -rf node_modules && pnpm install` | Reinstall dependencies fresh. |
| `pnpm run lint` | Run lint checks (if configured). |
| `pnpm test` | Run tests (if configured). |


## Typical workflows (copy this too)

### Run app fast

```bash
pnpm install
pnpm dlx expo start --tunnel
```

### Build Android production

```bash
eas login
eas build:configure
eas build --platform android --profile production
```

### Push OTA fix

```bash
eas update --branch production --message "fix: critical login issue"
```
