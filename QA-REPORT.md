# SALL LOVE ❤️ — Final QA Report
**Developer:** SALL · **Review date:** 15 December 2026

## Final result
**185 passed · 0 failed · 0 JavaScript errors in the recorded checks.**

All thirteen pages and all nine games were exercised in Chromium using Playwright CLI. This is a tested static HTML/CSS/JavaScript application, not only a homepage. No backend or runtime dependency is required.

## Recorded test suites
| Suite | Passed | Failed | Evidence |
|---|---:|---:|---|
| Functional desktop | 47 | 0 | `tests/functional-results.json` |
| Arcade controls, scoring and real-time timers | 12 | 0 | `tests/arcade-results.json` |
| Responsive and touch | 60 | 0 | `tests/mobile-results.json` |
| Assets, restart, customization, progression and audio | 40 | 0 | `tests/extended-results.json` |
| Final regression, complete random outcomes and edge cases | 26 | 0 | `tests/final-results.json` |

The shipped test runner executed the final regression suite successfully: **26/26 passed**. The other four suites were executed individually with the same browser automation tooling. A final syntax validation passed for all **14 JavaScript modules**. The page/file completeness check passed.

## Passed feature checks
| Area | What was actually tested |
|---|---|
| Pages and assets | All 13 entries load; headings appear; internal navigation, stylesheet, script and image references return HTTP 200. Original SVG art renders. |
| Home and dashboard | Game links resolve; heart/completion counters render; desktop layout fits; mobile navigation opens/closes with correct expanded state. |
| YES / NO | Mouse approach and emulated touchscreen make NO escape; repeated escapes remain within the play area; desktop-to-mobile resize keeps it reachable; honest NO is respected; YES creates heart/confetti particles, saves completion and unlocks the world. |
| Love Meter | Every 10/30/50/80/100% outcome and its exact label; animated percentage reaches target; repeat reading; duplicate-action prevention; best score never decreases. |
| Kiss or Hug | All five selectable outcomes; animated highlighting; one final highlighted option; spinning disables duplicate actions. |
| Couple Quiz | Two complete 20-question turns; first answers hidden during handoff; matching answers score 100%; mixed answers plus a real timeout score 45%; countdown ticks and timeout advances; 20-row comparison table. |
| Catch My Heart | Real keyboard movement; pointer drag; emulated touch basket positioning; holding the on-screen left control; good hearts increase score; broken hearts decrease it; cloud catches deduct exactly 5; scores stay nonnegative; a real 30-second round ends, records completion/best and restarts. |
| Love Memory | Easy 8 cards, medium 16, hard 24; all three modes can be solved; mismatch counts a move and flips back; win screen, restart, timer and achievement completion; hard mobile cards stay at least 44px wide. |
| Truth or Dare | Random truth and dare; skip changes prompt; three completions finish the game; duplicate completion disabled; custom challenge saves; five completions keep round reward capped at 15. |
| Secret Love Letter | Open/close envelope; escaped customized message and names; save/restore after navigation; real file-input PNG attachment reads, saves and renders; photo removal. |
| Gift Surprise | Custom message saves and appears on opening; virtual reward appears; completion saves; rewrap resets the reveal. |
| Settings | Names, anniversary, personal message, all three themes, sound, music and volume persist; date/message display updates; PNG profile reads, renders and restores; removal; oversize image rejection. |
| Progress | Once-only completion rewards; best scores; reset cancellation; confirmed reset clears hearts/scores/completions while keeping personalization and messages; success feedback only follows successful persistence. |
| Achievements | First Love and Memory Champion through gameplay; all four badges and the 100-heart threshold additionally verified through storage/progression unit scenarios. |
| Storage failure | Malformed JSON recovers to defaults; quota failure shows clear feedback without a crash; a completion does not falsely claim it was saved. |
| Audio | CDP verifies no audio context before interaction; real mouse interaction schedules Web Audio oscillators; master gain follows saved volume; disabling music/effects stops new notes; volume zero mutes. Audible quality itself is not measured. |
| Accessibility / offline | Honest NO; keyboard canvas controls; reduced-motion animation disabling; already-loaded memory game remains interactive with network disabled. |
| Navigation / restart | All linked destinations checked; each generic restart and back action exercised; dedicated arcade, memory and gift restart actions exercised separately. |

## Responsive coverage
Every page passed no-horizontal-overflow and no-broken-image checks at **320, 390, 768 and 1024px widths**, with an 844px viewport height: 52 page/size checks. Desktop entry/assets checks ran at 1440 × 1000. Separate touch-enabled mobile browser contexts exercised YES, NO and the canvas. Long 60-character partner names and 1,000-character unbroken gift/personal messages also fit at 320px.

## Fixed problems
- **Truth/Dare reward display:** after more than three challenges it previously implied extra completion hearts. The round-credit display now caps at the actual 15-heart reward.
- **Runaway button resizing:** an escaped desktop position could become out of bounds after resizing. Resize clamping keeps the button inside its current play area; the first interaction is no longer suppressed by an initial debounce timestamp.
- **Hard memory touch targets:** a six-column desktop grid made small-screen cards unnecessarily small. Mobile uses four columns and preserves all 24 cards.
- **Short mobile navigation:** the fixed sidebar can now scroll vertically, keeping lower links accessible without removing features.
- **Storage-failure feedback:** completion/custom-challenge/reset success notices could overwrite storage warnings. Save status is now propagated, and success notices require successful persistence.
- **Long personalization text:** game panels inherit safe word wrapping, so long names and custom messages do not force horizontal overflow.

One initial cloud test incorrectly compared the total score before and after a switch while good hearts were still falling. The game correctly credited those queued hearts. The assertion was corrected to observe individual **−5 cloud penalties**; it then passed. This required a test correction, not a gameplay change. Other initial automation synchronization/instrumentation issues were corrected before recording the final results.

## Failed tests
**None in the final recorded suites.** Exact scenario names, results and relevant scoring values are preserved in the JSON evidence files. Test coverage verifies those scenarios, not every possible browser or input combination.

## Remaining limitations
- Tested in Chromium and mobile emulation, not on physical iOS/Android hardware or every Safari/Firefox version. Those checks remain a pre-production recommendation, not a claimed pass.
- Audio context, oscillators and volume were tested; actual speaker quality and system-level mute were not audibly assessed.
- Browser storage is local, finite, unencrypted and origin-specific. Clearing browser data loses saves. No accounts, cloud syncing, remote multiplayer or cross-device sharing are implemented.
- Completed games, best scores and customization persist; unfinished quiz turns, current arcade frames and partially flipped memory boards do not resume after leaving the page.
- A static HTTP server is required. Already-loaded gameplay works without network, but full offline reload/navigation is not guaranteed: no service worker/PWA is included. Google Fonts fall back to system fonts offline; emoji appearance varies by platform.
- Music is synthesized, independently controlled from effects, and requires interaction on a newly loaded page. It is not uninterrupted across full-page navigation.
- Letters are not emailed and gifts are virtual. Love scores are clearly entertainment, not relationship assessments. Unlocking is celebratory; games remain freely explorable so nobody is pressured to choose YES.
- Canvas pixel-readback instrumentation can produce a browser performance warning about repeated getImageData calls. Normal gameplay does not make those calls; no JavaScript console errors were recorded.

## Reproduce on your own computer
1. Follow the Visual Studio Code / Live Server setup in README.md. Keep the complete folder structure.
2. For automated QA, install Node.js and Playwright CLI tooling and serve the project on port 3000.
3. Run `node tests/run-tests.cjs` from this project folder, or select one suite with `node tests/run-tests.cjs final`.
4. The tests reset data in Playwright CLI’s default test browser. Do not attach the runner to a personal browser profile.
5. Read the generated `tests/*-results.json` files. The runner exits nonzero for failed tests or a runner error.
6. Before production, manually test touch and sound on real phones; try a complete couple session, browser reload, reset cancellation, then confirmed reset.

**Created by SALL.** ❤️

