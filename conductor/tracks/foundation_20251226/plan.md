# Plan - Project Foundation & Core Navigation

## Phase 1: Environment & Project Scaffolding
- [ ] Task: Initialize Expo project with TypeScript
    - [ ] Create new Expo app using managed workflow
    - [ ] Configure `tsconfig.json` and folder aliases
- [ ] Task: Establish scalable folder structure
    - [ ] Create directories: `src/components`, `src/screens`, `src/theme`, `src/navigation`, etc.
    - [ ] Move initial boilerplate files to appropriate directories

## Phase 2: Design System & Theme
- [ ] Task: Implement custom theme provider
    - [ ] **Write Tests:** Verify theme colors and typography are accessible via a custom hook
    - [ ] **Implement:** Create `src/theme/index.ts` with the "Classic Monochromatic" palette
- [ ] Task: Create core UI typography components
    - [ ] **Write Tests:** Verify components render with correct font weights and sizes
    - [ ] **Implement:** Build `Text` and `Heading` components that consume the theme

## Phase 3: Navigation Shell
- [ ] Task: Setup React Navigation with Bottom Tabs
    - [ ] **Write Tests:** Verify all 5 tab routes are registered
    - [ ] **Implement:** Configure `BottomTabNavigator` with placeholder icons and labels
- [ ] Task: Build placeholder screens
    - [ ] **Write Tests:** Verify each screen renders its title (Home, Map, Notes, Timer, Settings)
    - [ ] **Implement:** Create simple screen components in `src/screens/`
