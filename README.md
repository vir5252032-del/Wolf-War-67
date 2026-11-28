# Chawla Predicts

A free family sports-prediction game. Family members enter score predictions, earn non-redeemable points, and compare results on one browser/device.

## Ground rules
- This is a prediction game, not a wagering service.
- No money, deposits, odds, stakes, cash prizes, or redeemable points.
- Use nicknames only. Do not enter passwords, phone numbers, addresses, or other private information.

## Features
- Four categories: Sporting Club Delhi, Delhi Capitals, India senior football, and India cricket.
- Match cards, prediction lock at kickoff, score predictions, manual result entry, and a family leaderboard.
- Three points for a correct match outcome, plus two bonus points for an exact score.
- Local browser storage and JSON backup import/export.

## Important limits in this first version
- **Local-only profiles:** names and predictions are saved in the current browser. There is no login or live synchronisation between devices. Use Import / Export to move a backup.
- **Fixture snapshot, not a live sports feed:** `data/fixtures.json` is a dated list of confirmed fixtures. The Refresh Fixtures button reads that project file; it does not automatically poll clubs, federations, or sports APIs. Update the JSON when schedules change.
- **Schedule gaps:** as of 28 November 2026, the official pages checked did not provide a Delhi Capitals IPL 2027 fixture list or upcoming senior India men's football fixtures. Those tabs are ready for manually added fixtures.
- **Cricket scoring:** this version compares two entered scores for a simple family game; it is not a full cricket scoring engine.

## Publish with GitHub Pages
1. Open this repository on GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **GitHub Actions** as the source.
4. The included workflow deploys after a push to `main`. You can also run it from **Actions → Deploy Chawla Predicts to GitHub Pages → Run workflow**.
5. When the run succeeds, open the Pages URL shown by GitHub.

## Updating the fixture snapshot
Edit `data/fixtures.json`, then commit the changes to `main`. Give every match a unique ID and use ISO 8601 timestamps with India's offset (`+05:30`). Verify dates, venues, and times against the relevant official source first.

Official pages:
- [Sporting Club Delhi fixtures](https://www.scdelhi.in/fixtures)
- [Delhi Capitals](https://www.delhicapitals.in/)
- [AIFF senior national team](https://www.the-aiff.com/articles/senior-national-team)
- [BCCI 2026–27 international home-season announcement](https://www.bcci.tv/news/article/fixtures-unveiled-for-team-india-s-international-home-season-2026-27)
- [BCCI change of venue for the 13 December 2026 ODI](https://www.bcci.tv/news/article/first-odi-between-india-and-sri-lanka-shifted-from-delhi-to-visakhapatnam)

Fixture snapshot checked: **28 November 2026**.
