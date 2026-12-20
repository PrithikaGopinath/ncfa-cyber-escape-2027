# NCFA Cyber Escape 2027 — The Midnight Breach

A playable, browser-based **test prototype** containing the event landing page, all eight investigation rooms, a final override, hints, answer validation, scoring, progress saving and individual/team display modes.

## Run it

### Easiest method
1. Extract the ZIP file.
2. Open the `ncfa-cyber-escape-2027-full` folder.
3. Double-click `index.html` to open it in Chrome, Edge or Firefox.
4. Enter a display name, choose Individual or Team, and start investigating.

### Recommended method in VS Code
1. Open the extracted folder in Visual Studio Code.
2. Install the **Live Server** extension.
3. Right-click `index.html` and select **Open with Live Server**.

No package installation, account, database or internet connection is required to play (Google Fonts are optional; the page uses fallback fonts if offline).

## What's included

- Mission landing page and briefing
- Eight rooms with evidence cards, task prompts and hints
- Final boss / recovery phrase
- Answer validation and room unlocking
- Score tracking (100 points per room, 500 for final boss, minus 25 per hint)
- Local browser progress saving via `localStorage`
- Individual and team display modes
- Responsive layout for desktop, tablet and mobile

## Important limitations of this test build

This is a **local prototype for team playtesting**, not a secure production event platform.

- Correct answers are present in `app.js` and can be inspected by a technically capable participant.
- Progress and scores are saved only in the current browser on the current device. They do not sync between team members or devices.
- Team mode is a label for a shared team run on one browser; it does not provide real-time collaboration.
- There is no real login, registration, server-side validation, admin dashboard, shared leaderboard, or central database yet.
- The reset button clears the local test run.

Do not use this build for a competitive public event or collect personal information. The next development stage should move answer validation to a server-side function and add authentication, database access controls, an organiser dashboard and shared scoring.

## Facilitator answer key — keep private during blind playtesting

| Stage | Accepted answer |
|---|---|
| Room 1 — The Access Point | `CHRONOS` |
| Room 2 — The Phishing Protocol | `external-mail.example` |
| Room 3 — The Digital Footprint | `23:47` |
| Room 4 — The Crime Scene | `config.dat` |
| Room 5 — Network Under Attack | `8443` |
| Room 6 — The Insider | `C-17` |
| Room 7 — The Cryptographic Vault | `CASEY_IS_17` |
| Room 8 — The Incident Timeline | `suspicious image uploaded` |
| Final — The Midnight Override | `CHRONOS-2347-CONFIG-CASEY` |

Answers are case-insensitive and leading/trailing spaces are ignored. The Room 2 domain is accepted with or without a trailing full stop only if the entered value matches the exact domain (no trailing punctuation).

## Playtesting checklist

- [ ] Landing page and briefing are clear.
- [ ] Individual run can enter and clear all rooms.
- [ ] Team mode accepts a team name.
- [ ] Incorrect answers are rejected.
- [ ] Correct answers unlock the next room.
- [ ] Hints appear and deduct 25 points each.
- [ ] Refreshing the page preserves progress on the same browser.
- [ ] Final override completes the game.
- [ ] Reset clears progress.
- [ ] Teammates can identify confusing wording, ambiguous evidence and difficulty spikes.

## Narrative and safety notes

Chronos Digital, its staff, the incident and all records are fictional. `203.0.113.77` and `192.0.2.x` are documentation-only TEST-NET examples, not real attacker infrastructure. The story deliberately distinguishes an account being used from proving which human performed an action. The contractor identifier is a lead supported by multiple fictional artefacts, not definitive real-world attribution.
