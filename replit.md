# MetaMorph - Replit Agent Guide

## Overview

MetaMorph is a mobile fitness/health app built with React Native and Expo. It helps users set up fitness goals through a guided onboarding process (collecting body metrics, activity level, workout preferences, and trainer personality selection), authenticates via Google OAuth, and stores user profiles in Supabase. The app's UI is in Russian, targeting a Russian-speaking audience. The core flow is: landing screen → Google sign-in → onboarding questionnaire → home dashboard.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend (React Native + Expo)

- **Framework**: Expo SDK 54 with React Native 0.81, using the new architecture (`newArchEnabled: true`)
- **Routing**: File-based routing via `expo-router` v6 with typed routes enabled. Routes are defined by file placement in the `app/` directory.
- **Navigation structure**:
  - `app/(tabs)/` — Bottom tab navigator (Home + Explore tabs) with haptic feedback on iOS
  - `app/register.tsx` — Google sign-in screen
  - `app/onboarding.tsx` — Multi-step onboarding questionnaire
  - `app/home.tsx` — Main dashboard after login
  - `app/auth/callback.tsx` — OAuth callback handler
  - `app/+not-found.tsx` — 404 fallback
- **Theming**: Dark mode preferred (`userInterfaceStyle: "dark"` in app.json), with light/dark support via `useColorScheme` hook and `Colors` constants
- **Animations**: `react-native-reanimated` for animations, `expo-haptics` for tactile feedback
- **UI Libraries**: `expo-blur`, `expo-linear-gradient`, `@react-native-masked-view/masked-view`, `phosphor-react-native` for icons
- **Path aliases**: `@/*` maps to project root via tsconfig

### Backend (Supabase)

- **Database**: Supabase (hosted PostgreSQL) at `ttfoevmezaoekurqezej.supabase.co`
- **Client**: `@supabase/supabase-js` v2, initialized in `services/supabase.ts` with hardcoded URL and anon key
- **Data model**: A `profiles` table storing user data including:
  - `id`, `email`, `name`, `google_id`, `avatar_url`
  - `onboarding_completed` (boolean flag)
  - Body metrics: age, height, weight, target weight, gender
  - Preferences: activity level, workout place, trainer style
- **No Supabase Auth used for session management** — instead, user ID is stored in AsyncStorage (`user_id` key) and profile lookups are done directly against the `profiles` table

### Authentication Flow

- **Google OAuth**: Implemented via `expo-auth-session/providers/google` with separate Web and Android client IDs (loaded from env vars or Expo config)
- **Session persistence**: User ID saved to `@react-native-async-storage/async-storage` after successful login
- **Auto-login**: On app start (`app/(tabs)/index.tsx`), checks AsyncStorage for existing user, redirects to home or onboarding accordingly
- **Auth callback**: `app/auth/callback.tsx` handles OAuth redirects, checks Supabase session, and routes user appropriately

### Onboarding System

- Multi-step wizard defined in `app/onboarding.tsx` with dynamic steps based on user selections
- Steps: name → gender → age → body params → activity level → (optional: workout place) → goal → plan → trainer selection
- Trainer personalities: Strict, Friendly, Analyst — each with different coaching styles
- Components and types exported from `components/OnboardingComponents.tsx`
- Profile data saved to Supabase `profiles` table via `services/auth.ts` `updateProfile` function

### Key Design Decisions

1. **Custom auth instead of Supabase Auth**: The app manages sessions manually with AsyncStorage rather than using Supabase's built-in auth. This simplifies the flow but means no JWT-based row-level security.
2. **File-based routing**: Expo Router provides Next.js-style routing, making navigation declarative and type-safe.
3. **Platform-specific components**: Separate implementations for iOS vs Android/web (e.g., `IconSymbol.ios.tsx` uses SF Symbols, fallback uses MaterialIcons; `TabBarBackground.ios.tsx` uses BlurView).

## External Dependencies

- **Supabase**: PostgreSQL database and API layer hosted at `ttfoevmezaoekurqezej.supabase.co`. Used for all data persistence (user profiles, onboarding data).
- **Google OAuth**: Authentication provider via `expo-auth-session`. Requires `EXPO_PUBLIC_GOOGLE_CLIENT_ID_WEB` and `EXPO_PUBLIC_GOOGLE_CLIENT_ID_ANDROID` environment variables.
- **Google UserInfo API**: `https://www.googleapis.com/userinfo/v2/me` — fetches user profile after OAuth.
- **AsyncStorage**: Local key-value storage for persisting user session (`user_id`).
- **Expo services**: EAS Build/Update infrastructure (configured via `app.json` and `.config/eas-cli-nodejs/`).