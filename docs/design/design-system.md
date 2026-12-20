# Design System

Direction: premium, editorial, experimental — large typographic identity, asymmetric composition, restraint over density. Explicitly not a SaaS admin dashboard, not a wall of cards, not a Spotify clone. References (noth.in, tabasco.abdurrahimali.com, apple.com, khasiyev.com, etc.) are studied for composition/motion/restraint principles only — no copied layouts, assets, or branding.

## Typography
- **Display**: a large, editorial serif or high-contrast sans for hero moments (landing headline, section titles) — sized for real impact (think 80–140px desktop hero), not dashboard-scale.
- **Body/UI**: a clean, highly legible sans (e.g. Inter or similar) for everything functional — labels, body copy, nav.
- **Numerical/data type**: a tabular-figure variant (or a monospace/semi-mono for data-dense numbers) so metric values in Music DNA don't jitter in width as they animate/update.
- **Scale**: modular scale (e.g. 1.25 ratio) from a 16px body base; headings get generous line-height at large sizes, tighter tracking at display sizes.
- **Responsive**: display sizes step down substantially on mobile (not just a linear scale-down) — mobile hero is a different composition, not a shrunk desktop one.

## Color
- Dark-first background (near-black, not pure black) with a warm or cool accent (single primary accent, used sparingly).
- Muted text tier for secondary/metadata text — real contrast hierarchy, not everything at full white.
- **Analytical colors**: a small fixed palette mapped consistently to concepts across the whole app (e.g. one hue family always means "discovery/new," another always means "nostalgia/familiar," a neutral for "stable") — so a color always means the same thing everywhere a user sees it.
- Semantic states (success/warning/error) kept distinct from the analytical palette so they're never confused with data meaning.

## Layout
- Wide, asymmetric grid on desktop — content doesn't have to center-align in equal columns; let display type and hero visuals break the grid intentionally.
- Generous section rhythm (vertical spacing) so the "editorial" feel comes through — this app should not feel dense.
- Mobile: single-column, but keep the large-type identity — don't default to generic mobile-dashboard patterns.

## Components (non-exhaustive, expand during build)
- Buttons: primary (accent-filled), secondary (outline/ghost), all with real hover/focus/active states and reduced-motion-safe transitions.
- Nav: minimal, likely a slim persistent sidebar or top bar on desktop, bottom or drawer nav on mobile.
- Metric display: NOT a generic card grid — explore large-number "editorial stat" layouts, inline sparkline/trend indicators, and full-bleed chart moments instead of boxing everything.
- Sliders: custom-styled for the Adventurousness Index — this is a hero interaction, deserves real design attention (large touch target, live-updating label).
- Recommendation items (rediscovery tracks, adjacent artists): list/editorial-row treatment with explanation text, not a card-per-item unless genuinely justified.
- Empty/loading/skeleton/error states: designed as first-class states, not an afterthought spinner — especially the "profile still building" state new users will see often.

## Landing page concept
Cinematic device-to-app sequence: hero device visual → interaction/tap moment → camera zoom into the device screen → screen content expands past the viewport frame → the real dashboard resolves from inside it → clear "Connect Spotify" CTA reached through natural scroll, not buried. Built with GSAP for the scroll-driven timeline; Motion for smaller in-view transitions; StringTune/React Bits for headline text treatment.

## Motion mapping
- **Motion (Framer Motion)**: route transitions, hover/tap states, everyday component enter/exit.
- **GSAP**: landing page scroll timeline, the device-zoom sequence, any coordinated multi-element sequence.
- **Anime.js**: small SVG chart/data animations (e.g. entropy bar filling in, radius circle drawing).
- **React Bits / StringTune**: expressive headline and hero text treatments.
- **UIverse-inspired**: small interaction details (toggle/loader micro-interactions) — reinterpreted, not copy-pasted.
- Motion must respect `prefers-reduced-motion` everywhere — provide a static/near-instant fallback for every animated sequence, including the landing zoom.

## Accessibility & responsive strategy
- Breakpoints: mobile (<640px), tablet (640–1024px), desktop (>1024px) — document exact values once implementation starts.
- All interactive elements keyboard-reachable with visible focus states; charts have a text-equivalent summary for screen readers.
- Contrast ratios checked against the dark background palette specifically (large display type can get away with slightly lower contrast per WCAG large-text rules, but body/UI text must hit AA).
