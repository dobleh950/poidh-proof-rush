# POIDH! Proof Rush 📸

One-thumb arcade for the [poidh mobile game bounty](https://poidh.xyz/base/bounty/1584) (on-chain bounty 598, deadline Dec 12 2026).

You are a bounty hunter *and* a contributor voter:

1. **Bounty Brief (3s)** — a procedural absurd contract (12 subjects × 10 actions × 8 effects = 960 prompts).
2. **Snap Phase (15s)** — drag the viewfinder, hold to focus, release to shoot the real target. Purple-glitch **AI slop** decoys cost you a gas fee. Round 3+ adds photobombers + dark mode (tap FLASH); round 6+ adds deepfakes that look like the target (glitch aura gives them away) and 0.004 Ξ trap bounties.
3. **Contributor Vote (9s)** — swipe right = Valid Proof, left = Scam. Correct votes build your **Consensus Multiplier (×1–×5)**.
4. **Payout** — simulated ETH accumulates; mistakes pay gas penalties and reset the multiplier. Best score in `localStorage`.

End of session: an **Instant Polaroid Claim Card** renders on canvas — download it as PNG.

## Tech
- Single `index.html` (~18 KB), zero dependencies, zero external assets, works offline.
- Canvas 2D, Pointer Events, `touch-action:none` (no scroll/pull-refresh fights).
- 100% procedural Web Audio SFX (shutter, focus beep, whoosh, glitch, coin chime) + mute.
- Neo-brutalist poidh blue/white/yellow, portrait-first.

Open `index.html` in any mobile browser and hunt.
