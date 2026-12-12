# FLIP RUSH

**One tap. Two tracks. Endless rush.**

FLIP RUSH is a fast-paced, browser-based arcade game built around one central action: flip gravity to move between two tracks, avoid hazards, and keep moving. It is designed to run on both mobile and desktop browsers and includes integration points for the YouTube Playables SDK.

- **Play the game:** https://yashkgupta928-blip.github.io/Flip-rush/
- **Source repository:** https://github.com/yashkgupta928-blip/Flip-rush

> FLIP RUSH is an independent game project. The presence of YouTube Playables SDK integration does not mean the game has been accepted, approved, or published by YouTube.

## Features

### Game modes

- **Campaign:** 100 levels spread across 10 themed worlds, with level progression, stars, collectible rewards, boss stages, and increasingly demanding obstacle patterns.
- **Endless Rush:** Keep surviving as the track continues to generate. Build combos, collect rewards, and try to beat your best distance and score.
- **Daily Challenge:** A date-based challenge with a changing level and challenge modifiers.
- **Weekly Boss:** A week-based boss challenge with a changing boss encounter and modifiers.
- **New Game+:** Unlock after clearing the 100-level campaign. Levels become mirrored and faster.
- **Golden Path Bonus:** An additional bonus mode becomes available after its in-game unlock condition is met.

### Gameplay systems

- Flip between the upper and lower tracks by changing gravity.
- Avoid blocks, spinning saws, timed lasers, and other hazards.
- Collect coins and stars while maintaining a run.
- Use power-ups such as shields and magnets.
- Build near-miss combos to increase scoring and activate Fever Mode.
- Use Dash to burst forward and pass through danger during its active window.
- Use level previews and minimaps to inspect routes before playing.
- Race against a saved personal ghost from a previous attempt on supported campaign runs.
- Compare campaign results against in-game rival targets.
- Practice campaign stages from available checkpoints.

### Progression and customization

- Unlock and equip cosmetic ball skins.
- Earn coins, stars, badges, and mission rewards.
- Track campaign completion, personal bests, combos, and other statistics.
- Use gameplay modifiers such as Mirror, Overdrive, Flip Limit, Purist, and Assist Speed.
- Adjust sound, music, haptics, screen shake, trails, contrast, colorblind options, reduced motion, and minimap settings.
- Save progress with recovery support.

## How to Play

Your ball moves along one of two parallel tracks. Tap or press the flip control to switch gravity and move to the opposite track. Time each flip to pass hazards without colliding. Collect coins and stars when it is safe to do so, and use Dash and power-ups strategically.

### Controls

| Action | Mobile / Touch | Desktop / Keyboard |
|---|---|---|
| Flip gravity | Tap the play area | Click the play area, `Space`, `W`, `Arrow Up`, or `Arrow Down` |
| Dash | Tap the on-screen **DASH** button | `Shift` or `D` |
| Pause / resume | Use the in-game pause button | `Esc` or the in-game pause button |

The game also provides on-screen controls and menus for navigating modes, levels, skins, settings, and progression.

## Worlds

The campaign contains 10 themed worlds:

1. Sunrise Valley
2. Neon City
3. Cloud Kingdom
4. Laser Laboratory
5. Industrial Rush
6. Crystal Cave
7. Gravity Galaxy
8. Dark Dimension
9. Electric Storm
10. Cosmic Finale

Each world contains 10 campaign levels.

## Running Locally

FLIP RUSH is a browser game. To run a local copy:

1. Clone or download this repository.
2. Open a terminal in the repository folder containing the game's HTML entry file.
3. Start a local static web server:

   ```bash
   python3 -m http.server 8000
   ```

4. Open `http://localhost:8000` in a modern browser.

JavaScript must be enabled. The game can run as a regular browser game; YouTube Playables-specific functionality is available only when it is running in the supported Playables environment.

## Technology

- HTML5
- CSS
- Vanilla JavaScript
- HTML Canvas rendering
- Web Audio API for in-game audio
- YouTube Playables SDK integration

The inspected game build is self-contained in its HTML, CSS, and JavaScript, with the YouTube Playables SDK loaded from YouTube's SDK URL at runtime.

## YouTube Playables Integration

The game includes integration points for the YouTube Playables environment, including:

- Game readiness and first-frame readiness callbacks
- Pause and resume lifecycle events
- Platform audio-enabled state
- Cloud save loading and saving
- Score reporting
- Rewarded and interstitial ad request hooks

These integrations depend on the runtime environment and platform availability. They should be tested in the official YouTube Playables testing environment before submission. SDK hooks alone do not guarantee approval, distribution, ads, or leaderboard placement.

## Project Status

FLIP RUSH is an independent student game project developed with an AI-assisted workflow. The browser build is playable, but platform-specific behavior, device compatibility, performance, and certification should be verified through testing on real target devices and the official YouTube Playables test process.

## License

This README does not grant a license to reuse or redistribute the game. Refer to a separate `LICENSE` file, if present in the repository, for the applicable terms.
