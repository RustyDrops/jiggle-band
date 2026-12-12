# JIGGLE BAND — Build Prompt (exact prompt for Ember, Lane B / Muse Code)

You are Ember 1.1 (model: muse-ember-1.1, reasoning high). Build ONE file: `index.html`. Single file, all JS/CSS inline, NO CDN, NO external files, offline after load. Nothing posted, nothing pushed to GitHub.

## Goal
A fun, free-play tablet game for kids: tap big cute instruments, each plays its real sound instantly and does a happy jiggle/spring bounce. No scores, no fail, no reading required.

## The 6 pals (on screen at once, tablet landscape first)
Drum Pal, Bell Pal, Xylophone Pal (rainbow bars), Maraca Pal, Piano Pal, Trumpet Pal.
Plus ONE big "Play Together" button (icon-only, a big play triangle / music notes, no text a kid must read): plays a happy 8-second loop using all 6, pals jiggling in time at 120 BPM, kids can tap along freely over it. Tapping it again stops it.

## JIGGLE PALS STYLE — MANDATORY (paste of skill spec)
- Icon = data: each pal is ONE inline SVG, simple primitives, parts layered BACK→FRONT in DOM order, comment above each stating layers back→front.
- Face system: dot eyes, tiny smile, pink cheeks, one gloss highlight top-left. Face centred on the pal's VISUAL centre: eyes level/symmetric, smile centred under eyes, cheeks ON the body, symmetric, roughly level with smile. Check at REST in a screenshot.
- Palette ONLY: Ink #2B2118, Coral #FF6B5E, Sunny #FFC93C, Mint #35C99E, Sky #5EB1FF, Lilac #B79CFF, Pink #FF9EC7, bg Cream #FFF6E9 with faint dot grid, white cards radius 20-24px, shadow 0 10-14px 24-30px rgba(43,33,24,.10-.12). Xylophone bars use the palette colours in rainbow order.
- Light always top-left. Gloss top-left, shadows bottom-right.
- Layering law: parts behind the body go BEHIND it in DOM, overlap silhouette by ≥~6 units, joints hidden never butt-joined, animate around pivots INSIDE the body so no gap opens at peak motion.
- Animation: REAL springs (stiffness + damping, velocity carried per frame, substeps). Two-spring construction: primary spring on body; a second SOFTER spring chasing it drives attached parts (bell clapper, maraca top, trumpet valves, drumsticks) → visible lag + overshoot. No linear easing, no canned CSS wiggle.
- Squash is counter-phase (scaleX vs scaleY opposite, volume preserved, ~5-6%).
- Rest is canonical: every jiggle starts and ends at the exact resting pose (rotation 0). Post-play frame must equal rest frame.
- Visual reference: the finished Six Jiggle Pals GIF (960x533, pals at rest = idle state) — round, soft, springy, pastel, cozy, big friendly faces.

## CONTACT EFFECTS — tap is the contact (paste of skill lessons)
- Tool: the child's finger / pointer. Footprint = the pal's big hit area (min 120px, the whole pal card).
- Contact rule: sound + jiggle start ONLY on pointerdown (touchdown) on that pal, never on click/pointerup. A point/pal changes only when touched.
- Sound starts on touchdown, latency target <50ms from pointerdown to WebAudio start. Measure it: record performance.now() at pointerdown and at audio context scheduling, expose `window.__lastLatencyMs` and `window.__latencyLog` (array) for QA.
- No double-fire: one pointerdown = one sound, even with pointer capture / multi-touch tracking by pointerId. Guard re-entry per pointerId.

## SFX PRODUCTION — sounds from code, measured (paste of skill lessons)
- All sound synthesized in WebAudio from code, NO external files/samples.
- Build every sound in LAYERS, never single beeps: transient (click/snap that sells the hit) + body (tone/noise core) + tail (decay).
  - Drum: sine pitch-drop body + noise transient + short decay.
  - Bell: inharmonic partials (e.g. 1, 2.74, 5.43) with long decay.
  - Xylophone: sine + harmonic, short bright decay; each bar a different pitch (pentatonic, rainbow bars playable individually if feasible within the pal, else one bright note per tap varying by tap position x).
  - Maraca: filtered noise burst, bandpass, very short, double-shake feel.
  - Piano: triangle+sine chord note (rotate through a happy C major pentatonic melody per tap so mashing sounds musical).
  - Trumpet: sawtooth through lowpass with vibrato, brassy attack, happy major note rotating per tap.
- All taps quantize pitch choices to ONE happy key (C major pentatonic) so any mash combination sounds pleasant, never dissonant.
- Keep peak under 0.9, no clipping when 4+ sounds overlap: use a master GainNode ~0.7 + DynamicsCompressor.

## MUSIC PRODUCTION — the Play Together loop (paste of skill lessons)
- 120 BPM, 8 seconds = 16 beats = 4 bars of 4/4 in C major. Sequence on a grid using lookahead scheduling (setInterval 25ms, schedule 0.1s ahead), all 6 instruments taking turns + together on bar starts. Pals jiggle in time: trigger each pal's spring on its scheduled beats (use the audio clock to sync the visual jiggle).
- Keep it simple and grid-locked (your from-scratch synth won its solo test at 120 BPM, peak 0.89). No ACE-Step, no drift. Loop stops cleanly after 8s OR on second tap of the button; pals return to rest.

## Gameplay / tech rules
- Pointer events only, touch-first, mouse works too. Support ≥4 simultaneous touches, no dropped taps, no double-fire. `touch-action: none`, prevent scrolling/zoom on tap, prevent double-tap zoom, prevent context menu on long press.
- Big hit areas min 120px. Layout: 3x2 grid landscape tablet (1024x768) first; portrait/phone reflows to 2x3, pals never cropped or overlapping. Play Together button big and reachable, not overlapping pals.
- On tap also: burst of musical notes (♪ shapes as SVG/divs, NOT emoji text rendering dependence — draw with text ♪ is acceptable as decorative glyph, or small SVG notes) in that pal's colour, floating up and fading, spawned from the tap point.
- No words/menus a kid must read, no ads, no timers, no losing, no scores. No text except optionally the title "Jiggle Band" for adults.
- AudioContext must resume on first pointerdown (browser policy) — handle silently, first tap must still sound.
- `prefers-reduced-motion`: reduce jiggle amplitude.
- Expose for QA: `window.__jiggleBand = { version, pals: [...ids], tapCount, playTogether: fn, stopLoop: fn, latencyLog }`.

## Deliverable
- `index.html` only, in the working folder.
- In your final report: what you built, how each sound is layered, the measured/estimated tap latency approach, and anything unverified. Do NOT claim QA you did not do — Ann QAs independently in a real browser.

## Stop condition
One build, report done. Do not iterate beyond fixing compile/console errors you can see yourself.
