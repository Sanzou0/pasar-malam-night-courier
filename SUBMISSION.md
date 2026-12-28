# Pasar Malam — Night Courier
### Starfield Labs Ultimate AI Game Hackathon — submission package (local, not yet submitted)

- **Team:** Solo — Muplih / Sanzou0 (Indonesia)
- **Deadline:** 31 January 2027, 23:59 CET
- **Prize:** PS5 Pro + GTA VI per winning-team member (in-kind, not cash; Indonesia shipping unverified), certificate for all submissions, ElevenLabs special prize. Tier C filler entry.
- **Entry fee:** Free. No spending, no KYC.

## Short description
You are a courier on a motorbike at an Indonesian *pasar malam* (night market). Pick up the glowing gold parcel, deliver it to the named stall-holder NPC before the fair closes (180 seconds), and keep going — each delivery spawns the next parcel. Puddles and crowds slow you down, NPCs chat back with mood-based dialogue, and rush-hour deliveries pay bonus points. Deliver as many parcels as you can before time runs out.

## How AI was used (honest disclosure)
- **Built with an AI coding agent:** game design, all code, and all NPC dialogue were written by an AI coding agent, directed by the human entrant (concept, constraints, review). The whole game is one self-contained `index.html` (no external assets, no libraries, all art code-drawn on canvas, all dialogue original — no GTA or third-party assets).
- **In-game AI director:** the game tracks your delivery pace and adapts the fair's mood (happy / sad / rush), NPC dialogue mood, bonus scoring (rush deliveries +150 vs +100), and random slow-down events (puddles, crowds) in response to how you play.
- **NPC voices:** currently browser speech synthesis (`speechSynthesis`) speaks NPC lines on delivery/talk. An ElevenLabs Creator code (1 month, 121k credits) has been applied for with the registered email via the organizer's form; if granted, recorded ElevenLabs voices/SFX will replace the placeholder speech synthesis before final submission. No ElevenLabs audio is in the current build yet.

## Controls
- **Move:** WASD or arrow keys (desktop); on-screen arrow buttons (touch)
- **Talk / pick up / deliver:** `E` key or "Talk / Deliver (E)" button — stand near the parcel to pick it up, then near the glowing-ring NPC to deliver; talk to any NPC for mood dialogue
- **Restart:** "Restart" button
- **Goal:** maximize deliveries + score in 180 seconds

## Package contents (this folder)
- `index.html` — the complete playable game (open in any browser, works offline)
- `README.md` — short readme + AI-use note
- `SUBMISSION.md` — this file
- `video/pasar-malam-demo-720p.mp4` — ~90s gameplay demo, 1280×720 (autopilot driving the real game controls; see prep log)

## What remains before submitting
1. **Public hosting:** publish `index.html` at a public playable URL (e.g. GitHub Pages).
2. **Public repo:** push this folder to a public GitHub repository.
3. **ElevenLabs:** if the Creator code arrives, generate NPC voices/SFX, integrate, re-record demo if audio changes materially.
4. **Platform submit:** submit on the Starfield event page with playable link, repo link, video link, and the AI write-up above — well before 31 Jan 2027 23:59 CET. (An early version counts for the ElevenLabs code batch, per organizer email 2026-12-28.)
