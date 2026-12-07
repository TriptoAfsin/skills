# Native apps: mobile and desktop

Use this file instead of the browser viewport matrix when intake Q8 or the repo says the product is a **native mobile
app** (Expo / React Native, SwiftUI, Jetpack Compose, Flutter) or a **desktop app** (Electron, Tauri, native). A
web app that people open on a phone is still web: use [responsive.md](responsive.md) and `mobile-native`.

The rest of the flow is unchanged: intake, directions, one Artifact, the choice, `DESIGN.md`, build, polish, verify.
What changes is the sizes you design for, the platform conventions, and how you check the result.

## The device matrix

**Mobile** (points / dp):

| Name | Size | Stands for | When |
|---|---|---|---|
| `small` | 375×667 | iPhone SE, small Android: the tightest screen still in use | always |
| `phone` | 393×852 | iPhone 15/16, Pixel 8: the main target | always |
| `large` | 430×932 | Pro Max / large Android: wide rows, thumb reach | always |
| `android` | 360×800 | common Android, with its own navigation bar | when Android ships |
| `landscape` | 852×393 | phone held sideways | only if the app supports rotation |
| `tablet` | 820×1180 | iPad / Android tablet | only if the app supports tablets |

**Desktop** (window sizes):

| Name | Size | Stands for | When |
|---|---|---|---|
| `min` | the app's minimum window (default 800×600) | the smallest window the app allows: set one if none is set | always |
| `default` | 1280×800 | the size the app opens at | always |
| `max` | 1920×1080, maximised | big monitor: empty edges, long lines | always |

Check each in **light and dark**, and mobile at **the largest text size** too (see Verify).

## While designing (steps 2–4)

- **Platform conventions first.** Say per direction what follows iOS (Human Interface Guidelines) and what follows
  Android (Material 3) when both ship: navigation (tab bar vs navigation bar), back (edge swipe vs system back), sheets,
  pickers, alerts, typography (SF vs Roboto, or one brand face on both). A direction may unify the two on purpose; say so.
- **Desktop conventions:** macOS (traffic lights top-left, menu bar, sidebar) vs Windows (title-bar buttons top-right,
  in-window menus). Keyboard shortcuts and a visible focus state for every action. Hover is allowed on desktop.
- **Mock-ups:** the Artifact still holds every direction, as HTML in device-sized `<iframe>`s from the matrix (same
  method as [artifact-mockups.md](artifact-mockups.md)), each with the platform's safe areas drawn: status bar, notch or
  Dynamic Island, home indicator, Android navigation bar, desktop title bar. Label them as mock-ups of a native screen.
- **Touch:** targets at least 44×44 pt (iOS) and 48×48 dp (Android), primary actions in thumb reach, nothing that only
  works with a long-press without another way to reach it.
- **Text grows.** Layouts survive the system's largest text size (iOS Dynamic Type up to the accessibility sizes,
  Android font scale 2.0): rows wrap rather than truncate the important part, and fixed-height bars grow.
- **Keyboard:** a form screen shows where the focused field sits when the keyboard is up.

## While building (step 6)

- Tokens from `DESIGN.md` go into the platform's theme (handoff.md, Stack and styling). Never a raw colour in a screen.
- Safe areas from the platform (`SafeAreaView` / `react-native-safe-area-context`, `.safeAreaInset`, `WindowInsets`,
  Flutter `SafeArea`), never hard-coded padding for the notch.
- Text uses the platform's scalable units (React Native `allowFontScaling` left on, SwiftUI text styles, `sp` on
  Android, Flutter `TextScaler`). Cap scaling only on a control that truly can't grow, and say where.
- Dark mode follows the system setting unless the brief says otherwise.
- Motion: `animate-expo` for Expo / React Native, the platform's own animation APIs for native and Flutter.
- Desktop: set a minimum window size, persist the window size, and support the OS light/dark setting and high-DPI scaling.

## Verify (steps 3 and 8)

Pick the tool by `lean-flow` → `references/cli.md` §0 (the user's, then the repo's, then what's installed). Screenshots
go in the session scratchpad, named `<screen>-<device>-<light|dark>[-bigtext].png`. Look at every screenshot.

**Android (emulator or device, via `adb`):**

```bash
adb exec-out screencap -p > $SCRATCH/home-phone-light.png
adb shell cmd uimode night yes                     # dark mode (no = light)
adb shell settings put system font_scale 2.0       # largest text; put it back to 1.0 after
adb shell wm size 1080x2400                        # another screen size; `adb shell wm size reset` after
```

**iOS (simulator, macOS only):**

```bash
xcrun simctl io booted screenshot $SCRATCH/home-phone-light.png
xcrun simctl ui booted appearance dark             # light to go back
xcrun simctl ui booted content_size accessibility-extra-extra-extra-large   # `large` is the default
```

- **No Mac (Windows, Linux, a cloud agent):** iOS runs on the EAS Simulator (`expo:eas-simulator` skill). It's a
  paid EAS service, so ask before starting a session and stop it when done. Otherwise say plainly that iOS wasn't checked.
- **Driving the app** (tapping through a flow, opening sheets): `agent-device` via the `expo:eas-simulator` skill's
  controller reference, or the platform's UI tests (Maestro, XCUITest, Espresso, Flutter integration tests) if the repo has them.
- **Expo / React Native:** `npx expo run:android` or `run:ios` (or the dev client), then the commands above.
- **Flutter:** `flutter run -d <device>`, then the commands above. Golden tests for the key screens if the repo uses them.
- **Electron:** `agent-browser` (`agent-browser skills get electron`) or Playwright's Electron support. Resize the
  window to each size in the desktop matrix and screenshot each.
- **Tauri:** check the frontend at the desktop window sizes with the browser CLI in [responsive.md](responsive.md),
  then one pass in the real window (`tauri dev`) for the title bar, menus and native dialogs.
- **Native desktop (SwiftUI/AppKit, WinUI, GTK):** the platform's previews or UI tests. If nothing can drive it, ask
  the user for screenshots at the three window sizes.

Report a device × appearance × text-size table with a result per cell, and attach the phone (or default window)
screenshots in light and dark. Say which cells weren't checked and why (no Mac for iOS, no device for haptics).
**Put every setting back** (font scale 1.0, light or the user's appearance, `wm size reset`) and stop any emulator,
simulator or EAS session you started (`lean-flow` → cleanup).
