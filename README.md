# Netflix Clone

A Netflix-inspired React application with real TMDB content, Firebase Authentication, Firestore-backed profile selection, trailer playback, search, personalized lists, and continue-watching history.

## Features

- TMDB-powered movie and TV rows for Home, TV Shows, Movies, and New & Popular
- Debounced search across movies and TV shows
- Movie details modal with cast, genres, ratings, overview, and recommendations
- Embedded YouTube trailer playback from TMDB videos
- Email/password authentication with Firebase
- Firestore profile selection with create, edit, delete, and switch-profile flows
- Profile-scoped My List, Continue Watching, and recommendation history
- Protected My List route
- Loading, empty, and error states
- Responsive Netflix-style UI

## Tech Stack

- React 19
- Vite 7
- React Router
- Firebase Authentication
- Cloud Firestore
- TMDB API
- Lucide React icons

## Getting Started

### Prerequisites

- Node.js 20 or newer
- npm
- TMDB API key or TMDB v4 access token
- Firebase project with Authentication and Firestore enabled

### Installation

```bash
npm install
```

### Environment Variables

Create a `.env.local` file in the project root.

```bash
VITE_TMDB_API_KEY=your_tmdb_api_key
# or
VITE_TMDB_ACCESS_TOKEN=your_tmdb_v4_access_token

VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

The app can read TMDB data with either `VITE_TMDB_API_KEY` or `VITE_TMDB_ACCESS_TOKEN`. Firebase profiles and authentication require all listed Firebase values.

### Firebase Setup

1. Enable Email/Password sign-in in Firebase Authentication.
2. Create a Cloud Firestore database.
3. Profiles are stored at:

```text
users/{userId}/profiles/{profileId}
```

4. Each profile document contains:

```text
id
name
avatar
createdAt
```

For local development, use Firestore rules appropriate for your project. A common starting point is to allow authenticated users to read and write only their own user document subtree.

## Available Scripts

```bash
npm run dev
```

Starts the Vite development server.

```bash
npm run lint
```

Runs ESLint across the project.

```bash
npm run build
```

Creates a production build in `dist/`.

```bash
npm run preview
```

Serves the production build locally.

## Project Structure

```text
src/
  api/
    tmdb.js
  auth/
    AuthProvider.jsx
    authContext.js
    useAuth.js
  components/
    Header.jsx
    Hero.jsx
    MediaRows.jsx
    MovieCard.jsx
    MovieDetailsModal.jsx
    MovieRow.jsx
    ProfileAvatar.jsx
    ProfileRoute.jsx
    ProtectedRoute.jsx
    TrailerModal.jsx
  pages/
    AuthPage.jsx
    BrowsePage.jsx
    HomePage.jsx
    MyListPage.jsx
    ProfileFormPage.jsx
    ProfilesPage.jsx
  profiles/
    ProfileProvider.jsx
    profileAvatars.js
    profileContext.js
    useProfiles.js
  App.css
  App.jsx
  firebase.js
  index.css
  main.jsx
```

## Personalization Model

When a Firebase user selects a profile, local personalization is scoped by `userId:profileId`.

- My List persists per profile.
- Continue Watching persists per profile with most recent items first.
- Recommendation history persists per profile.

This means multiple profiles under the same account can maintain separate viewing states.

## Deployment Notes

- Add the same environment variables to your hosting provider.
- Ensure the Firebase authorized domains include your deployed domain.
- Configure Firestore security rules before deploying publicly.
- Run `npm run lint` and `npm run build` before publishing.

## Attribution

Movie and TV metadata, posters, backdrops, videos, and recommendations are provided by TMDB. This project is not affiliated with Netflix or TMDB.
