# Homepage rewrite: people first — build spec

**Source of truth for the look:** the approved mock, https://claude.ai/artifact/BVKfdtD5ofZdxzhW8WC4kc
(version 1798734767-e0f0, "Responsive pass"). Noah signed off on it 2026-12-31 ("looks good").

**Why:** a non-gamer (Alec) read the current homepage and said "I don't understand any of this".
The new page tells an outsider, top to bottom: people have more fun together → Third Wave makes
big-screen, big-group games you play with your phone → here's what that looks like → here's
which card is yours (player, venue, developer, investor).

## Scope

- Replace `public/index.html` (the hand-built static homepage; not Astro) with the mock's
  sections, built in the page's existing conventions: its own `<head>`, inline CSS,
  `/tw-analytics.js`, Lexend + Schibsted, no framework.
- Work on branch `home-people-first`. Nothing reaches thirdwave.fun until it merges to `main`.
- Out of scope: `/platform`, `/dev`, `/garys-party-line`, the Astro footer. `src/pages/platform.astro`
  still says "no goggles / no controllers"; left alone.

## Sections, top to bottom

| # | Section | Content | Media |
|---|---|---|---|
| 1 | Hero | "THIRD WAVE", "Making places playable", Get invited button; meta label (hidden on phones) | `gen/hero-final.jpg` |
| 2 | Ticker | Marquee as today, minus "no goggles / no controllers". "Now playing: Gary's Party Line" is a link to `/garys-party-line/`, no arrow | — |
| 3 | People first | "PEOPLE HAVE MORE FUN TOGETHER." / "So why are we all at home scrolling?" / Join the party | Collage crop (no WAVE FORM / CHAOS CREW), new file `gen/collage-phone-crop-261221v01.jpg` |
| 4 | Answer | "TAKE YOUR PHONE OUT." / "Third Wave makes big-screen, big-group games **using players' phones as controllers**" (knockout) / Watch the playtest ↗ (YouTube 4BrnQCr9uxg) | Animated triptych of the six `gpl/gpl-phone-*.webp` stills |
| 5 | Nights | "DANCE PARTIES. / HIDDEN-ROLE MYSTERIES. / LONG-RUNNING BATTLE EPICS." / "A new medium, / a new way to play, / a thousand reasons to leave the house." / See what's playing → `/garys-party-line/` | — |
| 6 | Venues | Kicker "For venues" / "A streaming box in your venue, like a Roku for group games." / "Schedule shows → sell tickets → crowds go crazy → they come back with friends." / Talk to us → `/platform` | Zerospace playtest thumbnail + play mark, links to YouTube |
| 7 | Gary's Party Line | Kicker "Now playing" / "GARY'S PARTY LINE" / blurb / See the game → `/garys-party-line/` | Muted autoplay loop, new file `gpl/gpl-mechanics-notag-261221v01.mp4` (no player tags) + poster |
| 8 | Audience cards (`#doors`): the four cards at the bottom, For players / For venues / For developers / For investors | 4-up, 2×2 under 1100px, 1-up under 600px. For players: the existing email form (`#signup`, Get invited, privacy checkbox, `twTrack('sign_up')`) in place of a Sign up button. Venues → `/platform`. Developers → `/dev`. For investors → `mailto:investors@thirdwave.fun` (Noah creates that inbox before merge) | — |
| 9 | Footer | Lockup, "A production of Your Free Call Will End Soon, Co.", Privacy Policy / Support / Jobs / Your Privacy Choices, YouTube ↗ / Instagram ↗ / TikTok ↗ (@thirdwavearcade) | `gen/lockup.jpg` |

Every "Get invited" / "Join the party" button scrolls to the email form in the For players card and
focuses the email field.

**Dropped from today's page:** the "what we do" headline under the ticker (section 4 replaces it),
the YouTube reel grid (the footer links YouTube, section 4 links the playtest), and the
developer "drop" section (now the For developers card).

## Responsive (as in the mock)

- Splits sit side by side at 840px and up; below that they stack. When stacked, section 4 puts
  its copy above the triptych so two pictures never stack back to back.
- Phones (≤600px): hero fills the screen minus the ticker (`100svh − 44px`, 440–620px) with
  the button centered, so the first button and the ticker are always above the fold; collage
  300px, venue video 240px, Gary's clip 260px, triptych 300px.
- Tablet (601–1039px): the Nights headline scales at 5.4vw, one phrase per line.
- Touch screens and phones: every button at least 44px tall; footer links padded to ~42px.
- No sideways scroll at 375, 430, 768, 1024, 1280, 1440 (checked on the mock).

## Motion — every element builds in and builds off

Driven by one IntersectionObserver (the one the live `.what` headline uses), toggling `.in`
when an element enters the viewport and removing it when it leaves, so each element also
builds off on scroll-away. Reduced motion: everything shows at rest, the triptych holds its
first frame, the video stays paused on its poster.

| Element | Build in | Build off |
|---|---|---|
| Hero title, tagline, button | rise 16px + fade, staggered 0 / 90 / 180ms, 520ms `cubic-bezier(.33,1,.68,1)` | fade + 8px up, 240ms ease-in |
| Ticker | slides up from under the hero, 400ms ease-out; marquee keeps running | none (stays) |
| Section headlines (h2) | word by word, rise 0.4em + fade, 60ms stagger, 480ms ease-out | words fade out in reverse, 30ms stagger, 200ms ease-in |
| Kickers | white box wipes in left→right (clip-path), 320ms ease-out, then text fades 160ms | wipe out right→left, 200ms |
| Body copy | fade + 10px rise, 420ms ease-out, 120ms after its headline | fade, 200ms |
| Knockout phrase in section 4 | white box wipes in after the sentence lands, 360ms | wipe out, 200ms |
| Buttons | fade + 8px rise, 360ms ease-out, last in each block | fade, 180ms |
| Images and video | scale 1.04→1 + fade, 700ms ease-out | fade, 300ms |
| Triptych | columns rise 140ms apart; each cell swaps between its two stills every 8s, rising in and lifting off | columns fade, 240ms |
| Audience cards | the four cards rise 80ms apart | fade together, 200ms |
| Footer | fade, 400ms | fade, 200ms |

## Assets to produce

- `public/gen/collage-phone-crop-261221v01.jpg`: the approved crop from `gen/final-collage.jpg`
  (pulled from the mock's asset store so it matches exactly).
- `public/gpl/gpl-mechanics-notag-261221v01.mp4` + its poster: the tag-free trim from the mock.
- The Zerospace thumbnail, saved locally (no hotlink to YouTube's image server).

## Verification before merge

1. `astro build && astro preview --host 0.0.0.0`, and I send you the tailnet IP link to check
   on your phone.
2. Scripted renders at the six widths: no sideways scroll, first button above the fold on
   phones, every link resolves (200 or the known 308).
3. Submit the email form once against production's endpoint; `sign_up` fires.
4. Reduced-motion render shows every element at rest.
5. After you OK the preview: merge to `main`, push (that deploys), curl thirdwave.fun to confirm.
