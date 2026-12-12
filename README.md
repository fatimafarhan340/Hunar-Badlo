# Hunar Badlo — Har hunar qeemati hota hai

**No money? No problem. Here, your skill is your money, and your time is your wealth.**

Hunar Badlo is a community time-exchange platform for Pakistan. Help someone with your
skill, earn Waqt Credits for the actual hours you gave, and spend those credits on the
help you need. A stitching job that takes three hours earns three credits. A one-hour
maths lesson earns one. Fair, simple, written down.

## Who it is for

Neighbours in villages and mohallas across Pakistan — especially people who have
valuable skills but little money, and people who may not read English menus.

- **All 165 districts of Pakistan** grouped across 7 provinces/territories, with 18
  rural priority districts first and 56 Islamabad sectors included (plus manual area
  entry).
- **33 built-in skills + unlimited custom skills** — everyday community skills
  (stitching, maths, cycle repair, cooking, plumbing, embroidery, mehndi, farming,
  livestock, masonry, mobile repair, Quran teaching, elderly care) alongside
  professional skills (doctor advice, engineering, legal guidance, accounts/tax,
  graphic design, video editing, science, IELTS, translation). Every skill uses a real
  photograph, and anyone can add unlimited custom skills.
- **English / اردو (RTL)** — one tap switches the full experience between English and
  real Urdu script with right-to-left layout.
- **Offline language helper** — type or speak your need in Roman Urdu, Urdu script, or
  English (e.g., `"meri cycle kharab hai"` or `"میری سائیکل خراب ہے"`), and the
  in-browser classifier predicts the right skill and fills your card.
- **Voice guide** — press **"Listen to Guide / رہنمائی سنیں"** for bundled Urdu and
  English recorded audio guidance, step by step.
- **Credits Portal & Waqt Parchi** — balances, `-3` balance floor protection, pending
  exchanges, full transaction ledger, top contributors, area-wise circulation, and
  downloadable PNG Waqt Parchi receipts. Credits move only after work is confirmed done.
- **Auto Demo** — one click runs the narrated 7-step story walkthrough automatically.

## How matching works

Hunar Badlo searches for direct 2-person swaps, 3-person chains, 4-person chains (such as
Fatima → Shazia → Imran → Ali), and credit-mode matches (earn, spend, or earn + spend),
prioritising people in the same area, strong trust, and fair balances.

## Run it

Open `index.html` in any modern browser. Keep the `audio/` and `images/` folders next
to it. No build step, no server, no account, and no API key required.

For browser microphone voice input, open the site over `https` (for example via GitHub
Pages), because browsers block microphones on `file://` URLs.

## Tech

Vanilla HTML, CSS, and JavaScript. The language helper is a multinomial Naive Bayes
classifier implemented from scratch in JavaScript and trained live in the browser on
labelled Roman Urdu, Urdu script, and English phrases across all 33 skills. Matching is
transparent graph cycle search with scoring rules. State (including custom skills) is
persisted in `localStorage`.

## Honest labels

Sample members and market rates are fictional demo data and are labelled in the app.
Savings figures are estimates. Work confirmation is simulated in this single-device
prototype. Built during Hack n' Connect (GIKI), Venturethon, with AI assistance for
code generation as the rules allow.
