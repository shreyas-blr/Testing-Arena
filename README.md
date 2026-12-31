# Testing Arena — Levels of Testing Lab

A standalone single-file web application (`testing_demo.html`) built with plain HTML, CSS, and JavaScript — no backend server, no build step, and no external JS libraries. (Google Fonts `Unbounded`, `Inter`, and `JetBrains Mono` are linked with system font fallbacks.)

## Project Aim

Demonstrate how small, testable functions (`auth`, `add`, and UI/validation helpers) can be exercised live in the browser across four software testing levels (**Unit**, **Integration**, **System**, and **Acceptance**), using isolated in-memory test sessions and three toggleable bug switches so results, failure explanations, and custom checks are all computed dynamically.

## Demo Login Details

- **Username:** `student`
- **Password:** `test123`

## How to Run

### Option 1 — Open Directly (No Server)
Double-click or open `testing_demo.html` in any web browser.

### Option 2 — Local Static Server (Optional)
From the project folder, run:

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Then open:

```text
http://127.0.0.1:8000/testing_demo.html
```

## What Is Present in the App

1. **Hero (`#hero-section`)**: Title, live check count (`8 Live Checks`), CTA links, and a looping SVG animation where the magnifying glass scans the code, finds the bug, and marks it.
2. **Live Browser App (`#demo-section`)**: Simulated browser frame containing:
   - **Login Screen (`#login-section`)**: Uses `auth(name, password)` with `novalidate`, floating labels, **Show password** toggle, and shake feedback on invalid credentials.
   - **Calculator Screen (`#calculator-section`)**: Slides into view after login, displays `Signed in as <username>`, validates inputs with `parseCalculatorInputs(rawX, rawY)`, calls `add(x, y)`, animates result counting (including negative and decimal values), and includes **Logout**.
3. **Four Level Arenas (`#levels-section`)**:
   - **Unit Arena (`#block-unit`)**: 3D flip-card tickets for `UT-001`–`UT-003`, per-level run button, **Filter scoreboard** button, and the **Custom Test Builder**.
   - **Integration Arena (`#block-integration`)**: Tickets for `IT-001`–`IT-002`, per-level run button, and filter button.
   - **System Arena (`#block-system`)**: Ticket for `ST-001`, per-level run button, and filter button.
   - **Acceptance Arena (`#block-acceptance`)**: Tickets for `AT-001`–`AT-002`, per-level run button, and filter button.
   - While tests run, cards light up in turn and flip in place to show pass/fail. Desktop cards tilt subtly toward the pointer.
4. **Scoreboard — Results & Telemetry (`#scoreboard-section`)**:
   - **3 Injectable Bug Switches** + **Run all tests** + **Reset**
   - **Progress bar** with scan beam and status message
   - **Animated counters** (`TOTAL`, `PASSED`, `FAILED`), **SVG donut chart** with animated arcs, **Pass Percentage**, and **Last Run** timestamp
   - **Clickable pipeline strip** (`Unit`, `Integration`, `System`, `Acceptance`) that fills sequentially per level and toggles level filtering
   - **Status filter tabs** (`All`, `Passed`, `Failed`) and active level filter reset
   - **Expandable results table** with sliding row entrance, inline detail rows, and **"Why did this fail?"** failure explanations under every failed test
   - **Live terminal log** typing out test commands, individual results, and summary lines
5. **Global Overlays**: Ambient blurred background shapes/icons, scroll-following bug rail (speeds up when bugs are active), sticky warning banner listing every active bug, and toast notifications (suppressed during automated runs).

## Official Test Cases (8 Live Checks)

All DOM-level tests (`IT-`, `ST-`, `AT-`) run against `createIsolatedTestSession()` — detached in-memory forms sharing `processLoginForm` and `processCalcForm` so automated runs do not overwrite the visible login/calculator state.

| ID | Level | Description | Input | Expected |
| --- | --- | --- | --- | --- |
| `UT-001` | Unit | `add(2,3) gives 5` | `add(2, 3)` | `5` |
| `UT-002` | Unit | `add(-1,1) gives 0` | `add(-1, 1)` | `0` |
| `UT-003` | Unit | `add(0,0) gives 0` | `add(0, 0)` | `0` |
| `IT-001` | Integration | Login form with `student`/`test123` shows `"Success"` | `student / test123` | `Success` |
| `IT-002` | Integration | Login form with `student`/`abc` shows `"Invalid credentials"` | `student / abc` | `Invalid credentials` |
| `ST-001` | System | Log in, then add 4 and 6 through the screen; result is 10 | `student / test123; 4 + 6` | `10` |
| `AT-001` | Acceptance | Empty password shows `"Missing fields"` and calculator stays hidden | `student / (empty)` | `Missing fields; calculator hidden` |
| `AT-002` | Acceptance | Empty username with password `test123` shows `"Missing fields"` | `(empty) / test123` | `Missing fields` |

With **all 3 bug switches off**, running all tests produces **`8 of 8 tests passed` (100%)**.

## Injectable Bugs (3 Independent Switches)

Each switch changes the real app logic **and** the isolated test session dynamically. Enabling any bug switches the page accent to a warning state, pulses the sticky warning banner once (listing all active bugs), and speeds up the scroll bug. Clicking **Reset** turns all three switches off and clears all state.

| Switch | ID | Actual Logic Change | Failing Official Tests | Score (Only This Bug ON) |
| --- | --- | --- | --- | --- |
| **Bug 1: `add()` subtracts** | `#inject-bug-checkbox` | `add(x, y)` returns `a - b` instead of `a + b` | `UT-001` (`-1`), `UT-002` (`-2`), `ST-001` (`-2`) | **5 of 8 (63%)** |
| **Bug 2: any password for `student`** | `#inject-auth-bug-checkbox` | `auth()` returns `"Success"` for `"student"` with any non-empty password | `IT-002` (`Success`) | **7 of 8 (88%)** |
| **Bug 3: calculator opens on failed login** | `#inject-gate-bug-checkbox` | `processLoginForm()` hides login and opens the calculator even when `auth()` fails | `AT-001` (`Missing fields; calculator visible`) | **7 of 8 (88%)** |

With **all 3 bugs ON**, **`3 of 8 tests passed` (38%)** — `UT-001`, `UT-002`, `IT-002`, `ST-001`, and `AT-001` fail. (`UT-003` still passes when subtracting because `0 - 0 === 0`.)

## Failure Explanations

Under every failed test in the scoreboard table, an expandable **"Why did this fail?"** box (`<details>`/`<summary>`, keyboard-accessible) displays:
- **Expected vs Actual**
- A **plain-language cause** based on the bug switches that were active when that test run started
- The **faulty line of code** responsible

## Custom Test Builder (Unit Arena)

Inside the Unit Arena (`#custom-test-builder`), you can enter `x`, `y`, and an expected result and run it directly against the real `add(x, y)` function:
- Rejects empty/blank or non-finite inputs (`NaN`, `Infinity`, non-numeric text) with an inline alert.
- Displays **Pass** or **Fail** (plus `"Why did this fail?"` on failures, reflecting whether the `add()` bug switch is active).
- Stays completely separate from the 8 official tests, scoreboard counters, donut chart, and pipeline strip.

## Accessibility & Responsiveness

- Keyboard support (`:focus-visible` outlines tuned for both light and colored/dark backgrounds, `Enter`/`Space` toggling for flip cards, expandable table rows, and `<summary>` failure explanations).
- Full `prefers-reduced-motion: reduce` support (disables loops/transitions/typing/tilt and renders test runs synchronously).
- Responsive layouts at `max-width: 1023px` and `max-width: 639px` (single-column bug switches, custom builder form, cards, counters, and scrollable results table).
