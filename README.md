# Eugenio Nerelli

I'm a developer and PhD student at the Universitat de València, in the NIMLab group, where my research is on immersive virtual reality experiences for cultural heritage. I make apps for the web and the Mac, and tools for coding agents. My site is [nerln.github.io](https://nerln.github.io/).

<table>
<tr>
<td width="50%" valign="top">
<a href="https://nerln.github.io/ferro/">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://nerln.github.io/highlights/ferro-dark.png">
<img src="https://nerln.github.io/highlights/ferro.png" alt="FERRO. A web app for workouts: plans, sets and the gym turnstile badge. Shows the start of its site, with the app on a phone in a hand." width="100%">
</picture>
</a>
</td>
<td width="50%" valign="top">
<a href="https://nerln.github.io/approdo/">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://nerln.github.io/highlights/approdo-dark.png">
<img src="https://nerln.github.io/highlights/approdo.png" alt="Approdo. Bookings for lab studies at fixed start times. Free on Cloudflare. Shows the booking page of a site for an invented lab, in Italian, with the session length, the place and the card for picking a day and a time." width="100%">
</picture>
</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://zaffo-cirrus.nerln.workers.dev/">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://nerln.github.io/highlights/zaffo-dark.png">
<img src="https://nerln.github.io/highlights/zaffo.png" alt="ZAFFO. A 3D platformer for one or two, with Gianmattia Barone. In progress. Shows the title screen of the game, a blue dragon over a castle and floating islands, with the buttons to play alone or with a friend." width="100%">
</picture>
</a>
</td>
<td width="50%" valign="top">
<a href="https://nerln.github.io/palestra-epso/">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://nerln.github.io/highlights/palestra-epso-dark.png">
<img src="https://nerln.github.io/highlights/palestra-epso.png" alt="Palestra EPSO. Timed practice for the EPSO AD5 competition, with sources. In Italian. Shows the start of its page, in Italian, with the heading about EU knowledge, digital skills and the written test, and the panel that estimates where you would stand in the ranking." width="100%">
</picture>
</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://nobodys-crown.nerln.workers.dev/">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://nerln.github.io/highlights/nobodys-crown-dark.png">
<img src="https://nerln.github.io/highlights/nobodys-crown.png" alt="Nobody's Crown. A survivor-like for the phone, with Gianmattia Barone. You steer, the hero shoots. Shows the title screen of the game, a hooded archer and an old woman with a lantern on a cliff above a misty swamp, with a giant and an army below and a button to start." width="100%">
</picture>
</a>
</td>
<td width="50%" valign="top">
<a href="https://aprendecontigo.pages.dev/">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://nerln.github.io/highlights/contigo-dark.png">
<img src="https://nerln.github.io/highlights/contigo.png" alt="contigo. Learn a language, with you. Alone first, then with someone you love. Shows the start of its site, with the headline about studying alone first and then with someone, beside a phone showing the app." width="100%">
</picture>
</a>
</td>
</tr>
</table>

[All projects](https://nerln.github.io/projects/)

### How these are written

I build tools, then I publish the thing that checks them.

When a claim can be checked, the check ships with the code. plancia runs 4994 checks before every push, against a throwaway archive that never touches yours, and its release script refuses to build a release if any of them fails. claude-codex-bridge writes a session only for CLI versions it has been verified against, and ships the drift check to run after either CLI updates.

That is the whole idea. Anybody can claim a tool works. The interesting part is handing you the thing that would catch me if it did not.

The clearest example is not a tool. [placa](https://nerln.github.io/placa/) forecasts a reality show from the vote splits the broadcaster reads out on air. It also refits itself backwards, each gala using only the galas before it, and reports the result on the page even though it is bad: over the eight galas it could test, up to 14 September 2026, its ranking put the person who actually left 4.88th on average when chance would put them 3.44th. Zero hits out of eight, p = 0.0091 in a one-sided permutation test. The test is on the page, and the data is in `data/retro.json` of the repository.
