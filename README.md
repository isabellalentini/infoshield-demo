# InfoShield Verify

A clickable prototype of a Verify button for short-video feeds, built for the
IE Challenge 2026 by Team 4.

**Mantra:** Question the content, protect their minds.

## What it is

A fake Spanish teen feed of five posts. Each one shows a different state of
verification: strongly backed, weakly backed, disputed, not yet checked, and
nothing to check. Walk the eight steps to see the Verify button, the summary of
sources, how a source gets checked, the posted-but-not-recommended state, the
incentives, and the verified-first reordering.

Every post is built from the team's own fieldwork rather than invented.

## Running it

It is a static site. Open `index.html`, or serve the folder:

    python3 -m http.server 8000

## Files

- `index.html` the whole prototype, no build step and no dependencies
- `vid/` the five clips, one per post

## Team 4

Daniel Garcia Laya, Jacobo Galindo, Manuela Dominguez, Marta Bermejo,
Wilrick Dong, Ignacio Ascanio, Isabella Lentini.
