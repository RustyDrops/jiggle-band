# Jiggle Band — Ann QA (independent, not Ember's say-so)
Date: 2026-12-12 ~02:35 CST. Browser: Playwright Chromium (headless) on Ann's VM, file:// index.html pulled from muse-code-vm.
Pull verification: DONE.txt existed on VM (Sat Dec 12 08:27:17 UTC 2026), no muse exec process running (ps empty).
md5 local = remote: index.html d11cd171f4ce51a2fab9185b09944295 (32381 bytes), run.log c3c3e5f83f7b7834216e3d3ca61bf32d (4846 bytes).

## Evidence — what was actually checked
- Viewed screenshots myself: qa-rest-1024x768.png, qa-midjiggle-drum.png, qa-phone-390x844.png, qa-playtogether.png (all in this folder).
- Rest, 1024x768 landscape: 6 pals in 3x2 grid, no cropping, no overlap, faces centred with dot eyes, smile, pink cheeks on body, gloss top-left. Play button below grid, not overlapping.
- Mid-jiggle (drum, ~120ms after tap): drum tilted, sticks spread, music-note burst visible over the drum — spring in motion, not rest pose.
- Phone 390x844: reflows 2x3, all 6 pals fully visible, measured boxes 177x226 each (x 12/201, y 44/282/520), play button reachable, no cropping/overlap.
- Play Together: screenshot during loop shows button switched to pause state, notes floating from multiple pals, piano tilted mid-jiggle. Second tap stopped it in the script run.
- Taps: real mouse clicks on each of the 6 pals (drum, bell, xylophone, maraca, piano, trumpet) — tapCount went 0 to exactly 6, one per pal, no doubles, no missed taps.
- Return to rest: after settling, all 6 .pal-main transforms were empty strings (exact rest pose), after individual taps and after mash.
- Mash test: 24 synthetic pointerdowns reusing 4 pointerIds without release counted only +4 (6 to 10) — per-pointerId double-fire guard held, no crash, no doubled sounds, springs settled to rest again.
- Latency: window.__latencyLog / __jiggleBand.latencyLog = [2, 0.4, 1.6, 0.5, 0.6, 4.3] ms for the 6 taps — all well under the 50 ms target. This is JS scheduling latency in headless Chromium, not tablet speaker latency.
- Console: 0 errors, 0 warnings, 0 pageerrors, on both landscape and phone pages.

## Not ear-verified
Headless Chromium cannot prove audible timbre: each tap did trigger its pal's WebAudio scheduling path with no errors, and run.log documents distinct layered synth code per pal, but Ann did not hear the actual drum/bell/etc. sounds on a speaker. Real-device sound, iOS/Safari, and physical 4-finger multi-touch remain unverified (Ember flagged the same).

## Addendum — Ann's second independent run (02:33-02:35 CST, qa2.py/qa3.py)
- Proper mash (real down/up cycles, unique pointerIds): 20/20 counted, no drops, no doubles.
- Simultaneous touch: 4 distinct pointers down at once on 4 pals = 4/4 counted.
- Play Together auto-stop: verified — button still "playing" at the 8s poll, stopped at the 9s poll (audio-clock stop at 8.0s + poll granularity). Ember had left this unverified; now closed.
- Console/page errors again 0/0. Latency on this run: max 13.8ms, still well under 50ms.

## Verdict
PASS (with the ear/device caveats above). No fix rounds used (0 of 2). Nothing posted or pushed.
