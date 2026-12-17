# The hand-turned business card

**A website design by Narankar Sehmi, first published at [narankar.com](https://www.narankar.com) on 17 December 2026.**

This repository is the public, dated record of the design. The site's code stays private; the fingerprints below prove exactly what was published, and when.

![A hand comes in, lifts the business card, turns it over and sets it down on its back](images/hand-turns-the-card.gif)

## The design

The whole website is one business card, resting on a plain page.

- **The card is the site.** There is no menu, header or homepage beyond the card. The lines and logos printed on it are the links: "about narankar", "contact me", the podcast and the rest.
- **A hand turns it over.** Click the card and a life-like hand reaches in, lifts it, turns it and sets it down on its back. The turns alternate between a woman's hand and a robot hand.
- **The card stays real while the hand moves.** The hand is a see-through video laid over the live card, so the card's text stays sharp and clickable. Only while the card is in the air does the video show it.
- **Pages arrive on blank cards.** Opening a page sends the card away: the hand carries it out and sets down a blank card that carries the page, or the robot hand turns it onto a blank side that holds it.
- **A card for every screen.** Upright phones get their own upright card, with their own hand clips.
- **Pencil notes by hand.** Notes on the site, like the copyright slip and the doodles on photos, are in pencil handwriting, and the doodles write themselves as they come into view.

| The front | The back |
| --- | --- |
| ![The front of the card: Narankar Sehmi, University of Oxford, with links printed on it](images/card-front.jpg) | ![The back of the card: narankar.com with logos for Ink, Medium, the Oxford Internet Institute, the OxAI Podcast, OxAI and Oxbridge AIx](images/card-back.jpg) |
| **A page on a blank card** | **On a phone** |
| ![The OxAI Podcast page set on a blank card, with guests drifting across it](images/podcast-card.jpg) | ![The upright card on a phone](images/phone-card.jpg) |

![The About page: a figure made of light beside two printed sheets, Is anyone in there? and Read the Latest](images/about-page.jpg)

## Proof of date

- **GitHub's own timestamps.** This repository, its first commit and its release `v1` are dated by GitHub's servers.
- **Fingerprints of the published site.** [`FINGERPRINTS.sha256`](FINGERPRINTS.sha256) holds the SHA-256 fingerprint of every file of the site as published: the private repository's commit `175bc3d1cebbf5076a667339b769ba21859f5e92`. A fingerprint can't be turned back into the file, but any copy of the file gives the same fingerprint, so these show the exact files existed on this date.
- **Check it yourself.** The files served by narankar.com match. For example:

  ```bash
  curl -s https://www.narankar.com/assets/card-front.webp | shasum -a 256
  ```

  gives `75a3fa0a6f8357e2345ead8109efd50d3814922532bd1030f826923b23dafcac`, the fingerprint listed for `assets/card-front.webp`.

## Credits

The design, the card and the site are Narankar Sehmi's. A few parts come from others, with thanks:

- The particle figure on the About page is adapted from a component by movin on 21st.dev.
- The hands behind "Is anyone in there?" are from Michelangelo's *The Creation of Adam* (public domain, via Wikimedia Commons).
- Fonts from Google Fonts. Posts are read from the Inkquire and OxAI Podcast Substacks.

## Copyright

© 2026 Narankar Sehmi. All rights reserved.

This repository is a record, not a licence. Nothing here or on narankar.com may be taken, copied, downloaded, scraped or used for artificial intelligence, including model training, without Narankar's written permission.
