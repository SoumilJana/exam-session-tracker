# Focus · exam sessions

A minimal Pomodoro timer and session tracker built on the 12-hour study schedule (50/10 cycles, I–XII, cycles I–V deep), with a live Now / Next card, exam countdown with module progress, plan-vs-done timeline and a phone-pickup tally. Every finished cycle is written as one row in the `## Session Log` section of `exam-prep-progress.md`, so the progress log is the database.

## How it is set up

- **App:** `index.html`, in a **public** repo (`exam-session-tracker`), served by GitHub Pages.
- **Database:** `exam-prep-progress.md`, in a **private** repo (`exam-prep-log`). Private repos are free; only the Pages site needs to be public, and the page holds no personal data.
- The page reads and writes the log through the GitHub API with a token you paste into **settings** once. The token stays in that browser only.

## One-time setup

1. On github.com, create a repo `exam-prep-log`, **Private**, with a README.
2. Upload `exam-prep-progress.md` to it (Add file → Upload files).
3. Create a repo `exam-session-tracker`, **Public**, and upload `index.html`.
4. In `exam-session-tracker`: Settings → Pages → Source: *Deploy from a branch* → `main` / root → Save. The site appears at `https://soumiljana.github.io/exam-session-tracker/`.
5. Make a token: GitHub → Settings → Developer settings → Fine-grained tokens → Generate. Repository access: **Only select repositories → exam-prep-log**. Permissions: **Contents: Read and write**. Nothing else.
6. Open the site → **settings** → paste the token, owner `SoumilJana`, repo `exam-prep-log`, path `exam-prep-progress.md`, branch `main`.

## Using it

- Type what you are working on, pick Deep or Light, press **Start** (or Space).
- When the focus time ends you hear a chime and the break starts. Type the result (e.g. "14/20 right") and press **Save to log**.
- **End & log** stops a cycle early and logs the minutes you actually did.
- If GitHub can't be reached, the session is kept in the browser and written next time.
- **Now / Next** and **Plan vs done** read the `## Plan Blocks` section (agents write it when they plan a day). Study blocks are the numbered cycles (C1, C2 …): ✅ if you logged 60%+ of the block, ⚠️ if less, ❌ if nothing, ● now.
- **Exams** read the `## Exam countdown` table. The next exam shows cycles per module, counted from your task names (e.g. "CN numericals" counts for CN).
- **📱 button** (or the P key): tap every time you pick up your phone during a cycle. The count is saved with the result as `📱 2`.

## Rules for agents

GitHub (`exam-prep-log`) is the master copy of the log. Pull before editing and push after. Rows in `## Session Log` are written by this app: read them, don't edit them.
