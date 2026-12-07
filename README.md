# Chain of Custody

A six-quarter strategy game about one cobalt supply route, from mine to factory, and how players' choices change its visibility and traceability.

**Play it:** https://lolacranef.github.io/Ethical-Sourcing-Game-/

## How it plays

- Take any seat: the transparency desk, or one of seven companies on the route (miner, trader, refiner, carrier, two port operators, factory). Bots fill the rest.
- Each quarter, the desk spins a wire report whose events depend on the business in play, then plays a card: Expose, Engage, Restrict or Ignore.
- The companies answer in secret: cooperate, stall, or go dark.
- Each quarter ends with an operation set by the case:
  - **Trace sweep:** catch dark boats on the shadow lane. Spare the legit ones, peel the shell companies, and chain catches into trace links.
  - **Paper check:** spot the forged fields on a bill of lading.
  - **Follow the money:** trace ownership through shell companies to the real owner, skipping nominee fronts.
- Companies that went dark can fight back in every operation.
- At the end, the year lands on one of six destinations, from The Glass Chain to The Dark Fleet Era. You also see your best and worst quarters, whether each player hit their secret goal, and your personal best to beat.

## Playing online

Choose **Online table**, then **Host a table**, and share the four-letter code. Friends open the same page, choose **Join**, and enter the code. Up to eight people can play, and bots fill any empty seats.

Players' browsers connect to each other directly over WebRTC. The free PeerJS service only introduces them, so no server is needed. The host's browser runs the game, so the host should keep the page open. Very strict office or school networks can block direct connections; if joining fails, try another network.

Pass-and-play works offline in any browser.

It is a single `index.html` file that loads three.js, and PeerJS when you play online, from a CDN.
