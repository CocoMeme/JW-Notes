# Specification - Project Foundation & Core Navigation

## Overview
This track establishes the structural and visual foundation of the JW Notes application. It involves setting up the development environment, implementing the design system, and creating the main navigation shell.

## Requirements
- **Framework:** Expo (Managed Workflow) with TypeScript.
- **Navigation:** Bottom-tab navigation with 5 main sections: Home, Map, Notes, Timer, Settings.
- **Theme:** Minimalist custom theme following the "Classic Monochromatic" palette.
- **Architecture:** Standardized folder structure as defined in `PLAN.md`.

## Technical Details
- Use `expo-router` or `react-navigation` (React Navigation preferred for stability in this context).
- Theme configuration stored in `src/theme/`.
- Folder aliases (e.g., `@components/*`) for clean imports.

## Success Criteria
- App launches without errors on Android emulator.
- User can navigate between all 5 bottom tabs.
- Global theme values (colors, spacing) are consistently applied.
- Directory structure matches the proposed scalable architecture.
