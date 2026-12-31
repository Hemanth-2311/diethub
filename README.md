# DietHub — Diet Plan Designer & Maintenance Hub

A free, self-contained, single-file responsive web application (`index.html`) for creating, customizing, and maintaining diet plans with strong support for **South Indian cuisine**, exact gram & household measurements, BYOK AI photo/camera food weight estimation, real-time calendar syncing, 6-language switching, dynamic font scaling, and **100% browser `localStorage` persistence**.

No backend, database, login, workout trackers, or subscriptions required.

## Features

- **100% Local Persistence & Data Safety**
  - Namespaced `localStorage` keys: `dietHub_profile`, `dietHub_ui`, `dietHub_customFoods`, `dietHub_plans`, `dietHub_calendar`, `dietHub_logs`, `dietHub_photoLogs`, `dietHub_groceries`, and `dietHub_apiKey`.
  - Storage meter (`KB / ~5 MB`), `QuotaExceededError` handling with thumbnail pruning, client-side JPEG thumbnail compression (`<= 240px`, `0.5` quality), one-click JSON export/import backup, and real-time multi-tab sync via `BroadcastChannel` + `storage` events.
- **Accessibility & 6-Language Support**
  - Instant switching between **English**, **Telugu (తెలుగు)**, **Tamil (தமிழ்)**, **Kannada (ಕನ್ನಡ)**, **Malayalam (മലയാളം)**, and **Hindi (हिन्दी)**.
  - 4-step root font-size control (`14px`, `16px`, `18px`, `20px`) and light/dark mode.
- **7 Focused Views**
  1. **Profile & Calculator** — Mifflin-St Jeor BMR/TDEE, goal categories, dietary & cuisine preferences, fiber/water targets, and manual override sliders.
  2. **Plan Designer** — Single-day / 7-day rotation, culturally paired auto-generator, dual-unit picker (`g`/`ml` & household units), Smart Swaps, and sticky Totals vs. Targets bar.
  3. **Snap & Estimate** — Live camera capture (`getUserMedia`) & photo upload fallback, optional BYOK Vision AI (Gemini / OpenRouter), offline guided manual plate builder, editable itemized breakdown clearly marked as visual estimates, and one-click logging.
  4. **Real-Time Diet Calendar** — Month/Week/Day views, live status badges, recurring rules, copy/paste menus, meal-prep notes, `.ics` export, and Google Calendar quick links.
  5. **Daily Tracker & Maintenance** — Meal check-offs, actual gram overrides, water tracker, SVG weight trend chart, and streak counter.
  6. **Food Database (86+ Pre-Seeded Items)** — IFCT/NIN-aligned South Indian & universal staples with localized names, filters, portion scaling, and a custom food / multi-ingredient recipe builder.
  7. **Saved Plans & Grocery Export** — Saved plan management, auto-aggregated weekly grocery checklist, print/PDF view, clipboard text summary, and JSON backup/restore.

## Getting Started

Open `index.html` directly in any modern browser—no build step or server required.

> **Tip:** Live camera capture (`getUserMedia`) requires HTTPS or `localhost` in most browsers. When opened via `file://`, Snap & Estimate automatically falls back to photo upload / drag-and-drop.

## Disclaimer

Calorie, macro, fiber, and photo-based food weight estimates are for informational meal planning only and are not medical advice.
