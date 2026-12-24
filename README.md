<div align="center">

# Eugenio Nerelli

I'm a developer and PhD student at the Universitat de València, in the NIMLab group, where my research is on immersive virtual reality experiences for cultural heritage. I make apps for the web and the Mac, and tools for coding agents.

[nerln.github.io](https://nerln.github.io/) · [All projects](https://nerln.github.io/projects/)

</div>

<h3 align="center">Contributions to other projects</h3>

**[CTranslate2](https://github.com/OpenNMT/CTranslate2)** is the engine under faster-whisper. Since 4.9.0 it has a Metal backend, written by [TBO22](https://github.com/TBO22), that runs Whisper on the GPU of a Mac. My changes went into it before the release: the top-k kernel at k = 16, a race between threads in matrix multiplication, GPU errors that could reach the wrong thread ([#1](https://github.com/TBO22/CTranslate2/pull/1)), and integer loops that read memory before the GPU had finished writing it ([#3](https://github.com/TBO22/CTranslate2/pull/3)). I also wrote a faster attention kernel for the Whisper encoder ([#4](https://github.com/TBO22/CTranslate2/pull/4)), merged into the branch of [#2163](https://github.com/OpenNMT/CTranslate2/pull/2163), which is still open.

**[scriba](https://github.com/nerln/scriba)** is where that work is already in use. It turns a recording into a document that says who said what, on your own machine, and it asks for the new attention by itself. With a build of that branch, transcribing four real recordings went [from 623 to 406 seconds](https://github.com/nerln/scriba#flashattention-on-metal) in all.

**[Vesuvius Challenge](https://github.com/ScrollPrize/villa/pulls?q=is%3Apr+is%3Amerged+author%3Anerln)** reads the papyrus scrolls that the eruption carbonised at Herculaneum. My merged fixes make ink detection run on Apple Silicon, repair a render mode that came out black, and keep the tools building on new versions of macOS. I also carried forward a multi-GPU training fix by axiosdevs, adding its test ([#2429](https://github.com/ScrollPrize/villa/pull/2429)). The work won [two progress prizes](https://scrollprize.org/winners), for September and October 2026.

**[SmartTubeIOS](https://github.com/milika/SmartTubeIOS/pull/171)**: channel pages load every video, not only the first page.

<h3 align="center">Projects</h3>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/nerln/approdo">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://nerln.github.io/highlights/approdo-dark.png">
<img src="https://nerln.github.io/highlights/approdo.png" alt="Approdo. Bookings for lab studies at fixed start times. Free on Cloudflare. Shows the start of its site, with the headline about bookings for lab studies and an example booking page for an invented lab." width="100%">
</picture>
</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/nerln/scriba">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://nerln.github.io/highlights/scriba-dark.png">
<img src="https://nerln.github.io/highlights/scriba.png" alt="scriba. Voice memo in, document with named speakers out, all on your machine. Shows the Mac window where the two voices of a recording are named, with the transcript below." width="100%">
</picture>
</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/nerln/plancia">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://nerln.github.io/highlights/plancia-dark.png">
<img src="https://nerln.github.io/highlights/plancia.png" alt="plancia. A Mac board for Claude Code and Codex tasks, with a spoken recap. Shows the Today window on the Mac, with a recap of the day and the next tasks by project." width="100%">
</picture>
</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/nerln/reflip">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://nerln.github.io/highlights/reflip-dark.png">
<img src="https://nerln.github.io/highlights/reflip.png" alt="reflip. Removes text watermarks with a local model, then checks they are gone. Shows the Mac window with a text to rewrite, the rewritten result and the figures measured afterwards." width="100%">
</picture>
</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/nerln/argano">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://nerln.github.io/highlights/argano-dark.png">
<img src="https://nerln.github.io/highlights/argano.png" alt="argano. Repairs a video that will not play, in the browser. Nothing is uploaded. Shows its page in the browser, with a drop area for a video that will not play and a note that the video is not uploaded." width="100%">
</picture>
</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/nerln/vesta">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://nerln.github.io/highlights/vesta-dark.png">
<img src="https://nerln.github.io/highlights/vesta.png" alt="vesta. Try your clothes on a photo of yourself. Made with Gianmattia Barone. Shows the wardrobe in the browser, with generic garments such as a cardigan and a tank top." width="100%">
</picture>
</a>
</td>
</tr>
</table>

<h3 align="center">How these are written</h3>

I build tools, then I publish the thing that checks them.

When a claim can be checked, the check ships with the code. plancia runs 4994 checks before every push, against a throwaway archive that never touches yours, and its release script refuses to build a release if any of them fails. claude-codex-bridge writes a session only for CLI versions it has been verified against, and ships the drift check to run after either CLI updates.

That is the whole idea. Anybody can claim a tool works. The interesting part is handing you the thing that would catch me if it did not.

The clearest example is not a tool. [placa](https://nerln.github.io/placa/) forecasts a reality show from the vote splits the broadcaster reads out on air. It also refits itself backwards, each gala using only the galas before it, and reports the result on the page even though it is bad: over the eight galas it could test, up to 14 September 2026, its ranking put the person who actually left 4.88th on average when chance would put them 3.44th. Zero hits out of eight, p = 0.0091 in a one-sided permutation test. The test is on the page, and the data is in `data/retro.json` of the repository.
