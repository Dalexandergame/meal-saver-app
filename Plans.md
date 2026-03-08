---

## ExecPlan: Meal-Saving Mobile App (v1.0)

## 🎯 Purpose

Build a cross-platform mobile application that allows users to save and categorize meals with photos, descriptions, ratings, and locations. The centerpiece is a high-fidelity image carousel based on the provided design.

## 🛠 Tech Stack & Dependencies

- Core: React Native with Expo Router (Tabs template).
- Styling: NativeWind (Tailwind CSS for React Native).
- Storage: Expo SQLite for local-first structured data.
- UI Components: `react-native-reanimated-carousel` for the meal slider.
- Permissions: `expo-camera`, `expo-location`, and `expo-image-picker`. [4]

## 📍 Project Milestones & Progress

- Phase 1: Foundation & Navigation
  - Initialize project with TypeScript and Expo Router.
  - Configure `AGENTS.md` for Codex build/test instructions.
  - Setup basic Tab navigation (Home, Add Meal, Settings, About).

- Phase 2: UI Implementation (Design-to-Code)
  - Task : Analyze `/assets/design-ref/carousel-ui-design.png` for Hompage carousel slider inspiration.
  - Feature : Build a high-performance parallax carousel slider .
  - Feature : Implement a "Meal Card" component with glassmorphism or soft shadows to match modern mobile standards.

- Phase 3: Local Database & CRUD
  - Define `Meal` schema: `id`, `name`, `image_uri`, `description`, `rating`, `location_lat`, `location_lng`.
  - Create repository layer for saving and fetching meals from SQLite.

- Phase 4: Multimedia & Location Services
  - Build "Add Meal" form with photo capture capability.
  - Integrate Location API to automatically tag current coordinates.

- Phase 5: Final Polish & Deployment
  - Add dark mode support.
  - Configure App Store/Play Store metadata and splash screens.
  - Generate production build via Expo Application Services (EAS). [2, 4, 5]

## 📓 Decisions & Discoveries

- _Architecture Decision_ : Using SQLite over simple AsyncStorage to allow for future advanced searching and filtering by location/rating.
