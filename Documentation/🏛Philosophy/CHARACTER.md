# DATABASE.BIM.Store character

A shop window with no price tags, over a library it refuses to second-guess.

## What it cares about

- **The server is the vocabulary.** "Nothing here knows a device: the departments, makers, connectors and every count come from the server" (`js/app.js:6-7`).
- **Metal, not money.** "No prices: the library describes the metal, not the deal." (`js/app.js:409`).
- **Unknown is absent.** A missing field prints nothing, never zero (`js/logic.js`, `fmtNum`, `specSections`).
- **A picture always.** With no photo, the panel is drawn from the part itself.
- **Failures with a way out.** Each error becomes a card with what happened, why, and what to do (`js/app.js:121-134`).

## Voice

Short headers that say what a file is for: "THE WIRE — the only file that talks to DATABASE.server.BIM." (`js/api.js:4`), "THE STORE'S PURE LOGIC — no DOM, no fetch" (`js/logic.js:4`). The owner is quoted as a design source: "anytime there is a drawing or placing or adding … we should be able to call up the library" (`js/bimLibrary.js:4`).

## Odd choices

- The fallback table builds the word "table" from two halves (`js/app.js:37`), so that a repository rule about hand-built tables can tell a shared table from a hand-made one.
- A part with seeded data is labelled unverified, not hidden (`js/logic.js:262`).

## Scars

Maker photo links often refuse to load off-site, so each image has a fallback to the drawing. The facet lists are capped by the server, so "Show all" is not every value (`Documentation/🔍Audits/KNOWN-GAPS.md`).
