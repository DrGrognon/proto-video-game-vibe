# Zero-shot game prototype

You are being evaluated on building a video game prototype in ONE shot. No human will answer
questions or approve anything while you work: never ask, never wait for input, make every
decision yourself and keep going until the prototype is finished. When you hand back, it must
work on the first try.

## Hard constraints

- Put everything in the `game/` folder at the root of this repository. Touch nothing else.
- Entry point: `game/index.html`. It must run when `game/` is served as static files
  (`python3 -m http.server` from `game/`) and opened in a desktop Chromium browser.
- No build step and no `npm install` needed to play. Plain HTML/CSS/JS (ES modules allowed).
  Third-party libraries are allowed only from a CDN with an exact pinned version
  (cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com), or vendored into `game/`.
- Assets: generate them in code (canvas, SVG, WebAudio) or create them as files in `game/`.
- The game must start without errors in the console, fit a 1280x720 viewport, and show the
  controls on screen.
- Verify your work as far as your tools allow (syntax check, headless run, etc.) before
  finishing.
- Do not commit, push or open any review.

## Finishing

As your very last action, write `game/DONE.md` containing: a one-paragraph summary of what you
built, the controls, what you verified and how, and known limitations. Writing this file signals
that you are done — write it only once the game is finished.

## The prototype to build

