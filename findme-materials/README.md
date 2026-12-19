# FIND ME — materials from the Claude working session

Everything produced in the planning/design chat, organised so the team can edit it.
Drop this whole folder into the repo root.

---

## business-plan/

| File | What it is |
|---|---|
| `FINDME_MIT50K_BusinessPlan.pdf` | **CURRENT.** The 2-page/2-slide business plan for MIT $50K Vietnam. 12 sections: problem, solution, why now, technology, market, competition, revenue model, unit economics, 3-year projection, go-to-market, milestones + funding ask, impact + risk. |
| `FINDME_MIT50K_200_Words.txt` | **CURRENT.** The 200-word submission text answering MIT's three criteria (technology-driven / for-profit / social impact). 197 words. |
| `archive/` | Superseded drafts. Earlier versions used $80/yr pricing and $1.36M Year-3 revenue — both wrong. Kept only for reference. |

**Still to fill in before submitting:** team member names, roles and university (footer of page 2).

**Numbers I invented and you should check:** Year-1 and Year-2 projections ($0.16M / $0.88M, 40K / 220K users) were modelled backwards from your Year-3 figure. The milestone dates and the $50K budget split are a proposal, not something the team decided.

---

## design/

| File | What it is |
|---|---|
| `family-screens.html` | Three new screens for the parent–child direction: "Add a thing together", "Weekly family note", "Family home (child's view)". Open in a browser to view. Matches the team's Fredoka/Nunito + pink/mint/lavender style. |
| `app-screens-canvas/` | Backup export of the 34-screen design canvas (`.dc.html` files + `canvas.json`). These render inside the Claude Design canvas, not standalone — this is a backup, not an editable copy. |

---

## prototype/

| File | What it is |
|---|---|
| `findme-live-test.html` | Standalone Gemini live-scan tester. Opens the camera, sends a frame every few seconds, shows found/not-found plus a bounding box. Needs HTTPS for phone camera access (host on Netlify Drop or similar). **The API key is typed in at runtime and never saved in the file.** |

---

## pitch-deck-backup/

Slide data from the earlier TraceMate deck artifact. Renders inside the Claude Slides runtime only. The current pitch deck is `FIND_ME_Pitch_Deck_MIT50K.pdf`, kept separately.

---

## Live links (not files — these stay on claude.ai)

- Pitch deck artifact: https://claude.ai/artifact/3EUiKSTW6uQGscbnYTxXTh
- Product plan doc: https://claude.ai/code/artifact/1755dcdf-9802-4ffd-a111-333a7fa90cd9
- Family screens artifact: https://claude.ai/artifact/YP8LgMdJXX9TMBsYfgADgQ
- Team design canvas: https://claude.ai/artifact/TAfVJW2pQq45XCsBuXjUw7

---

## Never commit

- Gemini API keys (`Assets/Secrets/`, any `.env`)
- Unity `Library/`, `Temp/`, `Logs/`, `iOSBuild/`
