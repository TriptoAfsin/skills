# Intake questions

Ask **one per call** with the agent's question UI (Claude Code: AskUserQuestion), in this order. Put the recommended
option first with "(Recommended)" and a one-line reason. Skip a question when the repo or brief already answers it, and
say which answer you took from where. Each answer can change or remove the next question, so read it before asking another.

| # | Ask | Example options (adapt to the brief) | Skip when |
|---|---|---|---|
| 1 | **What are we designing, and how big?** | Whole page · one section · a flow (several screens) · a single component | The brief names it exactly |
| 2 | **Who uses it, and what's the one action?** | Offer 2–3 concrete audience + action pairs inferred from the brief (e.g. "Landlords · book a call") | The product's docs or AGENTS.md say so |
| 3 | **Tone: pick an extreme** | hallmark's list: editorial · modern-minimal · atmospheric · playful (plus brutalist, luxury, technical, austere when they fit). "Clean and modern" is not a tone | An established design system fixes it |
| 4 | **How ambitious?** | Product UI (Recommended for apps, dashboards, settings, flows) · Polished marketing (Recommended for most landing pages) · Award-level showcase: one signature moment, scroll and WebGL motion, strict performance budget | It's product UI (an app screen, dashboard, form or flow): skip and take "Product UI". Only "Award-level" brings in `awwwards` (SKILL.md, Optional handoffs) |
| 5 | **Any references?** | "I'll paste a URL or screenshot" · "Use the existing site" · "No references, surprise me" | Already attached (then ask: study it, or treat it as loose inspiration?) |
| 6 | **Where is it used most?** | Mostly phones (design phone-first) · Mostly desktop · Both equally (Recommended when unknown) · Also tablets or big screens (dashboards, kiosks) | Analytics, the brief or the existing product make it clear |
| 7 | **Must-haves and no-gos** | Common ones for the brief (dark mode, Bangla support, a specific brand colour, no stock photos, must work one-handed on a phone) | Nothing is likely to be ruled in or out |
| 8 | **Stack and styling** (new projects only) | Fit the options to the platform, recommended first from Q1 and Q4. **Web:** Tailwind v4 (Recommended for apps, dashboards and React/Next with shadcn) · Vanilla CSS with custom properties (Recommended for landing, marketing, static and award-level sites) · Something else (CSS Modules, Panda, UnoCSS…). **Mobile app:** Expo / React Native with NativeWind, StyleSheet or Unistyles/Tamagui · Native (SwiftUI, Jetpack Compose) · Flutter. **Desktop app:** Tauri or Electron (then the web styling options) · Native (SwiftUI/AppKit, WinUI, GTK) | The repo already has a stack and styling (`package.json`, `app.json`, a Tailwind config or `@import "tailwindcss"`, NativeWind, a theme file, `.xcodeproj`, `build.gradle`, `pubspec.yaml`, existing stylesheets): follow it, never switch, and say what you found |
| 9 | **How many directions?** | 3 directions (Recommended) · 2 directions · 1 refined direction (when the system is fixed) | The system is fixed: then default to 2 layout variants |

## "Go ahead" or no answer

Infer the remaining answers from the brief and the repo, list them in one line ("I picked: landlords → book a call,
editorial tone, no references"), and move on to the directions. Don't ask again.

## After intake

Write a seven-line brief (what, who, action, tone, ambition, primary devices, constraints; plus stack and styling on a new project) at the top of the Artifact so the user sees what the
directions are answering.
