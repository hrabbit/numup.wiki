<p align="center">
  <img src="https://raw.githubusercontent.com/hrabbit/numup/main/reports/assets/numup_logo.png" alt="NumUp Logo" width="200" />
</p>

# Welcome to the NumUp Wiki

**NumUp** is a fast-paced, simultaneous-play **2–6 player** math card game designed for family game nights, classrooms, and tabletop play (15–20 minutes per game).

## Wiki Pages
- **[Player Rulebook](Player-Rulebook)** — Complete playtest rules, worked example round, team play modes, and quick-reference card.
- **[Game Design Specification](Game-Design-Specification)** — Locked mechanics, simulation test matrix, and balance KPIs.
- **[Balance Simulation Results](Balance-Simulation-Results)** — Monte Carlo data across 2–6 players (layouts, hand sizes, catch-up replacement, mixed adult/child parity, and team modes).
- **[Printable Card Decks](Printable-Card-Decks)** — Download and print the guillotine-ready A4 card decks (Compact 4-page & Standard playing-card size).
- **[Online Multiplayer Web UI](Online-Multiplayer-Web-UI)** — Run the zero-dependency multiplayer web game with AI opponents and drag-and-drop card play.
- **[Mobile & Desktop App (Flutter)](Mobile-and-Desktop-App)** — Native Android, iOS, macOS, Windows, and Linux app with LAN multiplayer, QR join, AI bots, and automated 5-platform GitHub Actions builds.

## Quickstart
```bash
git clone https://github.com/hrabbit/numup.git
cd numup

# Run the online multiplayer web game (http://localhost:8080)
python3 -m web.server --port 8080

# Run the full test suite
python3 -m unittest discover -v
```
