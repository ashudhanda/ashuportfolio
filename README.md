# 🎬 Ashu's Portfolio

My personal portfolio — an immersive, scroll-driven website with 3D motion, glassmorphism UI and custom animations.

## ✨ Features

- Scroll-driven storytelling with smooth animations
- 3D motion effects and depth
- Glassmorphism UI design
- Custom interactions and transitions
- Sound toggle — mute the WebAudio click pop (bottom left); the choice is remembered across visits (`localStorage`, guarded so private-mode storage failures just fall back to sound on)
- Reduced motion — CSS animation and smooth scrolling switch off under `prefers-reduced-motion`
- Skip link — the first Tab stop jumps straight to the main content and moves keyboard focus there
- Mobile menu — below 820px the nav collapses to a toggle button (Escape closes it); body scroll locks while it is open and Lenis is stopped too (`overflow: hidden` alone did not stop its wheel handling, so the page scrolled behind the menu); it closes on resize past 820px, when the Let's talk CTA is tapped (the CTA sits outside the menu list, so tapping it used to leave the menu open with body scroll locked), on any click outside the nav, and when keyboard focus tabs out of the nav into the page — both used to strand the page scroll-locked under the still-open dropdown
- In-page anchors — nav and hero links scroll smoothly through Lenis (native smooth scroll when Lenis is off) and land below the fixed nav; Back to the plain URL scrolls back to the top
- Anchor + back-to-top routing — actually runs through Lenis now; `window.lenis` was never assigned, so every anchor silently fell back to native smooth scroll
- Hero video — `preload="none"`, so the 2.3 MB file downloads only when JS starts playback, and no `autoplay` attribute, so the reduced-motion guard is real instead of being defeated by the attribute; it loops via the `loop` attribute now (the old plays/capped `ended` handler restarted it by hand and force-muted it after two plays even when the user had unmuted it), and the first click on the sound toggle no longer unmutes it as a side effect; the first-interaction kick unregisters only after a real unmute, so a first click on the unmute/sound buttons no longer spends the one shot, and the wheel listener is passive
- Unmute button — retires (disabled and dimmed) if the hero video fails to load, instead of flipping its label to "Mute" while the fallback panel shows; the first-interaction kick and the button both ignore a failed video
- Hero video pause — the looping video pauses when the hero scrolls off-screen and while the tab is in the background, and resumes on return, instead of decoding frames nobody sees; it only resumes if playback was actually started, so under reduced motion scrolling back never starts it behind the user's back
- Footer year — updates itself from the clock, so the copyright line never goes stale in January (the markup year remains the no-JS fallback)
- Custom cursor — the ring and dot start transparent and fade in on the first mousemove, so no stray arc sits in the top-left corner before the mouse moves (they were parked at 0,0 until then)
- `404.html` — branded not-found page (noindex) served by GitHub Pages, with a back-home link to the absolute `/ashuportfolio/` path (a relative `./` pointed into the missing nested path, since Pages serves the 404 at the requested URL); its heading is the page's `h1` (it was an `h2` with no `h1` above it)
- Project code samples — the Automation Toolkit snippet joins paths and creates `sorted/` before moving files (it used to move bare filenames and crashed); it now skips directories instead of relocating whole folders into `sorted/`, and the Console Utilities snippet prints a real sum (`a + b`) with a trailing newline instead of labelling a lone `5` as a sum
- Back to top — scrolls through Lenis when it is running, so it never fights the smooth-scroll loop (native smooth scroll otherwise)
- Favicon + `og:url` — inline SVG favicon and the canonical URL of the live GitHub Pages site
- Open Graph image — `assets/og-image.png` (1200×630) is the link-preview image, with `og:image:width`/`height`/`alt`; Twitter Card is `summary_large_image` with `twitter:image:alt`; `og:site_name` names the site in previews
- Canonical link — points at the live GitHub Pages URL
- `robots.txt` + `sitemap.xml` — crawlers allowed everywhere; the sitemap lists the single page
- JSON-LD — `Person` structured data (name, role, Chitkara affiliation, LinkedIn/Instagram/GitHub profiles)
- Nav scroll-spy — the link to the section in view carries `aria-current`, including the Let's talk link to the contact section; scrolling back to the hero — or up from About into the name-reveal, which also has no nav link — clears it instead of leaving the last section marked
- Anchor hash sync — clicking a nav/hero link updates the URL hash, so sections are deep-linkable and Back works
- Scroll indicator — starts clear of the fixed sound button and its "Sound" label (`left: max(5vw, 150px)`); hidden below 820px, where it printed over the button
- Project tilt — the mock window inside each project card tilts with the mouse; the card itself keeps its scroll parallax
- CDN resilience — the animation block needs both GSAP and ScrollTrigger; if ScrollTrigger alone fails to load, anchors, the mobile menu and back-to-top still work instead of dying with it
- Pointer tweens — the orb parallax and the magnetic pull overwrite their previous GSAP tween (`overwrite: 'auto'`) instead of stacking a fresh live tween on every mousemove
- Skills track — its scroll length is re-measured on resize/rotate (`invalidateOnRefresh`), so the last card is never cut short by a stale measurement; and if the GSAP pin never starts (CDN blocked, JS off) the track wrap scrolls sideways instead, so cards 2–5 stay reachable rather than clipped by the section's hidden overflow (the wrap only gives up its scrollbar once the pin actually engages)
- Anchor hashes — a pasted hash that is not a valid CSS selector (like `#:foo`) is ignored instead of throwing in the scroll handler
- Cursor dot — actually hides over links and buttons now; its inline opacity was beating the `.hide` class, so the dot stayed drawn inside the expanded ring
- Hero video kick — a first click or scroll further down the page no longer unmutes the off-screen hero video; the one-shot listeners stay armed until an interaction happens while the hero is visible
- Anchor history — re-clicking the link for the section already in the URL no longer stacks a duplicate history entry that made Back look broken
- Skills track on ultrawide — the scroll length is clamped at zero, so when the whole track fits the viewport the pin tween cannot run backwards
- Custom cursor — re-entering the window before the first mousemove no longer flashes the ring/dot in the top-left corner; they only appear once the mouse has actually moved
- Hero video `play()` — guarded for browsers that return `undefined` instead of a promise, so starting playback cannot throw and kill the unmute wiring
- Anchor clicks — Ctrl/Cmd/Shift/Alt-clicks on in-page links are left to the browser (new tab/window) instead of being hijacked into a same-page scroll
- Snake path — scroll updates are coalesced through `requestAnimationFrame`, so a burst of scroll events redraws the path once per frame
- Language + colour scheme — pages declare `lang="en-IN"` (matching `og:locale`), and `404.html` declares the light colour scheme like the home page
- Mobile menu modified clicks — Ctrl/Cmd/Shift/Alt-clicking a menu link, the Let's talk CTA, or anything outside the nav no longer closes the menu on this page; the link opens in a new tab/window and this page stays as it was, matching the anchor handler
- Anchor hash sync guard — `pushState` is wrapped, so a sandboxed preview (or a `file://` setup where it throws) no longer surfaces an uncaught error after the scroll and focus move already happened
- Sound toggle across tabs — muting the click pop in one tab mutes it in the others too, via the `storage` event (a cleared store falls back to sound on); other tabs used to keep popping until reload
- Print stylesheet — printing drops the fixed nav, cursor, loader, snake, hero video and decorative project windows, unclips the skills track so all five cards print, forces gradient-clipped headings and not-yet-revealed sections back to plain visible text, and spells out the contact link URLs
- 404 page polish — its button transition honours `prefers-reduced-motion`, and forced colours give the card/button a system border with the big 404 in `CanvasText` instead of a stripped gradient; the footer year only moves forward (a wrong visitor clock cannot drag it backwards) and a rejected `AudioContext.resume()` in the click pop is swallowed instead of surfacing as an unhandled rejection
- Forced colours — under Windows high contrast the gradient-clipped name/`.grad` text becomes plain `CanvasText` instead of vanishing with its stripped background, glass panels and ghost buttons keep a real border, and the blend-difference cursor switches to a solid colour

## 🛠 Tech Stack

- **HTML5** — structure
- **CSS3** — glassmorphism styling and layout
- **JavaScript** — interactivity
- **GSAP** — scroll-based and timeline animations
- **Lenis** — smooth scrolling, wired into ScrollTrigger

## 📄 What's on the page

- **Hero** — full-screen intro over `assets/welcome.mp4`, with a fallback panel if the video can't play
- **Name reveal** — large animated name section
- **About** — short bio, plus Frontend / Web Animation / UI-UX / AI Tools tags
- **Skills** — horizontal-scrolling track of five cards (Frontend, Programming, Design, AI & Prompting, Tools)
- **Projects** — three mock-window showcases: Animated Portfolio, Automation Toolkit (Python), Console Utilities (C). The Animated Portfolio card links to this repo; the other two have no live link yet, so their buttons read Coming soon
- **Journey** — education timeline, ending in the current B.E. CSE run at Chitkara University
- **Contact** — email, LinkedIn, and Instagram links

## 🎬 Animation

No build step — everything runs from the single `index.html`:

- **GSAP + ScrollTrigger** — scroll reveals, the skills-track pin, the timeline fill, and the snake path that draws down the page as you scroll
- **Lenis** — smooth scrolling, wired into ScrollTrigger
- **Custom cursor** — a blend-difference ring + dot that follows the mouse
- **Click sound** — a short WebAudio pop on click, no audio files needed; mute it with the sound toggle (bottom left)

## ♿ Accessibility

- **No-JS fallback** — the loader overlay is removed when JavaScript is off, so the page stays readable; the unmute and sound buttons are hidden too (dead controls without JS)
- **Reduced motion** — CSS animation and smooth scrolling switch off under `prefers-reduced-motion`, and the timed GSAP intro/enter animations, the orb parallax, the scroll-velocity skew, the magnetic button pull and the project-card tilt are skipped too (scroll-linked motion follows the scroll position); back-to-top also scrolls instantly instead of smoothly; the looping hero video does not autoplay either (the static fallback panel stays) — it still starts from the unmute button, and scrolling no longer starts it behind the user's back; `preload="none"` also means the 2.3 MB video file is never fetched for reduced-motion visitors; the liquid-glass distortion is SMIL (`<animate>` in the SVG filter), which the CSS kill-switch cannot stop, so its timeline is paused explicitly and the glass stays still
- **Focus** — keyboard users get a visible accent outline (`:focus-visible`) instead of the browser default
- **Touch devices** — the custom cursor ring/dot are hidden and the native pointer returns (they used to sit frozen mid-screen, since they only move on mousemove); the cursor animation loop does not even start on coarse pointers
- **Unmute button** — exposes its state as an accessible label (Unmute video / Mute video) instead of emoji alone
- **Landmarks** — page sections sit inside a `<main>` landmark; the nav is labelled
- **Keyboard** — back-to-top is a real button, so Enter/Space work without extra handlers; pressing Tab never unmutes the hero video (keyboard users unmute with the Unmute button)
- **Mobile menu** — the toggle button reports `aria-expanded`, closes when a link is tapped or Escape is pressed, and returns focus to the toggle; body scroll locks while it is open, and it closes on resize past 820px, on clicks outside the nav, and when focus tabs out of the nav into the page
- **Anchor focus** — activating a nav or hero link moves keyboard focus to the target section (programmatic `tabindex=-1`, focus ring suppressed like `#main`), so the next Tab continues from that section instead of restarting at the nav; Back/forward hash changes scroll without stealing focus
- **Skills track keyboard scroll** — while the GSAP pin has not engaged, the track wrap is a labelled focusable region, so keyboard users can scroll cards 2–5 into view; once the pin engages, the tab stop is removed
- **Decorative numbers** — the large background numerals on the skill cards are hidden from assistive tech (the visible `01`–`05` labels already carry the number)
- **Decorative mock-ups** — the fake code windows on the project cards, the hero video's placeholder panel and the "Scroll to explore" cue are `aria-hidden`: they are visual dressing, and the project cards and headings beside them carry the real text

## 🚀 Run locally

GSAP + Lenis load from CDNs, so an internet connection is needed for the animations.

```bash
git clone https://github.com/ashudhanda/ashuportfolio.git
cd ashuportfolio
# open index.html in your browser
```

---

Built with ❤️ by [Ashu Dhanda](https://github.com/ashudhanda)
