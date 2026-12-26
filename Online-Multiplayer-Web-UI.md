# Online Multiplayer Web UI

NumUp includes a zero-dependency Python multiplayer web server (`ThreadingHTTPServer` + Server-Sent Events + SQLite) with a responsive drag-and-drop tabletop interface.

## Screenshots

### Tabletop Play (Equation Builder, Live Total & Scoreboard)
![NumUp Web UI — Active Tabletop Play](https://raw.githubusercontent.com/hrabbit/numup/main/reports/assets/screenshots/web_active_play.png)

### Room Creation & Open Tables Dashboard
![NumUp Web UI — Create & Join Rooms Dashboard](https://raw.githubusercontent.com/hrabbit/numup/main/reports/assets/screenshots/web_dashboard.png)

<details>
<summary>Sign-In & Registration Screen</summary>

![NumUp Web UI — Sign-In & Registration](https://raw.githubusercontent.com/hrabbit/numup/main/reports/assets/screenshots/web_login.png)

</details>

## Launch Locally
```bash
python3 -m web.server --port 8080
```
Open **`http://localhost:8080`** in your browser.

## Key Features
- **Accounts & Stats**: Register and sign in (salted PBKDF2 passwords stored locally in `web/numup.db`).
- **Configurable Rooms (2–6 Players)**:
  - Table layouts: **Standard (`NN op N`)** or **Advanced BODMAS (`NN op N op N`)**
  - Timers: **Unlimited (No Timer)** or shared countdown clocks (`45s`, `60s`, `90s`, `120s`)
  - Division: **Exact Whole Numbers** or **Rounded (Kid Friendly)**
  - Table replacement order: **Catch-Up (`loser_last`)** or **Reward (`winner_last`)**
  - Host can **Abandon Room** from either the main dashboard or inside the room.
- **AI Bot Opponents**: Fill empty seats with bots at three skill levels:
  - **Novice (Kid)** — 1-op single-digit math
  - **Casual** — 1-op with compound digits
  - **Expert (Adult)** — full 2-op BODMAS solver
- **Drag-and-Drop Gameplay**:
  - Drag cards from your hand into the **Equation Builder** (or click to add).
  - Drag staged cards **left and right** to reorder, or drag them **back to your hand**.
  - Live **`YOUR TOTAL`** hero readout mirrors the **`TARGET`** hero above it—no paper required.
  - Optional discard of up to **1 unused Number + 1 unused Operator** before refilling.
  - Interactive **Table Replacement**: draw a Number or Operator card face up, inspect your hand, and drag it onto any highlighted table slot.
