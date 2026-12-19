---
id: "art-212"
title: "HyperFrames vs Remotion: Which Is Right For You?"
description: "HyperFrames is free under Apache 2.0 and writes video in HTML. Remotion uses React and charges companies above three people. Licenses, prices and a checklist."
pubDate: "2026-12-19"
toolVersion: "2026-12"
category: "Tools"
tags:
  - "HyperFrames"
  - "Remotion"
  - "Claude Code"
  - "Motion Graphics"
  - "Video Automation"
  - "Licensing"
heroImage: "https://images.unsplash.com/photo-1630754157861-e4ffc56bc000?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHw0fHxzaGFkb3clMjBsaWdodCUyMHBvcnRyYWl0fGVufDF8MHx8fDE3OTc2NzU0MTB8MA&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "7 min read"
---

<p>HyperFrames and Remotion do the same job: you describe a video in code, a headless browser plays it frame by frame, and FFmpeg turns the frames into an MP4. The difference that decides most cases is not in the render. HyperFrames is plain HTML under an Apache 2.0 license. Remotion is React under its own license, free up to three people and paid above that.</p>

<p>Both are installed on my machine, and Claude drives both. This page is not a benchmark. I did not render the same piece twice and time it. It is what the two projects publish about themselves, read on December 19, 2026, with my reading of what it means for someone who delivers video for a living.</p>

<h2>What is HyperFrames?</h2>

<p>HyperFrames is an open-source framework from HeyGen. The pitch on <a href="https://github.com/heygen-com/hyperframes" target="_blank" rel="noopener">its GitHub page</a> is short: write HTML, render video. A composition is an ordinary <code>index.html</code>, and timing is declared with data attributes on the elements. No React, no build step you have to understand first.</p>

<p>It was built for the way people work now, with an agent writing the file. The README lists install routes for Claude Code, Codex, Cursor, Copilot and Gemini CLI, and ships ten skills, among them one for the command line and one for a registry of about 450 ready blocks.</p>

<p>The numbers on the project's own page on the day I read it: 110.3 thousand stars, 189 contributors, and release v0.10.50 published the same day. Read that version number again. It is 0.10, and it moves several times a week. That is good news and a warning in one line.</p>

<h2>What is Remotion?</h2>

<p>Remotion is the older of the two and the one that proved the idea. A video is a React component, each frame is a function of the frame number, and anything React can draw can become a shot. <a href="https://github.com/remotion-dev/remotion" target="_blank" rel="noopener">Its repository</a> shows 80.3 thousand stars and version 4.0.550, released on December 14.</p>

<p>I wrote about how I use it in <a href="/blog/remotion-claude-code-video-variations-director-method/">the piece on video variations</a>: one template, many versions, rendered again when the client changes a word. That is still where it is strongest. If your team already writes React, the video is one more component in a codebase you know.</p>

<h2>Is HyperFrames free? And Remotion?</h2>

<p>This is the table I would want before choosing. Every line comes from the project's own license or pricing page.</p>

<table>
<thead>
<tr><th></th><th>HyperFrames</th><th>Remotion</th></tr>
</thead>
<tbody>
<tr><td>You write</td><td>HTML with data attributes</td><td>React components</td></tr>
<tr><td>License</td><td>Apache 2.0</td><td>Remotion License, source-available</td></tr>
<tr><td>Free for</td><td>Everyone, commercial use included</td><td>Individuals, non-profits and for-profit companies with up to 3 employees</td></tr>
<tr><td>Paid when</td><td>You want HeyGen's hosted Studio or cloud render</td><td>Your company has more than 3 people</td></tr>
<tr><td>Price</td><td>Studio Pro, $25 a month with 25,000 credits</td><td>$25 a month per seat, or $0.01 per render with a $100 monthly minimum</td></tr>
<tr><td>Needs</td><td>Node.js 22.19 or newer, FFmpeg</td><td>Node.js and React knowledge</td></tr>
<tr><td>Version read</td><td>v0.10.50, Dec 19</td><td>v4.0.550, Dec 14</td></tr>
</tbody>
</table>

<p>The engine, the command line, the skills and the browser editor of HyperFrames are free. What HeyGen sells is the hosted side. One detail does not match between its own pages: the README says a new web account gets up to 20,000 credits once, and the site's FAQ says 5,000. Trust the number you see at signup.</p>

<p>Remotion's free tier is generous for one person. The line to watch is the head count. <a href="https://github.com/remotion-dev/remotion/blob/main/LICENSE.md" target="_blank" rel="noopener">The license</a> says free for "a for-profit organization with up to 3 employees". A production company with four people is already a paying customer, at <a href="https://www.remotion.dev/docs/license/pricing" target="_blank" rel="noopener">$25 a seat</a> for people who make videos by hand, or a cent per render for automated pipelines. The same file warns that the license will change a little in Remotion 5.0, so read it again when that ships.</p>

<p>Neither price is high. The point is to know it before the fourth person joins, not when an email from a licensing team arrives.</p>

<h2>How do you install each one?</h2>

<p>Copied from the two READMEs.</p>

<pre><code>HYPERFRAMES
npx hyperframes init my-video
cd my-video
npx hyperframes preview
npx hyperframes render

As a skill, any agent:
npx skills add heygen-com/hyperframes

In Claude Code:
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes

REMOTION
npx create-video@latest</code></pre>

<p>HyperFrames also has a connector in beta for Claude, ChatGPT and Grok, for people who never open a terminal. I would still start local. A video you can render on your own machine is a video you can render next year.</p>

<h2>Can you move a Remotion project to HyperFrames?</h2>

<p>Yes, in one direction. HeyGen publishes a migration skill:</p>

<pre><code>npx skills add heygen-com/hyperframes --skill remotion-to-hyperframes</code></pre>

<p>Its own <a href="https://hyperframes.studio/vs/remotion" target="_blank" rel="noopener">comparison page</a> says plainly that there is no export back to Remotion. So migrate a copy, keep the original repository, and render both once before you delete anything.</p>

<p>Read that comparison page knowing who wrote it. It is HeyGen describing its competitor, and it states that no hands-on tests were run. It is useful for the list of differences. It is not a verdict.</p>

<p>The same page lists what a HyperFrames composition must respect to render the same way every time: a paused timeline, no wall clocks and no unseeded randomness. In practice that means an animation that depends on the current time or on a random number will look fine in preview and come out different in the file. Remotion has the same discipline for the same reason. It is the price of frame-accurate video in a browser.</p>

<h2>Which one should you install?</h2>

<p>My reading, as someone who directs and does not program.</p>

<p><strong>HyperFrames, if an agent writes the file.</strong> HTML is the thing these models have seen most. There is less to explain and less to break, and when the result is wrong you can open the file and find the title you want to move.</p>

<p><strong>Remotion, if you already have React.</strong> A design system in components, charts fed by data, a product team that will maintain the template. Four versions of maturity count too. Version 4 breaks less often than version 0.10.</p>

<p><strong>HyperFrames, if the company is growing and the license matters.</strong> Apache 2.0 has no head count.</p>

<p><strong>Neither, if the shot has a person in it.</strong> Both draw graphics. A face, a hand, a street come from a camera or from a video model. I keep the graphics in code and the image in the model, and I cut the two together in the edit. If you want the map of the paid and free animation skills around this, it is in <a href="/blog/claude-animation-skill-free-or-paid-which-to-install/">which Claude animation skill to install</a>.</p>

<p>And the part no framework does: deciding what goes on screen and for how long. The tool renders what the file says. Somebody still has to know that the title is two frames late.</p>

<h2>A checklist to copy before you choose</h2>

<pre><code>HYPERFRAMES OR REMOTION (read the licenses on the day you decide)

Team
[ ] People in the company today: __   in a year: __
[ ] More than 3? Remotion is paid: $25 per seat or $0.01 per render
[ ] Somebody here writes React:        yes / no

Machine
[ ] Node.js 22.19 or newer             node -v
[ ] FFmpeg installed                   ffmpeg -version

The piece
[ ] Graphics only, no filmed people:   yes / no
[ ] Same template, many versions:      yes / no
[ ] Who will fix it in six months, a person or an agent?

Safety
[ ] Version pinned in the project (HyperFrames is 0.x and moves fast)
[ ] One full render saved as reference before any update
[ ] Migrating from Remotion: copy first, it does not come back</code></pre>

<p>If you can only test one thing, test the update. Render a finished piece, update the framework, render again and compare the two files. A tool that changes several times a week is a gift until the day it changes the piece you already delivered.</p>

<p><em>Sources, all read on December 19, 2026: <a href="https://github.com/heygen-com/hyperframes" target="_blank" rel="noopener">HyperFrames on GitHub</a> (license, requirements, commands, skills, credits) | <a href="https://github.com/heygen-com/hyperframes/releases/latest" target="_blank" rel="noopener">HyperFrames latest release</a> | <a href="https://hyperframes.heygen.com/" target="_blank" rel="noopener">HyperFrames site and FAQ</a> | <a href="https://hyperframes.studio/vs/remotion" target="_blank" rel="noopener">HeyGen's comparison page</a> | <a href="https://github.com/remotion-dev/remotion/blob/main/LICENSE.md" target="_blank" rel="noopener">Remotion license</a> | <a href="https://www.remotion.dev/docs/license/pricing" target="_blank" rel="noopener">Remotion pricing</a> | <a href="https://github.com/remotion-dev/remotion/releases/latest" target="_blank" rel="noopener">Remotion latest release</a>. This is a reading of published documents, not a hands-on comparison.</em></p>
