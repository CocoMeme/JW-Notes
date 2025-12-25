# JW Notes — Project Plan

This document outlines the technical architecture, features, and implementation plan for the JW Notes mobile application.

## Main GitHub Repository

https://github.com/CocoMeme/JW-Notes.git

---

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Core Features](#core-features)
3. [Technical Architecture](#technical-architecture)
4. [Data Models](#data-models)
5. [UI/UX Design Principles](#uiux-design-principles)
6. [Implementation Phases](#implementation-phases)
7. [Scalability Considerations](#scalability-considerations)
8. [Theming & Accessibility](#theming--accessibility)
9. [Limitations & Scope](#limitations--scope)

---

## 📌 Project Overview

### Goal
Create a minimalist, user-friendly mobile application for personal territory management and field ministry tracking.

### Target Platform
- **Primary**: Mobile (iOS & Android)
- **Framework**: React Native (recommended for cross-platform development)

### Key Principles
- Simplicity over complexity
- Offline-first with cloud sync
- Scalable and maintainable codebase
- Accessible to all users

---

## 🎯 Core Features

### 1. Visit Notes Management (Main Feature)

| Field | Type | Description |
|-------|------|-------------|
| Name | Text | Person's name |
| Address | Text + Coordinates | Location of the visit |
| Visit Date | DateTime | When the visit occurred |
| Next Visit | DateTime | Scheduled follow-up |
| Scripture Used | Text/List | Verses discussed |
| Background | Text | Personal details, interests |
| Notes | Text | Additional conversation notes |
| Label | Enum | First Visit / Return Visit / Bible Study |
| Photos | Media | Optional attachments |

### 2. Interactive Map (Main Feature)

- **Base**: Google Maps SDK or Mapbox
- **Features**:
  - Pan, zoom, and navigate like Google Maps
  - Custom markers/pins for each note
  - Tap pins to view note preview
  - Cluster markers when zoomed out
  - Filter by label type
  - Search by name or address
  
- **GPS & Location Tracking**:
  - Real-time location tracking (blue dot showing your position)
  - "Center on my location" button
  - **Pin My Location**: Quick-add a pin at your current GPS location
  - Create a new note directly from pinned location
  - Location permissions handling (request, denied states)
  - Background location updates (optional, for tracking routes)
  
- **Pin Creation Flow**:
  1. Tap "Add Pin" button or long-press on map
  2. Choose: "Use My Location" or "Drop Pin Manually"
  3. Confirm pin placement
  4. Note creation form opens with address auto-filled

### 3. Time Tracker

- Start/stop timer for field ministry
- Manual time entry option
- Daily/weekly/monthly summaries
- Export capability (optional)

### 4. Google Authentication & Sync

- Google Sign-In for authentication
- Cloud Firestore or similar for data storage
- Real-time sync across devices
- Offline mode with sync when online

### 5. Labeling System

```
Labels:
├── First Visit (FV)
├── Return Visit (RV)
└── Bible Study (BS)
```

- Color-coded labels
- Filter notes by label
- Quick-switch between labels

### 6. Theming & Accessibility

- Light/Dark mode toggle
- Adjustable text sizes (Small, Medium, Large, Extra Large)
- High contrast option
- Centralized theme configuration

### 7. Push Notifications (Return Visit Reminders)

- **Purpose**: Never forget a scheduled return visit
- **Features**:
  - Automatic reminders based on `nextVisitDate` in notes
  - Configurable reminder timing (1 day before, morning of, 1 hour before)
  - Notification includes person's name and address
  - Tap notification to open the note directly
  - Quiet hours setting (no notifications during certain times)
  
- **Notification Types**:
  | Type | Trigger | Message Example |
  |------|---------|----------------|
  | Day Before | 24 hours prior | "Tomorrow: Return visit with Maria at 123 Main St" |
  | Morning Of | 8:00 AM on the day | "Today: You have a return visit with Maria" |
  | Reminder | 1 hour before (if time set) | "In 1 hour: Visit Maria at 123 Main St" |

- **Settings**:
  - Enable/disable notifications
  - Choose reminder timing
  - Set quiet hours
  - Test notification button

---

## 🏗️ Technical Architecture

### Recommended Stack

```
┌─────────────────────────────────────────────────────────┐
│                    FRONTEND                              │
│  React Native + Expo                                     │
│  ├── Navigation: React Navigation                        │
│  ├── State: Redux Toolkit / Zustand                      │
│  ├── Maps: react-native-maps                             │
│  └── UI: Custom Components + React Native Paper          │
├─────────────────────────────────────────────────────────┤
│                    BACKEND                               │
│  Firebase (Recommended for simplicity)                   │
│  ├── Authentication: Firebase Auth (Google Sign-In)     │
│  ├── Database: Cloud Firestore                          │
│  ├── Storage: Firebase Storage (for photos)             │
│  └── Hosting: Firebase Hosting (if web needed)          │
├─────────────────────────────────────────────────────────┤
│                    LOCAL STORAGE                         │
│  ├── AsyncStorage (simple key-value)                    │
│  ├── SQLite / WatermelonDB (offline-first database)     │
│  └── MMKV (fast key-value for preferences)              │
└─────────────────────────────────────────────────────────┘
```

### Development & Build Workflow

```
Development → Testing → Production
     ↓           ↓          ↓
expo run:android  →  EAS Build (Preview)  →  EAS Build (Production)
```

| Stage | Command | Purpose |
|-------|---------|---------|
| **Local Dev** | `expo run:android` | Fast iteration with native code |
| **Dev Build** | `eas build --profile development` | Shareable dev builds |
| **Preview** | `eas build --profile preview` | Testing before release |
| **Production** | `eas build --profile production` | App store release |

**Why this approach**:
- `expo run:android` gives fast local builds during active development
- No need for EAS credits during development phase
- EAS Build for final testing and production deployment
- Smooth transition when ready to deploy

**Requirements**:
- Android Studio + Android SDK for local builds
- EAS CLI (`npm install -g eas-cli`) for cloud builds
- Expo account for EAS services

### Folder Structure (Scalable)

```
src/
├── components/          # Reusable UI components
│   ├── common/          # Buttons, Cards, Inputs
│   ├── notes/           # Note-specific components
│   ├── map/             # Map-related components
│   └── timer/           # Timer components
├── screens/             # App screens
│   ├── HomeScreen.js
│   ├── MapScreen.js
│   ├── NotesScreen.js
│   ├── NoteDetailScreen.js
│   ├── TimerScreen.js
│   ├── SettingsScreen.js
│   └── LoginScreen.js
├── navigation/          # Navigation configuration
├── services/            # API and Firebase services
│   ├── authService.js
│   ├── noteService.js
│   ├── syncService.js
│   ├── timerService.js
│   └── notificationService.js
├── store/               # State management
│   ├── slices/
│   └── store.js
├── hooks/               # Custom React hooks
├── utils/               # Utility functions
├── theme/               # Theming configuration
│   ├── colors.js
│   ├── typography.js
│   ├── spacing.js
│   └── index.js
├── constants/           # App constants
└── assets/              # Images, fonts, etc.
```

---

## 📊 Data Models

### Note Model

```javascript
{
  id: string,              // Unique identifier
  userId: string,          // Owner's ID
  
  // Person Info
  name: string,
  address: string,
  coordinates: {
    latitude: number,
    longitude: number
  },
  
  // Visit Info
  visitDate: timestamp,
  nextVisitDate: timestamp | null,
  scripturesUsed: string[],
  background: string,
  notes: string,
  
  // Classification
  label: 'FIRST_VISIT' | 'RETURN_VISIT' | 'BIBLE_STUDY',
  
  // Media
  photos: string[],        // URLs or local paths
  
  // Metadata
  createdAt: timestamp,
  updatedAt: timestamp,
  syncedAt: timestamp | null
}
```

### Timer Entry Model

```javascript
{
  id: string,
  userId: string,
  date: timestamp,
  startTime: timestamp,
  endTime: timestamp,
  duration: number,        // In minutes
  notes: string,
  createdAt: timestamp,
  syncedAt: timestamp | null
}
```

### User Preferences Model

```javascript
{
  userId: string,
  theme: 'light' | 'dark' | 'system',
  textSize: 'small' | 'medium' | 'large' | 'extraLarge',
  defaultLabel: 'FIRST_VISIT' | 'RETURN_VISIT' | 'BIBLE_STUDY',
  mapDefaultZoom: number,
  notificationsEnabled: boolean
}
```

---

## 🎨 UI/UX Design Principles

### Minimalist Design

- Clean, white/neutral backgrounds
- Ample whitespace
- Clear visual hierarchy
- Intuitive iconography
- Maximum 3-4 colors in the palette

### Navigation

```
Bottom Tab Navigation:
├── 🏠 Home (Dashboard)
├── 🗺️ Map
├── 📝 Notes
├── ⏱️ Timer
└── ⚙️ Settings
```

### Key Screens

1. **Home**: Quick stats, recent notes, upcoming visits
2. **Map**: Full-screen map with note pins
3. **Notes**: List view with search and filters
4. **Note Detail**: Full note information with edit capability
5. **Timer**: Simple start/stop with history
6. **Settings**: Theme, text size, account, sync status

---

## 📅 Implementation Phases

### Phase 1: Foundation (Weeks 1-2)
- [ ] Project setup (React Native + Expo)
- [ ] Folder structure and architecture
- [ ] Theme system implementation
- [ ] Basic navigation setup
- [ ] Core UI components

### Phase 2: Notes Feature (Weeks 3-4)
- [ ] Note data model
- [ ] Local storage (SQLite/WatermelonDB)
- [ ] Notes list screen
- [ ] Note detail/edit screen
- [ ] Label system
- [ ] Search and filter functionality

### Phase 3: Map Integration (Weeks 5-6)
- [ ] Google Maps/Mapbox integration
- [ ] Custom markers for notes
- [ ] Marker clustering
- [ ] Note preview on marker tap
- [ ] Add note from map location

### Phase 4: Timer Feature (Week 7)
- [ ] Timer UI
- [ ] Start/stop functionality
- [ ] Timer history storage
- [ ] Summary views (daily/weekly/monthly)

### Phase 5: Authentication & Sync (Weeks 8-9)
- [ ] Firebase setup
- [ ] Google Sign-In integration
- [ ] Firestore data sync
- [ ] Offline/online sync logic
- [ ] Conflict resolution

### Phase 6: Push Notifications (Week 10)
- [ ] Firebase Cloud Messaging / Expo Notifications setup
- [ ] Local notification scheduling
- [ ] Notification permission handling
- [ ] Reminder settings UI
- [ ] Deep linking from notification to note

### Phase 7: Polish & Accessibility (Week 11)
- [ ] Text size settings
- [ ] Dark mode
- [ ] Performance optimization
- [ ] Error handling
- [ ] Loading states

### Phase 8: Testing & Launch (Weeks 12-13)
- [ ] Unit tests
- [ ] Integration tests
- [ ] User testing
- [ ] Bug fixes
- [ ] App store preparation

---

## 📈 Scalability Considerations

### Code Scalability

1. **Modular Components**: Each component has a single responsibility
2. **Service Layer**: Business logic separated from UI
3. **Type Safety**: Consider TypeScript for larger scale
4. **Testing**: Unit and integration tests for reliability

### Feature Scalability

Future feature ideas (not in initial scope):
- Group/congregation territory sharing (requires careful privacy consideration)
- Export data to PDF/CSV
- Bible integration (quick scripture lookup)
- Voice notes
- Statistics and insights

### Data Scalability

- Pagination for large note lists
- Image compression before upload
- Lazy loading of map markers
- Indexed database queries

---

## 🎨 Theming & Accessibility

### Theme Configuration

```javascript
// theme/index.js
export const theme = {
  colors: {
    light: {
      primary: '#2196F3',
      background: '#FFFFFF',
      surface: '#F5F5F5',
      text: '#212121',
      textSecondary: '#757575',
      // ... more colors
    },
    dark: {
      primary: '#64B5F6',
      background: '#121212',
      surface: '#1E1E1E',
      text: '#FFFFFF',
      textSecondary: '#B0B0B0',
      // ... more colors
    }
  },
  
  // Font family stack (cross-platform)
  // - Helvetica Neue: Primary (iOS/macOS)
  // - Roboto: Primary (Android)
  // - Segoe UI: Primary (Windows)
  fonts: {
    primary: '"Helvetica Neue", Roboto, "Segoe UI", sans-serif',
    heading: '"Helvetica Neue", Roboto, "Segoe UI", sans-serif',
    mono: '"SF Mono", "Roboto Mono", "Consolas", monospace'
  },
  
  typography: {
    small: { body: 14, heading: 18 },
    medium: { body: 16, heading: 22 },
    large: { body: 18, heading: 26 },
    extraLarge: { body: 22, heading: 32 }
  },
  
  spacing: {
    xs: 4,
    sm: 8,
    md: 16,
    lg: 24,
    xl: 32
  }
};
```

### Accessibility Features

- Minimum tap target size: 44x44 pts
- Color contrast ratio: 4.5:1 minimum
- Screen reader support
- Keyboard navigation (if applicable)
- Reduced motion option

---

## 🚧 Limitations & Scope

### In Scope ✅

- Personal note-taking for territory visits
- Interactive map with note markers
- Field ministry time tracking
- Google account sync
- Visit labeling (FV, RV, BS)
- Theme and text size customization
- **Push notifications for return visit reminders**

### Out of Scope ❌

- Official JW organization integration
- Congregation-wide sharing features
- S-4 (Publisher Record Card) integration
- Complex reporting or analytics
- Multi-language support (initial release)
- Web application (initial release)

### Technical Limitations

- Requires internet for initial Google sign-in
- Map requires Google Maps API key
- Storage limits based on Firebase free tier
- Photo quality may be compressed for sync

---

## 📝 Notes for Development

1. **Start Simple**: Build MVP first, then iterate
2. **User Feedback**: Test with friends early and often
3. **Offline First**: App should work without internet
4. **Privacy**: Handle user data with care
5. **Updates**: Design for easy updates and maintenance

---

## 🔗 Resources

- [React Native Documentation](https://reactnative.dev/)
- [Expo Documentation](https://docs.expo.dev/)
- [Firebase Documentation](https://firebase.google.com/docs)
- [React Navigation](https://reactnavigation.org/)
- [React Native Maps](https://github.com/react-native-maps/react-native-maps)

---

*This plan is a living document and will be updated as the project evolves.*
