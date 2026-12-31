# Project Summary — Testing Arena (Levels of Testing Lab)

An interactive, standalone single-file web application (`testing_demo.html`) built with plain **HTML, CSS, and JavaScript** — **no backend server, no build step, and no external JS libraries**. (Google Fonts `Unbounded`, `Inter`, and `JetBrains Mono` are linked with system font fallbacks.)

Its purpose is to demonstrate how real application logic (`auth`, `add`, and DOM form handlers) can be tested live in the browser across four software testing levels (**Unit**, **Integration**, **System**, and **Acceptance**) using isolated in-memory test sessions, three toggleable bug switches, forensic failure explanations, and a custom unit test builder.

---

## 1. Repository Files

| File | Description |
| --- | --- |
| `testing_demo.html` | **Main application** (2,972 lines, 130,525 bytes) — complete HTML, CSS, SVG animations, test engine, and UI logic in one file |
| `README.md` | Concise project overview, test matrix, bug details, and run instructions |
| `PROJECT_SUMMARY.md` | This comprehensive feature & demo summary |
| `Testing Arena.html` | Reference prototype whose scroll-morphing visual system inspired the final UI |
| `Testing Arena - Claude.pdf` | Earlier visual reference PDF |

---

## 2. How to Run

1. **Direct open (no server required):** Double-click `testing_demo.html` in any web browser.
2. **Local static server (optional):**
   ```powershell
   python -m http.server 8000 --bind 127.0.0.1 --directory "F:\Softwaretesting (2)\Softwaretesting"
   ```
   Open: `http://127.0.0.1:8000/testing_demo.html`

**Demo Credentials:**
- **Username:** `student`
- **Password:** `test123`

---

## 3. Visual Design & Dynamic Motion System

Built on the scroll-morphing visual system of `Testing Arena.html` with refined phase boundaries and rounded brutalist controls:

- **Scroll-Morphing Phase Backgrounds (`IntersectionObserver` + `transition: background 0.7s`):**
  - Hero: Deep Plum **`#14061f`** (white text)
  - Live app: Royal Purple **`#4b16a8`** (white text, hot-pink `#ff3d8b` card shadow)
  - Unit Arena: Cobalt Blue **`#2b59ff`** (white text)
  - Integration Arena: Electric Teal **`#00c2a8`** (dark `#14061f` text)
  - System Arena: Vivid Orange **`#ff7a1a`** (dark `#14061f` text)
  - Acceptance Arena: Hot Pink **`#ff3d8b`** (dark `#14061f` text)
  - Scoreboard: Deep Plum **`#14061f`** (white text, neon lime `#d4ff3f` & `#000000` console)
- **Light Rounded Phase Boundaries:** Every section sits inside a subtle translucent rounded frame (`border-radius: 32px`, `1.5px solid rgba(255,255,255,0.22–0.45)`, subtle light fill) so each phase reads cleanly against the morphing backdrop.
- **Brutalist Rounded-Rectangle Buttons & Switches:** `border-radius: 10px`, bold `2.5px solid #14061f` border, hard offset black shadow (`5px 5px 0`), lifting to `7px 7px 0` on hover and pressing cleanly into `1px 1px 0` on click. Primary buttons shift from lime `#d4ff3f` → hot pink `#ff3d8b` when bug mode is active.
- **Persistent Global FX:**
  - Fixed `6px` top scroll progress bar (`#bar`)
  - Right-edge scroll-following wiggling `🐞` rail (`#scroll-bug`) that **speeds up** when any bug switch is ON
  - 14 scroll-animated floating background objects (`🐞`, `🔍`, `{ }`, `✓`, `●`, `▲`)
  - Sticky red bug warning banner (`#bug-warning-banner`) listing every active bug, pulsing once when a new bug is enabled
  - **60-piece confetti burst** when all 8/8 official tests pass
  - Toast notifications for login, logout, custom checks, and suite completion (suppressed during automated runs)

---

## 4. Complete Feature Breakdown by Section

### Section 1 — Hero (`#hero-section`)
- Wide **`Unbounded`** display title (`Testing Arena`), lead subtitle, **`8 Live Checks`** badge, and CTAs (`Start testing`, `Open scoreboard`).
- Looping inline **SVG code scanner** (`#hero-svg`) where the magnifying glass sweeps across code lines, locks onto a wiggling bug, and pops a pink target burst mark (`#hero-bug-mark`) before looping.

### Section 2 — Live Browser App (`#demo-section`)
- White rounded `.panel` (`#app-card`) with signature **`14px 14px 0 #ff3d8b`** offset shadow.
- **Login Screen (`#login-section`)**:
  - Uses `auth(name, password)` with `novalidate` so blank inputs go through JS validation.
  - Pill inputs (`Username`, `Password`), **`Show password`** toggle, inline **`Log in`** button, error alert (`Missing fields` / `Invalid credentials`), and shake animation on invalid credentials.
- **Calculator Screen (`#calculator-section`)**:
  - **Slides horizontally** into view on login (`view-slide-in-right`) and back on logout (`view-slide-in-left`).
  - Displays `Signed in as <username>` and **`Log out`** button.
  - Validates inputs via `parseCalculatorInputs(rawX, rawY)` (rejects blank and non-finite inputs).
  - Calls real `add(x, y)` and **animates result counting up/down** (`animateCalcResult`), including **negative** results (styled in red) and **decimal** results with exact final precision and a scale pop.

### Section 3 — Four Testing Level Arenas (`#levels-section`)
Each arena has a header with status pill (`Not run` / `Running` / `Passed` / `Failed`), a **`Bug Caught`** badge (shown on failure), a per-level **Run** button with inline spinner/status icon, a **Filter scoreboard** button, and interactive **3D flip-card tickets** (`280 × 192px`, `10px 10px 0 #14061f` shadow):
- While tests run, each card **lights up in turn** (`is-active-test`), then **flips in place** (`rotateY(180deg)`) to show lime **`Pass`** or crimson **`Fail`** (with shake on failure) and Expected vs Actual.
- Desktop cards tilt subtly (±5°) toward the pointer and flip manually on click, `Enter`, or `Space`.
- **Unit Arena (`#block-unit`)** also contains the **Custom Test Builder** (detailed in Section 7 below).

### Section 4 — Scoreboard & Telemetry (`#scoreboard-section`)
- **3 Independent Bug Switches** (see Section 6) + **`Run all tests`** + **`Reset`**.
- **Animated SVG Donut Chart** (`#donut-chart`, `180px`, `#d4ff3f` pass / `#ff3d8b` fail arcs) with percentage pop and `Not run yet` status.
- **Animated Counters** (`TOTAL`, `PASS`, `FAIL`), **`LAST RUN`** timestamp, percentage label, and thin **progress bar** with moving scan beam.
- **Black `LIVE LOG` Terminal (`#terminal-output`)**: Pure `#000000` console with lime `#d4ff3f` text typing out commands, individual `[ID] PASS/FAIL | ...` lines with a blinking cursor, and a summary line.
- **Sequential Pipeline Strip**: 4 clickable level chips (`Unit`, `Integration`, `System`, `Acceptance`) whose fill bars grow left-to-right in test order and toggle level filtering.
- **Summary Banner & Filter Bar**: Displays `<passed> of <total> tests passed`; status tabs (`All`, `Passed`, `Failed`) and active level filter reset (`Show all`).
- **Results Table (`#test-results-table`)**: New rows slide in smoothly; clicking or pressing `Enter`/`Space` expands inline detail (`Input | Expected | Actual`); every **failed** row displays a **`"Why did this fail?"`** forensic explanation box directly underneath.

---

## 5. Official Test Suite (8 Live Checks)

All DOM-level tests (`IT-`, `ST-`, `AT-`) run inside **`createIsolatedTestSession()`** — detached in-memory forms sharing `processLoginForm` and `processCalcForm` so automated runs never wipe the user's visible login/calculator state. Each test executes inside `try/catch`.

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

- **All bugs OFF:** **`8 of 8 tests passed` (100%)** + confetti burst.

---

## 6. Injectable Bugs & Failure Explanations

Every switch modifies the **real app logic** and the **isolated test session** dynamically (never hardcoded). Activating any bug switches the page into warning mode (`body.is-bug-mode`), shifts primary buttons to `#ff3d8b`, updates & pulses the sticky warning banner listing all active bugs, and speeds up the scroll bug.

| Bug Switch | Element ID | Logic Change | Failing Official Tests (Only This Bug ON) | Score |
| --- | --- | --- | --- | --- |
| **Bug in `add()`** | `#inject-bug-checkbox` | `add(x, y)` returns `a - b` | `UT-001` (`-1`), `UT-002` (`-2`), `ST-001` (`-2`) | **5 / 8 (63%)** |
| **Any password for `student`** | `#inject-auth-bug-checkbox` | `auth()` returns `"Success"` for `"student"` with any non-empty password | `IT-002` (`Success`) | **7 / 8 (88%)** |
| **Calculator opens on fail** | `#inject-gate-bug-checkbox` | `processLoginForm()` opens the calculator even when `auth()` fails | `AT-001` (`Missing fields; calculator visible`) | **7 / 8 (88%)** |
| **All 3 bugs ON together** | All 3 checked | All 3 mutations active simultaneously | `UT-001`, `UT-002`, `IT-002`, `ST-001`, `AT-001` | **3 / 8 (38%)** |

> **Why `UT-003` passes even with Bug 1 ON:** `add(0, 0)` subtracts `0 - 0`, which still equals `0` — demonstrating why weak/zero-only assertions can miss real defects.

### `"Why did this fail?"` Forensic Boxes
Under every failed test in `#test-results-table`, a keyboard-accessible `<details>` card shows:
1. **Expected vs Actual**
2. **Plain-language cause** based on `lastRunBugSnapshot` (the exact switches active when that test run started)
3. **Faulty line of code**:
   - `add()` bug → `return isAddBugInjected() ? a - b : a + b;`
   - Auth bug → `if (isAuthBugInjected() && name === VALID_USERNAME) return "Success";`
   - Gate bug → `if (isGateBugInjected()) { refs.loginSection.hidden = true; refs.calcSection.hidden = false; }`

---

## 7. Custom Test Builder (Unit Arena)

Inside `#block-unit`, a dedicated white `.panel` (`#custom-test-builder`) lets users run ad-hoc checks against the **real `add(x, y)`** function:
- Inputs: **First (`x`)**, **Second (`y`)**, **Expected**.
- Validation (`parseCustomTestInputs`): rejects empty/whitespace values and non-finite inputs (`Infinity`, `NaN`, non-numeric text) with an inline alert.
- Displays **Pass** (lime) or **Fail** (crimson) with `"Why did this fail?"` explaining whether the `add()` bug was active or the expected value didn't match.
- Completely **separate** from the 8 official tests, header count (`8 Live Checks`), scoreboard counters, donut chart, and pipeline strip.

---

## 8. Accessibility, Responsiveness & Reset

- **Keyboard Accessibility**: Visible `:focus-visible` outlines tuned for dark and bright phases; `Enter` / `Space` toggles flip cards, expandable table rows, and `<summary>` failure boxes; semantic ARIA roles (`alert`, `status`, `switch`, `progressbar`, `tablist`, `aria-live`).
- **Reduced Motion**: Respects `prefers-reduced-motion: reduce` — disables loops/transitions/typing/confetti/tilt/scroll objects and renders test runs synchronously.
- **Responsive Breakpoints**: Adapts cleanly at `max-width: 1023px` (stacked hero, 2-column pipeline & custom form) and `max-width: 639px` (compact phase frames, stacked inputs/controls, single-column tickets & pipeline).
- **One-Click `Reset` (`resetAll()`)**: Turns all 3 bug switches OFF, removes bug mode & hides banner, cancels all reveal/typing timers, clears custom tests & inputs, resets counters/donut/pass-rate/progress/timestamp/pipeline/filters/table/terminal, unflips all 8 cards, and resets the Live app back to Login.

---

## 9. Quick Step-by-Step Live Demo Flow

1. **Hero** — Highlight the title, `8 Live Checks`, looping SVG scanner, scroll bar, wiggling `🐞`, and floating scroll glyphs.
2. **Live app** — Show blank `Missing fields`, wrong password shake, `Show password`, valid `student` / `test123` slide transition, `4 + 6 = 10`, `-8 + 3 = -5` (red), and `Log out`.
3. **Scroll through Arenas** — Show morphing colors, phase boundaries, 3D card tilt, and manual flip.
4. **Baseline run (all bugs OFF)** — Click **`Run all tests`** → `8 / 8` (`100%`), cards flip lime, live log types out, **confetti bursts**. Demo row expansion & status/level filters.
5. **Bug 1 ON (`add()` subtracts)** → `5 / 8` (`UT-001`, `UT-002`, `ST-001` fail; `UT-003` still passes because `0 - 0 = 0`); open **`Why did this fail?`**.
6. **Bug 2 ON (any password for `student`)** → Show wrong password logs in on Live app; run suite → `7 / 8` (`IT-002` fails).
7. **Bug 3 ON (calculator opens on fail)** → Show blank password still opens calculator; run suite → `7 / 8` (`AT-001` fails).
8. **All 3 bugs ON** → Warning banner lists all 3; run suite → `3 / 8` (5 failures explained).
9. **Custom Test Builder** — Reject empty / `Infinity` / `abc`; run `5 + 3 = 8` with Bug 1 ON (Fail, `2`) and OFF (Pass); confirm official `8` count is untouched.
10. **Reset** — One click returns everything to its clean initial state.

---

## 10. Verification Summary

Verified against `testing_demo.html` via automated Node `vm` + DOM harness:
- Static checks: CSS braces balanced, JS syntax valid, all `getElementById()` references exist, HTML tags balanced, focus/reduced-motion/responsive rules present.
- Bug matrix: **8/8** (all off), **5/8** (`add()` bug), **7/8** (auth bug), **7/8** (gate bug), **3/8** (all 3 bugs).
- Custom Test Builder validation & isolation, **`Reset`** cleanup, and `prefers-reduced-motion` synchronous execution all verified passing.
