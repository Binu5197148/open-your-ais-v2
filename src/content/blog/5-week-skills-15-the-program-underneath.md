---
id: "art-205"
title: "Five Claude Skills and the Program Each One Leans On"
description: "A Resolve scripting skill, a stickman video director, an ink animation kit, a diagram tool and Obsidian's own skills, each read for the program it depends on."
pubDate: "2026-12-07"
toolVersion: "2026-12"
category: "AI"
tags:
  - "AI Tools"
  - "Workflow"
  - "Craft"
  - "Skills"
  - "5 Week Skills"
heroImage: "https://images.unsplash.com/photo-1588701740889-28c49b48767c?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwzfHxzaGFkb3clMjBsaWdodCUyMHBvcnRyYWl0fGVufDF8MHx8fDE3OTY2Mzg0NzJ8MA&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "12 min read"
featured: true
---

<p>Does a Python script still run from the Scripts menu of the free DaVinci Resolve 21.1? I could not answer that this morning.</p>

<p>Two repositories I read today point in different directions. The skill in the first entry below says the Workspace menu runs scripts on every edition, free and Studio. The README of a separate project, davinci-resolve-mcp, reports that Resolve 21.1 moved Python scripting to Studio, and that on the free edition the menu no longer lists <code>.py</code> files while a Lua script in the same folder still shows up. That report rests on one user's bug, and its author calls the rest unconfirmed. I did not install 21.1 to check.</p>

<p>The question gave me the thread for the week. Each of these five leans on another program whose rules it does not set: an editor, a video model, a browser, a CDN, a notes app.</p>

<h2>How I checked</h2>

<p>This is a documentary review, not a hands-on test. I read each repository's own files on December 7, 2026: the README, the skill file, and the reference or licence file named in each entry. Stars, forks, licence and last push come from GitHub in one snapshot that morning, between 10:13:00 and 10:13:02 UTC. Where a claim depends on one line, the link goes to that line at a fixed commit.</p>

<p>I did not install or run any of the five. Every number below is the author's unless I say I counted it.</p>

<h2>1. DaVinci Resolve and Fusion</h2>

<p>A skill that teaches the agent to write DaVinci Resolve automation scripts and build Fusion macros, kept inside the repository of AutoSubs, a subtitle app for Resolve.</p>

<p><strong>Link.</strong> <a href="https://github.com/tmoroney/auto-subs/tree/54935d62973a2a3f4b6977c656bc93ab369d3b50/.agents/skills/davinci-resolve-fusion" target="_blank" rel="noopener">the davinci-resolve-fusion folder in auto-subs</a>, by tmoroney, the author of AutoSubs.</p>

<p><strong>What it does.</strong> It gives the agent three sources and tells it which to trust first: a plain-text copy of Resolve's official scripting README, then tested working code, then a Fusion scripting manual converted from PDF and split into one file per topic and one per class, so the agent opens only the part it needs. On top of that come guides for building <code>.setting</code> macros, exposing their controls, animating with keyframes, and turning a macro into a title, transition or generator for the Edit page. Two small scripts run a file through Resolve and refresh the API notes after an update. The skill names its own biggest trap: keyframe handles are relative when you set them in a script and absolute inside a <code>.setting</code> file.</p>

<p><strong>Who it is for.</strong> The assistant editor who renders the same deliverables from twenty timelines every Friday and wants one script to queue them. Or the motion designer who wants a lower third as a Fusion title with three controls the editor can touch.</p>

<p><strong>What it saves.</strong> It replaces a first afternoon with Blackmagic's scripting docs. If you already script Resolve, it saves you the lookup and little else.</p>

<p><strong>Cost to install.</strong> Two commands, and Resolve already on the machine. The skill is not published on its own, so you copy its folder out of the app's repository.</p>

<pre><code>git clone --depth 1 https://github.com/tmoroney/auto-subs.git
cp -r auto-subs/.agents/skills/davinci-resolve-fusion ~/.claude/skills/</code></pre>

<p><strong>The catch.</strong> The route an agent would prefer is the paid one. The skill ships a runner that calls Resolve's <code>fuscript</code> from the terminal, and the same paragraph says that route <a href="https://github.com/tmoroney/auto-subs/blob/54935d62973a2a3f4b6977c656bc93ab369d3b50/.agents/skills/davinci-resolve-fusion/SKILL.md?plain=1#L88-L93" target="_blank" rel="noopener">requires Resolve Studio and does not work on the free edition</a>. On the free edition the fallback is the menu: you drop the file into the Fusion Scripts folder and pick it from Workspace, Scripts, by hand. That menu is where the opening question lives. The davinci-resolve-mcp README reports that <a href="https://github.com/samuelgursky/davinci-resolve-mcp/blob/68b08b9d25b37ae7175e91073581acf1cbf95204/README.md?plain=1#L66-L75" target="_blank" rel="noopener">on free 21.1 the menu lists Lua scripts and no longer lists Python ones</a>. If you are on the free edition, ask the agent for Lua.</p>

<p>Read the manual with the skill's own warning in mind. It is the Fusion 8 scripting guide, and the skill ranks it last because it is <a href="https://github.com/tmoroney/auto-subs/blob/54935d62973a2a3f4b6977c656bc93ab369d3b50/.agents/skills/davinci-resolve-fusion/SKILL.md?plain=1#L26-L29" target="_blank" rel="noopener">"an older snapshot that can be outdated or inaccurate"</a>. Every manual file repeats that warning at the top.</p>

<p><strong>Verified.</strong> December 7, 2026, at commit <code>54935d6</code>. The numbers belong to the whole AutoSubs repository: 4,661 stars and 337 forks; MIT; created March 15, 2023, last pushed December 3. Read: the skill's <code>SKILL.md</code>, its file tree, the manual index and the first manual chapter, plus the free-edition section of the davinci-resolve-mcp README at commit <code>68b08b9</code>. The skill says the manual has 46 class files; I counted 46.</p>

<h2>2. Stickman Video Director</h2>

<p>A skill that turns a topic, an article or a finished script into a stickman video in one of eighteen styles, with voice, captions and sound.</p>

<p><strong>Link.</strong> <a href="https://github.com/kaomei/stickman-video-director" target="_blank" rel="noopener">github.com/kaomei/stickman-video-director</a>, by kaomei. The README has a moving sample for every style.</p>

<p><strong>What it does.</strong> It has two engines. The Model Engine writes an outline, an audio plan and a storyboard, then one self-contained prompt per scene for a video model; the samples were made in Google Flow, and the agent can drive the browser to generate the clips. The Code Engine draws the characters, sets and props once as layered images, writes the code that animates them and renders the film on your machine. Either way you approve the script first, and in the Code Engine also a 20-second opening with sound. A sound library ships inside the skill, with a command that suggests effects for a scene and exports the chosen files with their credits.</p>

<p><strong>Who it is for.</strong> The producer of an explainer channel who has a script every week and no animator.</p>

<p><strong>What it saves.</strong> It replaces commissioning a 2D animatic for each episode. If the channel's look is your own drawing, there is nothing here you want replaced.</p>

<p><strong>Cost to install.</strong> One message to your agent, copied from the README. On first use the agent checks what is missing and offers to set it up, and a manual guide covers the terminal route. GitHub's API lists the repository at 821,588 KB, about 800 MB, so expect a long download.</p>

<pre><code>Help me install this skill:
https://github.com/kaomei/stickman-video-director

After installation, read SKILL.md and tell me you're ready.</code></pre>

<p><strong>The catch.</strong> The music comes with a credit line attached to every video. I counted the catalog: all 31 music tracks are CC BY 4.0, and all 31 are by Kevin MacLeod. The library's own notes say to <a href="https://github.com/kaomei/stickman-video-director/blob/dfb15723c4007f3e2eff3eb148a3e18d7cf6adaa/skills/directing-stickman-videos/references/b-audio-library.md?plain=1#L84-L85" target="_blank" rel="noopener">keep the title, author, source and licence link in the video's description</a>, and add that the licences "do not imply author endorsement or a guarantee against automated platform claims". The effects are mostly CC0, but 34 of them also ask for credit: 28 under CC BY 4.0 and 6 under CC BY 3.0. The export writes a credits file; put it in the description before you publish.</p>

<p>The second line to read is about the free path. The Code Engine promises no video model credits, and the README says <a href="https://github.com/kaomei/stickman-video-director/blob/dfb15723c4007f3e2eff3eb148a3e18d7cf6adaa/README.md?plain=1#L794" target="_blank" rel="noopener">all its demos were made with Codex</a>, whose built-in image model drew the assets. In Claude Code you bring your own image and voice tools, and the <a href="https://github.com/kaomei/stickman-video-director/blob/dfb15723c4007f3e2eff3eb148a3e18d7cf6adaa/README.md?plain=1#L782" target="_blank" rel="noopener">FAQ lists those costs</a> next to the agent plan.</p>

<p><strong>Verified.</strong> December 7, 2026, at commit <code>dfb1572</code>. 10,280 stars and 1,744 forks; MIT; created August 3, last pushed December 7 at 07:15 UTC. Read: the README, <code>references/b-audio-library.md</code> and <code>catalog.json</code>. The library promises 774 effects and transitions, 31 tracks and 85 stingers; I counted 730 effects plus 44 transitions, 31 tracks and 85 stingers in the catalog. The gallery shows nine A styles and nine B styles, eighteen in all.</p>

<h2>3. line-art-animation</h2>

<p>A skill and a small TypeScript library for ink-on-paper figures that walk, ride and react, drawn live in SVG, in scenes that run from day to night.</p>

<p><strong>Link.</strong> <a href="https://github.com/JDhruv14/line-art-animation" target="_blank" rel="noopener">github.com/JDhruv14/line-art-animation</a>, by JDhruv14. The README opens on a canal street that goes from late afternoon to night.</p>

<p><strong>What it does.</strong> Four dependency-free modules: drawing primitives, a walk and run solver, springs and wind, and a time-of-day palette. The solver keeps the planted foot still on the ground at the figure's travel speed, which is why the walks do not skate. The skill works the way an animation lead would: pin the look, build one figure, <a href="https://github.com/JDhruv14/line-art-animation/blob/f9be468823ce9efa763be038dca1a90077d2404e/skills/line-art-animation/SKILL.md?plain=1#L41-L43" target="_blank" rel="noopener">show it and get a yes before building the rest</a>, then check frame strips at zoom. For video, a script drives headless Chrome one frame at a time, so the render does not depend on how fast the machine is, and ffmpeg encodes the frames. A second script measures a reference clip, resampled by time, because most social clips have a variable frame rate.</p>

<p><strong>Who it is for.</strong> The motion designer who needs a hand-drawn header that loops on a client's site, and a 30-second cut of the same scene for social.</p>

<p><strong>What it saves.</strong> It replaces drawing a walk cycle frame by frame. If the brief asks for a named illustrator's own line, it saves nothing.</p>

<p>The capture script takes its length as a frame count: the README's example is 900 frames at 30 fps for 30 seconds. For a cut of 1 minute 47 at 24 or 25 fps, <a href="https://axenworks.com/timecode-calculator/" target="_blank" rel="noopener">the timecode calculator</a> turns the length into the number the script wants.</p>

<p><strong>Cost to install.</strong> Four commands in Claude Code, with Node 22.18 or newer on the path.</p>

<pre><code>git clone https://github.com/JDhruv14/line-art-animation.git
cd line-art-animation
claude plugin marketplace add "$PWD"
claude plugin install line-art-animation@line-art-animation-kit</code></pre>

<p><strong>The catch.</strong> The install section says the skill and its kit server <a href="https://github.com/JDhruv14/line-art-animation/blob/f9be468823ce9efa763be038dca1a90077d2404e/README.md?plain=1#L29-L30" target="_blank" rel="noopener">work without <code>npm install</code></a>, and that is true for reading the kit. Thirty lines down comes the rest: <a href="https://github.com/JDhruv14/line-art-animation/blob/f9be468823ce9efa763be038dca1a90077d2404e/README.md?plain=1#L62-L64" target="_blank" rel="noopener">the preview needs npm dependencies, capture needs Chrome or Chromium, and encoding needs FFmpeg</a>. The video at the top of the page needs all three. The author's own timing for that capture is <a href="https://github.com/JDhruv14/line-art-animation/blob/f9be468823ce9efa763be038dca1a90077d2404e/references/video.md?plain=1#L15" target="_blank" rel="noopener">about 90 seconds for 900 frames at 1080p</a>.</p>

<p><strong>Verified.</strong> December 7, 2026, at commit <code>f9be468</code>. 1,554 stars and 209 forks; MIT; created November 10, last pushed November 28. Read: the README, <code>SKILL.md</code> and <code>references/video.md</code>. The README promises four modules; I counted four files in <code>lib/</code>.</p>

<h2>4. Sketchy</h2>

<p>A skill and MCP server that lets the assistant draw interactive, hand-drawn diagrams beside its answer: flowcharts, timelines, maps, labeled photos.</p>

<p><strong>Link.</strong> <a href="https://github.com/ddkbs/sketchy" target="_blank" rel="noopener">github.com/ddkbs/sketchy</a>, by ddkbs. The README shows a drawing for every kind it supports.</p>

<p><strong>What it does.</strong> The model decides what to draw and how to label it; Sketchy decides where things go, from a library of parts with named anchor points and an automatic layout, so the model never computes coordinates. Walkthroughs light up one part per step and fade the rest. Ready-made shapes cover timeline, cycle, pyramid, funnel, venn, matrix and mind map, and flowcharts can run in swimlanes to show who does what. You can draw on the result with a red pen and send it back with a question, and export to SVG, PNG or Excalidraw, one file per step for slides. It works in Claude chat, the phone app included, as an uploaded skill, and in Claude Code as an MCP server.</p>

<p><strong>Who it is for.</strong> The producer explaining a post pipeline to a client: camera, data wrangling, proxies, edit, colour, delivery, one step lit at a time, in lanes for each person responsible.</p>

<p><strong>What it saves.</strong> It replaces the diagram you would build in a slide tool. If the client only needs the list of steps, it saves nothing.</p>

<p><strong>Cost to install.</strong> One command in Claude Code, with Node 20 or newer. In Claude chat, no command: you upload the skill zip from the latest release in Settings.</p>

<pre><code>claude mcp add sketchy --scope user -- npx -y @ddkbs/sketchy</code></pre>

<p><strong>The catch.</strong> Both routes update themselves. In chat, the skill <a href="https://github.com/ddkbs/sketchy/blob/b5cb4a4de788671c630a5f50d03dc8e7ebeb3230/README.md?plain=1#L165" target="_blank" rel="noopener">loads its drawing code from jsDelivr, off the repository's <code>cdn</code> branch, and follows the current minor version</a>. In Claude Code, <a href="https://github.com/ddkbs/sketchy/blob/b5cb4a4de788671c630a5f50d03dc8e7ebeb3230/README.md?plain=1#L192" target="_blank" rel="noopener">npx downloads the server on first start and picks up new versions on its own</a>. The code you looked at on Monday may not be the code drawing on Friday. For chat the author offers a fix in the same paragraph: a <code>-pinned</code> zip that loads one fixed commit and checks it with an integrity hash. For Claude Code the README shows no pinned command; npm accepts a version number after the package name, if you want one.</p>

<p>One more size to know: photo labeling uses a vision model that runs on your computer, downloaded the first time you label a photo, from about 280 MB for the small one to about 3.1 GB for the large.</p>

<p><strong>Verified.</strong> December 7, 2026, at commit <code>b5cb4a4</code>. 542 stars and 45 forks; MIT; created October 8, last pushed November 30. Read: the README, including the install, configuration and licence sections.</p>

<h2>5. Obsidian skills</h2>

<p>The skills published by the makers of Obsidian, for writing notes, building database views and canvases, and driving the app from the command line.</p>

<p><strong>Link.</strong> <a href="https://github.com/obsidianmd/obsidian-skills" target="_blank" rel="noopener">github.com/obsidianmd/obsidian-skills</a>, by obsidianmd.</p>

<p><strong>What it does.</strong> Seven skills. One writes Obsidian's flavour of Markdown, with wikilinks, embeds, callouts and properties. One builds Bases, the <code>.base</code> files that show notes as a table, cards, a list, a map or a kanban, with filters and formulas. One writes JSON Canvas boards. One drives a running Obsidian through its command line: read, create, search, move notes. One syncs and publishes vaults without the app. One pulls clean text out of web pages. The last, Knap, renders Markdown templates from JSON or CSV data, including many files in one batch.</p>

<p><strong>Who it is for.</strong> The producer who keeps one note per deliverable and wants the agent to turn the schedule's CSV export into those notes, then build a kanban of what is delivered, filtered by client.</p>

<p><strong>What it saves.</strong> It replaces learning the YAML behind a Bases view and typing thirty notes by hand. If you do not use Obsidian, nothing.</p>

<p><strong>Cost to install.</strong> Two commands in Claude Code, or one click from the official Claude plugin directory.</p>

<pre><code>claude plugin marketplace add obsidianmd/obsidian-skills
claude plugin install obsidian@obsidian-skills</code></pre>

<p><strong>The catch.</strong> The command line can report success after a failure. The CLI skill says it in one line: <a href="https://github.com/obsidianmd/obsidian-skills/blob/9c9560a870fd490b0e1a847f2c8401a50e2d931d/plugins/obsidian/skills/obsidian-cli/SKILL.md?plain=1#L16" target="_blank" rel="noopener">"The CLI exits with status 0 even when a command fails"</a>, and it tells the agent to read the output before saying a command worked. An agent that trusts the exit code will tell you a note exists when it does not, so ask to see the note. The same skill <a href="https://github.com/obsidianmd/obsidian-skills/blob/9c9560a870fd490b0e1a847f2c8401a50e2d931d/plugins/obsidian/skills/obsidian-cli/SKILL.md?plain=1#L8" target="_blank" rel="noopener">needs Obsidian open on the desktop</a>, and the headless skill's Sync and Publish <a href="https://github.com/obsidianmd/obsidian-skills/blob/9c9560a870fd490b0e1a847f2c8401a50e2d931d/plugins/obsidian/skills/obsidian-headless/SKILL.md?plain=1#L16" target="_blank" rel="noopener">each need an active subscription</a>.</p>

<p><strong>Verified.</strong> December 7, 2026, at commit <code>9c9560a</code>. 56,952 stars and 4,012 forks; MIT; created January 2, last pushed November 26. Read: the README and the <code>SKILL.md</code> files for the CLI, Bases, Knap and Headless. The README's table lists seven skills; I counted seven skill files.</p>

<h2>What I did not verify</h2>

<ul>
  <li>I did not install or run any of the five. No time figure in this edition is mine; the 90 seconds for 900 frames is the line-art author's.</li>
  <li>Whether the free Resolve 21.1 runs Python from the Scripts menu or the console. The only source I found is one user's report, quoted in another project's README.</li>
  <li>Whether the AutoSubs author means the Resolve skill for outside use. It sits in the project's own agent folder, with no separate README or version of its own.</li>
  <li>How the stickman Code Engine looks when Claude Code draws the assets. Every Code Engine demo in the README was made with Codex.</li>
  <li>Sketchy's pinned zip and its integrity check. I read the description and did not download the release.</li>
  <li>The Knap and Obsidian Headless command-line tools themselves. I read only the skills that call them.</li>
  <li>What the community says. A Hacker News search returned no story about any of the five, and Reddit refused the automated request, so none is cited.</li>
</ul>

<h2>The doubt that stayed</h2>

<p>Every skill here reads the rules of the program underneath at the moment it was written. When that program changes, who tells the skill? In the Resolve case, what I could find was a bug report on a different project, quoted in a README the AutoSubs skill never reads. I do not know a better place to watch than the issue trackers of the programs themselves, and I am not sure anyone watches those for a skill they installed months ago.</p>

<p><strong>Next week:</strong> edition 16, five more, read the same way.</p>
