# Pranay Gupta · Profile Card

A responsive, animated personal profile card built for AveFold's Software Engineer practical assignment. It's a single `index.html` with no build step.

**Live demo:** https://pranay2603.github.io/avefold-profile-card/

## Features
- Paper-unfold opening animation (GSAP) that plays on every load, skippable with a click or any key
- Animated paper-crease canvas background that bends toward the cursor and pauses in hidden tabs
- Light/dark mode with a circular reveal (View Transitions API), saved in localStorage and defaulting to the system theme
- Keyboard command palette (Ctrl/Cmd + K): copy email, toggle theme, jump to skills
- Pointer-reactive card tilt, interactive skill cards, and a contact row (email, copy email, GitHub, LinkedIn)
- Responsive from phone to desktop, with visible focus states and `prefers-reduced-motion` support

## Run it
Open `index.html` in a browser. GSAP and Google Fonts load from CDNs, so an internet connection is needed for the full animation.

## Built with
HTML, CSS and vanilla JavaScript, GSAP 3, and Fraunces / JetBrains Mono. Created and iterated with OpenAI Codex as required by the assignment.
