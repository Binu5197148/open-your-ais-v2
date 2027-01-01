---
id: "art-196"
title: "Claude Animation Skill Breakdown: Don't Pay Until You Watch"
description: "Four tools answer to the name Claude animation skill. Which to install for 3D, 2D or maps, what each licence costs, and a SKILL.md to make your own."
pubDate: "2026-11-11"
updatedDate: "2026-12-28"
toolVersion: "2026-12"
category: "Workflow"
tags:
  - "Claude Code"
  - "Skills"
  - "Motion Graphics"
  - "Remotion"
  - "HyperFrames"
  - "Workflow"
heroImage: "https://images.unsplash.com/photo-1595292340185-f8a3c5e8b593?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwxOHx8ZmlsbSUyMHNldCUyMGNpbmVtYXRvZ3JhcGh5fGVufDF8MHx8fDE3OTQzOTczNjd8MA&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "9 min read"
---

<p><em>Updated December 28, 2026. One fact changed: Claude Motion left beta on December 17. The access rule did not move, it is still Team and Enterprise only, and on Enterprise it turns on by default from January 6, 2027. Plans, prices and export formats are in <a href="/blog/claude-motion-plans-price-export-pro-alternative/">Claude Motion: why Pro users cannot use it</a>.</em></p>

<p><em>Updated December 9, 2026. Still the same four tools, and the access rule did not move: Anthropic's <a href="https://claude.com/pricing" target="_blank" rel="noopener">pricing page</a> marks Claude Motion (beta) as No on Free, Pro and both Max plans and Yes on Team and Enterprise today. The claude-animation-skill repository is at 212 stars, still with four commits, all from September 23. What changed is the question. The most typed search on this subject is now how to make a Claude animation skill of your own, so there is a new section for that near the end, with a file to copy.</em></p>

<p><em>Updated November 23, 2026. Nothing was replaced since November 11, so the four tools below are still the four. What I rechecked today: Anthropic's own <a href="https://claude.com/pricing" target="_blank" rel="noopener">pricing page</a> still marks Claude Motion (beta) as No on Free, Pro and both Max plans, and Yes on Team and Enterprise. The claude-animation-skill repository went from 143 to 183 stars and still has four commits, the last one pushed on September 23. Remotion and HyperFrames both shipped new releases this morning. One section is new, because most people who search this want a specific kind of animation: 3D, 2D, stickman or a map.</em></p>

<p>On November 4, a YouTube tutorial called <a href="https://www.youtube.com/watch?v=3tpaWHaiLQ8" target="_blank" rel="noopener">"I Made VIRAL Animation Videos Using Claude Code (FREE Plugin)"</a> went up. A week later it had passed 300,000 views, and a dozen copies of the idea followed it: free Claude skill for cartoon shorts, free Claude skill for map animations, free Claude skill for stickman videos.</p>

<p>So people now search for "the Claude animation skill" as if there were one. There is not. There are at least four different things answering to that name, built on different technology, under different licences, and one of them is not a skill at all.</p>

<p>This is a documentary read, not a hands-on test. I opened each project's own page on November 11, 2026 and I quote what it says about itself. I did not install or benchmark the four against each other. Remotion is the one that is already in my own stack, for pieces that need variations re-rendered instead of regenerated, and I wrote about that in <a href="/blog/remotion-claude-code-video-variations-director-method/">the Remotion and Claude Code method</a>.</p>

<h2>What is a Claude animation skill?</h2>

<p>A skill is a folder of instructions, and sometimes scripts, that Claude reads before it works. An animation skill teaches Claude how to write a video as code: where the frames are, how timing works, how to render the result into an MP4.</p>

<p>That is the part the thumbnails leave out. Claude is not generating footage the way Seedance or Kling does. It is writing a program, and your computer renders that program into a video. Text, shapes, charts, maps, drawn characters. Every word and every duration stays editable, which is exactly why the format is useful and exactly why it does not replace a video model.</p>

<h2>Which Claude animation skill should you install?</h2>

<p>It depends on what you want to come out the other end.</p>

<h3>1. Remotion skills: if you want motion graphics in React</h3>

<p>Remotion publishes <a href="https://www.remotion.dev/docs/ai/skills" target="_blank" rel="noopener">official agent skills</a>. The install is one line:</p>

<pre><code>npx skills add remotion-dev/skills</code></pre>

<p>The set covers creating a project, writing the animation markup, previewing in the Studio, rendering, captions, and a dedicated skill for map animations with routes, markers and camera movement. That last one is the engine behind most of the "viral map video" tutorials.</p>

<p>Read the licence before a client job. <a href="https://github.com/remotion-dev/remotion/blob/main/LICENSE.md" target="_blank" rel="noopener">Remotion's licence</a> is free for individuals, for non-profits, and for companies with up to 3 employees. Above that, a for-profit company needs a Company License. A freelancer is fine. An agency is not, unless it pays.</p>

<h3>2. HyperFrames: if you would rather write HTML</h3>

<p><a href="https://github.com/heygen-com/hyperframes" target="_blank" rel="noopener">HyperFrames</a>, from HeyGen, describes itself as a "free, open-source framework for turning HTML, CSS, media, and seekable animations into deterministic MP4 videos." It is under the Apache 2.0 licence, with no company threshold. In Claude Code it installs as a plugin:</p>

<pre><code>claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes</code></pre>

<p>For other agents the command is <code>npx skills add heygen-com/hyperframes</code>. It needs Node.js 22 or later and FFmpeg. One detail from its own README: two of the skills in the core set are marked as HyperFrames Pro, so "free" describes the framework, not every skill in the list.</p>

<h3>3. claude-animation-skill: if you want a hand-drawn look</h3>

<p>This is the one closest to the cartoon videos. The <a href="https://github.com/buildwithhanif/claude-animation-skill" target="_blank" rel="noopener">repository</a> describes itself as "Hand-drawn 2D animation, written as code": paper grain, hatching, brush ink, watercolour, with sound synthesised from the same timeline as the picture. It runs on Node canvas and FFmpeg, and its README says it needs no browser, no GPU and no API keys. MIT licence, Node 20 or later.</p>

<pre><code>claude plugin marketplace add buildwithhanif/claude-animation-skill
claude plugin install claude-animation@claude-animation-skill</code></pre>

<p>It is also the youngest of the three. On the day I read it, the repository showed 143 stars and four commits. That is not a criticism. It is a reason to open the <code>SKILL.md</code> and read it before you install, which is the habit I keep arguing for in <a href="/blog/5-week-skills-11-local-ship-1080p/">the weekly skills column</a>. A skill is code that runs on your machine.</p>

<h3>4. Claude Motion: not a skill, and not for everyone</h3>

<p>On October 8, 2026, Anthropic launched a feature called Motion in beta, inside the Claude app. According to <a href="https://www.digitaltrends.com/computing/claude-can-now-build-live-dashboards-and-animated-explainers-from-your-data/" target="_blank" rel="noopener">Digital Trends</a> and <a href="https://testingcatalog.com/claude-launches-dashboards-and-motion-in-beta" target="_blank" rel="noopener">TestingCatalog</a>, it works on the same principle as the skills above: Claude writes code that animates text, charts, shapes and images, with no video model involved, and you export an MP4.</p>

<p>The catch is access. Both reports say Motion is limited to Team and Enterprise plans, and on Enterprise an administrator has to switch it on. If you are on a personal plan and a tutorial tells you to "just use Claude Motion", that is why you cannot find it. Anthropic's pricing table confirmed the same split when I read it on November 23.</p>

<h2>Can Claude make 3D, 2D or stickman animation?</h2>

<p>Yes to all three, with one condition that changes what you install. None of these tools draws frames the way a video model does. Claude writes code, and the look comes from the library that code runs on. So the question is not which skill is best. It is which library makes the kind of picture you want.</p>

<table>
<thead>
<tr><th>You want</th><th>Start with</th><th>What its own page says</th></tr>
</thead>
<tbody>
<tr><td>3D objects, 3D type, camera moves</td><td>Remotion or HyperFrames</td><td>Remotion documents <a href="https://www.remotion.dev/docs/three" target="_blank" rel="noopener">@remotion/three</a>, its React Three Fiber integration. The HyperFrames README lists Three.js among its animation adapters and 3D among the blocks in its registry</td></tr>
<tr><td>Hand-drawn 2D with characters</td><td>claude-animation-skill</td><td>"Hand-drawn 2D animation, written as code", with character rigs and example films in the repository</td></tr>
<tr><td>Stickman</td><td>Any of the three</td><td>No README among the three names a stickman skill. It is a style, and it goes in the Style line of the brief below</td></tr>
<tr><td>Maps with routes</td><td>Remotion</td><td>The <code>/remotion-maps</code> skill covers routes, markers and 3D geographic flyovers</td></tr>
<tr><td>Charts and text from your data, no install</td><td>Claude Motion</td><td>Inside the Claude app, on Team and Enterprise only</td></tr>
</tbody>
</table>

<p>Two limits worth knowing before you promise anything to a client. First, 3D here means 3D drawn by code in a browser engine. It is good for logos, type, product shapes and abstract scenes. It is not character animation with a rigged model, and for that kind of work the route is a 3D program, which is what <a href="/blog/blender-mcp-claude-blockout-previs-director-workflow/">Blender MCP</a> is for.</p>

<p>Second, everything on this list ends in a video file. A lot of the searches around this topic are for Roblox animation, and none of the three READMEs mentions Roblox at all. If a tutorial shows a Roblox short made "with Claude", what you are watching is a video about Roblox, rendered as an MP4, not an animation that loads inside the game.</p>

<h2>Is the Claude animation skill free?</h2>

<p>The skills are. The rest is not automatically. You need a Claude plan that includes Claude Code, or another coding agent. The render runs on your own computer, so the cost there is time. And if you pick Remotion inside a company with more than three people, the licence is paid.</p>

<p>None of that makes the tutorials dishonest. It makes "100% free forever" a headline, and the licence file the place where the real answer lives.</p>

<p>If what you want is the round head and blue hoodie look that took over YouTube in December, read <a href="/blog/toi-style-animation-what-if-story-sheet-claude-blender/">what TOI style animation is made of</a> before you install anything. The look is not what made that channel.</p>

<h2>How to make an animation with Claude</h2>

<p>The same five steps work for any of the three skills:</p>

<ol>
  <li><strong>Install one skill, not three.</strong> They overlap, and Claude will mix their conventions if all of them are loaded.</li>
  <li><strong>Write the beats before you open Claude.</strong> One line per beat, with the second it starts and the second it ends.</li>
  <li><strong>Give Claude the brief below.</strong> Format, length, style and beats, in that order.</li>
  <li><strong>Preview before you render.</strong> Fix timing in the preview. A full render is the slow step.</li>
  <li><strong>Change one thing per pass.</strong> "Make it better" gets you a different video. "Hold beat 3 half a second longer" gets you the same video, improved.</li>
</ol>

<p>Here is the brief, ready to paste and fill in:</p>

<pre><code>Make a [15]-second animation, [1080x1920], [30] fps.

Subject: [one sentence. What the viewer should understand at the end.]

Style: [flat shapes / hand-drawn ink / map with routes]. Two colors plus white.
One typeface. No stock icons.

Beats:
0.0s to 2.0s  [what appears, and how it enters]
2.0s to 6.0s  [what changes, and why the eye should follow it]
6.0s to 11.0s [the one move that carries the idea]
11.0s to 15.0s [what stays on screen, and for how long it holds]

Rules: nothing moves without a reason. Ease in and out on every move.
Hold the last frame for 1.5 seconds. Show me a preview before rendering.</code></pre>

<h2>How do you make your own Claude animation skill?</h2>

<p>You do not build an engine. The three projects above already did that work. What you make is the thin part on top: a file that tells Claude your format, your style and your rules, so you stop retyping them in every prompt.</p>

<p>Anthropic's <a href="https://code.claude.com/docs/en/skills" target="_blank" rel="noopener">skills documentation</a> gives the whole recipe in two parts. A skill is a folder with a file named <code>SKILL.md</code> inside. The file opens with a short header, a name and a description that tells Claude when to use it, and below the header you write the instructions in plain language. A personal skill lives in <code>~/.claude/skills/</code>, in a folder of its own, and the folder name becomes the command you type.</p>

<ol>
  <li><strong>Install one engine first.</strong> Pick it from the table above. Your skill will lean on it.</li>
  <li><strong>Make the folder.</strong> In the terminal: <code>mkdir -p ~/.claude/skills/house-animation</code></li>
  <li><strong>Save the file below</strong> in that folder as <code>SKILL.md</code>, and fill in the brackets.</li>
  <li><strong>Open Claude Code and ask for an animation,</strong> or type <code>/house-animation</code>. The documentation says Claude Code watches that folder, so an edit to the file is picked up without a restart.</li>
</ol>

<pre><code>---
name: house-animation
description: Makes short animated videos in our house style. Use when the user asks for an animation, a motion graphic, an explainer or an animated short.
---

# House animation

Engine: use the [Remotion / HyperFrames / claude-animation] skill
that is already installed. Do not mix engines.

Before writing any code, ask for:
1. The one sentence the viewer should understand at the end
2. Format and length (default 1080x1920, 30 fps, 15 seconds)
3. A beat list with a start and an end second for each beat

House style:
- Two colors plus white: [#hex] and [#hex]
- One typeface: [name]
- Look: [flat shapes / hand-drawn ink / stickman]
- No stock icons

Rules:
- Nothing moves without a reason
- Ease in and out on every move
- Hold the last frame for 1.5 seconds
- Show a preview and wait for approval before the full render
- In a revision, change only what was asked</code></pre>

<p>One limit from the same documentation: a personal skill is on your machine, so it does not follow you into Cowork or cloud sessions. For those, the page explains how to enable the skill on your account or commit it to the project's repository.</p>

<p>Look at what that file is made of. No code. A format, a palette, a typeface and five rules about restraint. That is why two people with the same engine get different films, and it is the part no download gives you.</p>

<h2>The skill gives you motion. It does not give you an idea.</h2>

<p>Watch five of the viral videos in a row and you will see the problem. The same stickman. The same map zoom. The same "what if" premise with a different country in the title. The skill is free, so everyone installed it, and everyone asked it for the first thing that came to mind.</p>

<p>That is the oldest result in this business. When a tool gets cheap, the tool stops being the difference. Motion design was never the keyframes. It was deciding what moves, when, and what stays still so the move means something. A good animator spends more time on the hold than on the move.</p>

<p>So use the skill. It is a remarkable thing to be able to type a beat sheet and get a rendered film back, and I would rather have it than not. But fill in the brief above before you prompt, especially the line that says what the viewer should understand at the end. If you cannot write that sentence, no skill is going to write it for you.</p>

<p>If you want skills built around a specific production job instead of a general engine, the ones I give away are on <a href="/skills/">the skills page</a>.</p>

<section class="article-note note-sources">
<h2>Sources and verification</h2>
<p>Read on November 11, 2026. Remotion skills, install commands and skill list: remotion.dev/docs/ai/skills. Remotion licence terms: LICENSE.md in the remotion-dev/remotion repository. HyperFrames description, licence, install commands, requirements and the Pro marking on two core skills: the README at github.com/heygen-com/hyperframes. claude-animation-skill description, licence, requirements, star and commit counts: the repository page at github.com/buildwithhanif/claude-animation-skill, as shown that day. Claude Motion launch date, how it works and plan availability: Digital Trends and TestingCatalog, both dated October 8, 2026; I did not find the feature on a personal plan to confirm it first hand. View count for the YouTube tutorial is the public counter on November 11. No skill was installed or run for this article. Rechecked on November 23, 2026: the plan comparison table at claude.com/pricing for Claude Motion; star and commit counts on the claude-animation-skill repository; the Three.js and 3D lines in the HyperFrames README; remotion.dev/docs/three and the maps skill description at remotion.dev/docs/ai/skills. The three READMEs were searched for the words Roblox and stick, with no result. Rechecked on December 9, 2026: claude.com/pricing for Claude Motion; the claude-animation-skill repository through the GitHub API (212 stars, four commits, last push September 23, 2026, MIT); and, for the section on making your own skill, the folder location, the SKILL.md header, the command name, live change detection and the Cowork and cloud limit in Anthropic's skills documentation at code.claude.com/docs/en/skills.</p>
</section>
