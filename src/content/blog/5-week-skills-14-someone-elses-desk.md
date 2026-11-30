---
id: "art-204"
title: "Every Claude Skill Here Was Built on One Person's Desk"
description: "A code video engine, a reel editor, a sound designer, an animated icon kit and an HTML answer page, each read for the setup its author built it on."
pubDate: "2026-11-30"
toolVersion: "2026-11"
category: "AI"
tags:
  - "AI Tools"
  - "Workflow"
  - "Craft"
  - "Skills"
  - "5 Week Skills"
heroImage: "https://images.unsplash.com/photo-1675635069927-cf0522ccdf6e?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwyMHx8ZmlsbSUyMHNldCUyMGNpbmVtYXRvZ3JhcGh5fGVufDF8MHx8fDE3OTYwMzM2NTl8MA&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "13 min read"
featured: true
---

<p>Eight times fewer tokens. That is the headline of the first skill this week, and I added it up before I believed it. The repository keeps the token count of every page in its benchmark: nine pages a model wrote by hand, at 4,893 tokens on average, and nine drafts written with the skill, at 612. Divide one by the other and you get 7.99. The number holds.</p>

<p>Then I read the benchmark's own notes. The bill for those same answers fell by 14 percent.</p>

<p>Both numbers are true. They measure different things on one setup: one model, one machine, one person's way of working. That turned out to be the thread for all five this week. Every skill here carries the desk it was built on, sometimes in a benchmark, sometimes in a line that saves your work to somebody else's photo library.</p>

<h2>How I checked</h2>

<p>This is a documentary review, not a hands-on test. I read each repository's own files on November 30, 2026: the README, the skill file, and the benchmark, licence or stability page named in each entry. Stars, forks, licence and last push come from GitHub in one snapshot that morning, between 10:13:43 and 10:13:46 UTC. Where a claim depends on one line, the link goes to that line at a fixed commit.</p>

<p>I did not install or run any of the five. Every number below is the author's unless I say I counted it.</p>

<h2>1. Answer me with HTML</h2>

<p>A skill that answers a hard question with one readable web page, with diagrams and tables, instead of a long block of text.</p>

<p><strong>Link.</strong> <a href="https://github.com/QingYunA/answer-me-with-html" target="_blank" rel="noopener">github.com/QingYunA/answer-me-with-html</a>, by QingYunA. The README has a 24-second demo and a side-by-side picture of the same question answered both ways.</p>

<p><strong>What it does.</strong> The agent writes a short Markdown draft. A command-line tool bundled inside the skill turns it into a single HTML file: it places the panels, draws flow charts, sequence diagrams and timelines, and applies one of three themes. The page has no outside links or web fonts, so it opens offline. A table component marks options with ticks and crosses, and an <code>ask</code> component lets you pick between options on the page and paste your choice back to the agent.</p>

<p><strong>Who it is for.</strong> The producer who has to explain to a client, in one screen, why delivery plan A beats plan B: two codecs, two schedules, one verdict at the bottom.</p>

<p><strong>What it saves.</strong> It replaces the slide you would build to explain a decision that is clear in your head and messy in an email. If you already answer clients with a short message and they read it, it saves nothing.</p>

<p><strong>Cost to install.</strong> One command, and Node 20 or newer. There is no separate <code>npm install</code>: the tool ships inside the skill.</p>

<pre><code>npx skills add QingYunA/answer-me-with-html</code></pre>

<p><strong>The catch.</strong> The eight-times figure is about what the model writes, and the README says so itself, further down: <a href="https://github.com/QingYunA/answer-me-with-html/blob/9efd67cc7cafd1117079a8fba2fbaedfd5377336/README.md?plain=1#L81" target="_blank" rel="noopener">"The bill drops less than the writing, about 15% here"</a>. The benchmark notes show why. With the skill, each answer read <a href="https://github.com/QingYunA/answer-me-with-html/blob/9efd67cc7cafd1117079a8fba2fbaedfd5377336/bench/README.md?plain=1#L57-L69" target="_blank" rel="noopener">95,456 cached tokens against 49,627 without it</a>, because the skill's own instructions travel with every turn. Output fell from $0.051 to $0.011; reading and cache writing went up; the total went from $0.093 to $0.081, which is the 14 percent. The speed gain is the honest headline: 12 seconds against 31, in their test, on Claude Sonnet 5.5.</p>

<p>The second thing to read is the mode the README recommends. Always-on mode is off by default, and turning it on means <a href="https://github.com/QingYunA/answer-me-with-html/blob/9efd67cc7cafd1117079a8fba2fbaedfd5377336/README.md?plain=1#L194-L196" target="_blank" rel="noopener">pasting a global rule into your agent's rules file</a>, such as <code>~/.claude/CLAUDE.md</code>. From then on every conclusion, summary or plan in every project comes with a page, and the pages pile up in a folder in your home directory until you clear them. A rule in that file applies to all your work, so read it before you paste it.</p>

<p><strong>Verified.</strong> November 30, 2026, at commit <code>9efd67c</code>. 6,730 stars and 463 forks; MIT, created October 2, last pushed November 30. Read: the README, <code>bench/README.md</code> and <code>bench/corpus/tokens.json</code>, and the settings section of <code>docs/reference.md</code>. I counted the token file myself: 18 entries, 9 of each kind, and the averages match the README to the token.</p>

<h2>2. motlab</h2>

<p>A video engine where every scene is a small web page drawn in code, with a skill that writes the scenes and a viewer where you leave notes on the frame itself.</p>

<p><strong>Link.</strong> <a href="https://github.com/staryone/motlab" target="_blank" rel="noopener">github.com/staryone/motlab</a>, by staryone. The README starts with a 19-second ad made with it and links a two-minute demo with sound.</p>

<p><strong>What it does.</strong> You give the agent a folder of references (logos, screenshots, footage, fonts, music, voice) and a direction. It writes each scene as a canvas page with one function that draws the frame at time <em>t</em>, then opens a viewer that plays the real pages with their audio, frame by frame. You click a frame, draw a box or a pencil stroke, type a note, and the agent reads all your notes from one file and works through them by number. Export goes to MP4 up to 4K, or to ProRes 4444 with alpha for laying over footage in an editor. No image or video generation model is involved.</p>

<p><strong>Who it is for.</strong> The motion designer who gets "move the logo two frames earlier" from a client and wants that note pinned to the frame where it belongs.</p>

<p><strong>What it saves.</strong> It replaces the round of screenshots with red circles that you send back and forth on every revision. If you work in After Effects and the client reviews in Frame.io, you already have this, and it saves you nothing.</p>

<p>The alpha export raises a practical question before the first render. ProRes 4444 files are large, and how large depends on resolution, frame rate and length. <a href="https://axenworks.com/prores-file-size-calculator/" target="_blank" rel="noopener">The ProRes file size calculator</a> answers it before you press Export.</p>

<p><strong>Cost to install.</strong> Two commands, and three things already on the machine: Node 24 or newer, Chrome or Chromium, and <code>ffmpeg</code> with <code>ffprobe</code>. Python and Blender are optional.</p>

<pre><code>npm install -g @motlab/cli
npx @motlab/cli setup</code></pre>

<p><strong>The catch.</strong> The feature that would sell it to an editor is the one still marked as unsettled. The README lists animation inside real footage: tracking, mattes that let a graphic pass behind an object, matching the shot's light and grain. The stability page puts exactly those parts, <a href="https://github.com/staryone/motlab/blob/c4a8e1b1df7701cbebca013584d827f79c4638c8/docs/stability.md?plain=1#L15-L21" target="_blank" rel="noopener"><code>motlab depth</code>, <code>motlab matte</code>, the camera and compositing libraries and the tracking file, under "Experimental"</a>: they work and are tested, and their options may change in any 1.x release. The same page says <a href="https://github.com/staryone/motlab/blob/c4a8e1b1df7701cbebca013584d827f79c4638c8/docs/stability.md?plain=1#L33" target="_blank" rel="noopener">the skills themselves can change in any release</a>. What stays fixed is the page contract, so a finished video keeps rendering.</p>

<p>Read the track record with the same care. The README says <a href="https://github.com/staryone/motlab/blob/c4a8e1b1df7701cbebca013584d827f79c4638c8/README.md?plain=1#L233" target="_blank" rel="noopener">the skill has made two real videos from start to finish</a>, both by the author, and that the engine is built and measured on one Windows laptop with an RTX 3060. The speed table comes from that laptop too, and the author is careful about it: the two rival tools <a href="https://github.com/staryone/motlab/blob/c4a8e1b1df7701cbebca013584d827f79c4638c8/README.md?plain=1#L133" target="_blank" rel="noopener">ran on the laptop's integrated graphics</a>, and the line gives motlab's own number on that same chip. The engine's first public version on npm is from November 16, and version 1.0.0 went up on November 29, the day before I read it.</p>

<p><strong>Verified.</strong> November 30, 2026, at commit <code>c4a8e1b</code>. 556 stars and 64 forks; GitHub reads the licence as Apache 2.0, and the repository offers MIT or Apache 2.0, your choice, with both files present. Created November 16, last pushed November 29. Read: the README and <code>docs/stability.md</code>, and the package version on npm.</p>

<h2>3. charles-claude-editing</h2>

<p>A skill that turns a raw talking-head take into a finished vertical reel: cuts, two-word captions, overlays, sound effects and music.</p>

<p><strong>Link.</strong> <a href="https://github.com/LemonFace0309/charles-skills/tree/7ac1656a11f2d726efa9f8b256d288d52729304f/skills/editing/charles-claude-editing" target="_blank" rel="noopener">charles-skills, the editing shelf</a>, by Charles, who makes reels on Instagram and gives away the skills behind them. The README's tables list 21 skills on four shelves; this entry is about one.</p>

<p><strong>What it does.</strong> It transcribes every stretch of sound in the take on its own, so repeated attempts at a line stay separate. It keeps the last clean take of each line, cuts only in the silence between phrases, and proves each join with a script before it shows you the cut. Captions are two or three words, kept under the chin and out of the platform's buttons, with exact pixel bands in a shared spec file. It also has rules most editors carry in their heads: a sound effect only when something visible causes it, and a 4K export whenever small text is on screen, because 1080 wide turns interface text soft on a phone.</p>

<p><strong>Who it is for.</strong> The editor who cuts a founder's or a teacher's talking-head videos every week and loses an hour per reel removing restarts and placing captions.</p>

<p><strong>What it saves.</strong> It replaces the first assembly: finding the clean takes and closing the gaps. That is the part of a talking-head edit that has no taste in it, and on a ten-take recording it is most of the clock. I did not time it.</p>

<p>The export spec is concrete too: H.264 at 2160 by 3840, <a href="https://github.com/LemonFace0309/charles-skills/blob/7ac1656a11f2d726efa9f8b256d288d52729304f/skills/editing/charles-claude-editing/SKILL.md?plain=1#L231" target="_blank" rel="noopener">CRF 16, about 25 Mbps, with AAC audio at 256k</a>, and the reason is written next to it: less than that smears fine text and grain.</p>

<p><strong>Cost to install.</strong> One command for the skill. Then <code>ffmpeg</code> and <code>ffprobe</code>, Python 3 with numpy, scipy and Pillow, and <code>uv</code> to run the local transcriber.</p>

<pre><code>npx skills add LemonFace0309/charles-skills --skill charles-claude-editing</code></pre>

<p><strong>The catch.</strong> The skill is written in the first person, for one person's phone and one person's Mac. Its description says it edits <a href="https://github.com/LemonFace0309/charles-skills/blob/7ac1656a11f2d726efa9f8b256d288d52729304f/skills/editing/charles-claude-editing/SKILL.md?plain=1#L3-L4" target="_blank" rel="noopener">"Charles' raw talking-head footage"</a>, and on a Mac its last instruction is to <a href="https://github.com/LemonFace0309/charles-skills/blob/7ac1656a11f2d726efa9f8b256d288d52729304f/skills/editing/charles-claude-editing/SKILL.md?plain=1#L233" target="_blank" rel="noopener">save every finished reel to "my Apple Photos" and replace an old version rather than leaving both</a>. Run it unchanged and that is your photo library. The skill's own README is upfront about it: <a href="https://github.com/LemonFace0309/charles-skills/blob/7ac1656a11f2d726efa9f8b256d288d52729304f/skills/editing/charles-claude-editing/README.md?plain=1#L27-L30" target="_blank" rel="noopener">it is written for the author's own workflow</a>, so change the music and sound effect paths and the Photos step before you use it. The same goes for the line that fixes a misspoken word with <a href="https://github.com/LemonFace0309/charles-skills/blob/7ac1656a11f2d726efa9f8b256d288d52729304f/skills/editing/charles-claude-editing/SKILL.md?plain=1#L221" target="_blank" rel="noopener">"a clone of my voice"</a>: on a client's video, only the client can approve that clone.</p>

<p>One more detail concerns the whole shelf. If you install all of its skills at once, the README says everything is MIT <a href="https://github.com/LemonFace0309/charles-skills/blob/7ac1656a11f2d726efa9f8b256d288d52729304f/README.md?plain=1#L157" target="_blank" rel="noopener">except <code>charles-unslop</code>, which is CC BY 4.0</a> and asks for credit.</p>

<p><strong>Verified.</strong> November 30, 2026, at commit <code>7ac1656</code>. 352 stars and 26 forks for the whole repository; MIT with the one exception above. Created November 7, last pushed November 30. Read: the repository README, the skill's README and <code>SKILL.md</code>, and <code>reel-spec.json</code>. I counted 9 helper scripts in the skill's folder.</p>

<h2>4. sfx-skill</h2>

<p>A skill that designs sound effects the way a sound designer would, from editable layers of synthesis and public-domain field recordings, instead of generating them with an audio model.</p>

<p><strong>Link.</strong> <a href="https://github.com/owoevan-dev/sfx-skill" target="_blank" rel="noopener">github.com/owoevan-dev/sfx-skill</a>, by owoevan-dev. A 40-second scene and six example sounds are playable from the README.</p>

<p><strong>What it does.</strong> Each sound is a readable entry in a project file: an attack, a body, a low weight, a tail, each with its own envelope, pitch and filter. The skill renders it, brings the whole set to one loudness, builds loops that join cleanly and exports 48 kHz 24-bit WAV files. Because the agent cannot hear, the skill measures each file for it (clicks, cut endings, brightness, length) and gives you a single-file audition page where you mark each sound keep, change or drop. It was written for games, with exports for Godot, Unity, Unreal, Roblox and the web.</p>

<p><strong>Who it is for.</strong> The motion designer who needs a set of interface clicks, whooshes and a short ambience loop for an explainer, all at one level, with a licence they can name to the client.</p>

<p><strong>What it saves.</strong> It replaces an evening in a sound library hunting for twelve clicks that match. If you already own a paid foley library you trust, the README itself says the best of those are still ahead up close.</p>

<p><strong>Cost to install.</strong> Two steps: the skill, then its Python requirements (Python 3.10 or newer with NumPy). <code>ffmpeg</code> is optional, for MP3, Ogg and FLAC.</p>

<pre><code>npx skills add owoevan-dev/sfx-skill
python -m pip install -r skills/sound-effects/requirements.txt</code></pre>

<p>The second command runs from the repository's folder; the skill's <code>doctor</code> command prints the exact one for your install.</p>

<p><strong>The catch.</strong> The examples you hear on the README were chosen by a person. The README says it plainly: <a href="https://github.com/owoevan-dev/sfx-skill/blob/56d2136d2f794402feefa82786bc94a0e02bf73f/README.md?plain=1#L30" target="_blank" rel="noopener">"These are polished examples, not first attempts: a person chose between versions by ear and sent one sound back"</a>, and the scene was mixed with a separate script. Expect a first pass that needs your ears, which the limits section repeats: <a href="https://github.com/owoevan-dev/sfx-skill/blob/56d2136d2f794402feefa82786bc94a0e02bf73f/README.md?plain=1#L202" target="_blank" rel="noopener">the agent cannot listen</a>.</p>

<p>The recordings that make doors, footsteps and metal believable are a separate download, and the agent asks before it starts: <a href="https://github.com/owoevan-dev/sfx-skill/blob/56d2136d2f794402feefa82786bc94a0e02bf73f/README.md?plain=1#L67" target="_blank" rel="noopener">2.9 GB to fetch, and about 7.2 GB on disk</a> until you delete the archives. Synthesis alone covers interface and retro sounds; on a laptop with little free space, say no to the download until you need a door.</p>

<p><strong>Verified.</strong> November 30, 2026, at commit <code>56d2136</code>. 65 stars and 7 forks; MIT for the code, CC0 for the example sounds. Created November 22, last pushed November 29. Read: the README, the recipe references and the six recipe modules. The README promises forty-three recipes; I counted the registrations in those six files, 12, 8, 7, 7, 5 and 4, and they add up to 43.</p>

<h2>5. Kubai Icons</h2>

<p>A skill that draws animated interface icons in one consistent hand, with a self-check that compares each new icon against the ones already in the set.</p>

<p><strong>Link.</strong> <a href="https://github.com/kubai087/kubai-icons" target="_blank" rel="noopener">github.com/kubai087/kubai-icons</a>, by Kubai087. The icon site lets you browse and recolour the whole library before you install anything.</p>

<p><strong>What it does.</strong> You describe a product and the agent writes one line per feature: an everyday object and what it does on hover, such as "a folder opens" or "a lock springs open". It draws each icon after the closest existing one, then runs a headless self-check at rest, on hover and at every moment between, at two sizes and in every palette, and repeats until the checklist passes. Three styles: layered with shadows, two-tone solid, and line.</p>

<p><strong>Who it is for.</strong> The motion designer building a product explainer who needs twelve icons that animate the same way, and a client who will ask for a thirteenth next month.</p>

<p><strong>What it saves.</strong> It replaces drawing a matching icon set by hand and animating each hover in After Effects. If your client already has a design system with icons, the free icon packages are enough.</p>

<p><strong>Cost to install.</strong> One command, a clone into your skills folder. The README also recommends a model: it was <a href="https://github.com/kubai087/kubai-icons/blob/68d65eb55da068353b5fa0f546a37fdfb291c7d5/README.md?plain=1#L46" target="_blank" rel="noopener">developed and blind-tested with Claude Opus 5.5</a>, because the skill looks at its own screenshots for several rounds. Budget for it.</p>

<pre><code>git clone https://github.com/kubai087/kubai-icons.git ~/.claude/skills/kubai-icons</code></pre>

<p><strong>The catch.</strong> One clone, three licences. The README's opening table says the icon library is <a href="https://github.com/kubai087/kubai-icons/blob/68d65eb55da068353b5fa0f546a37fdfb291c7d5/README.md?plain=1#L28" target="_blank" rel="noopener">"MIT licensed"</a>, and that is true of the icons and the four packages. The skill itself is under its own licence, which <a href="https://github.com/kubai087/kubai-icons/blob/68d65eb55da068353b5fa0f546a37fdfb291c7d5/LICENSE?plain=1#L10" target="_blank" rel="noopener">calls itself source-available, not open source</a>, and the website code in the same folder is <a href="https://github.com/kubai087/kubai-icons/blob/68d65eb55da068353b5fa0f546a37fdfb291c7d5/README.md?plain=1#L316-L322" target="_blank" rel="noopener">all rights reserved</a>. The licence is generous where a designer needs it: the icons you draw are yours, for commercial work, with no credit. Where a studio might trip is the rules. Adapt <code>SKILL.md</code> to your house style and you may use it inside your company, but you may not <a href="https://github.com/kubai087/kubai-icons/blob/68d65eb55da068353b5fa0f546a37fdfb291c7d5/LICENSE?plain=1#L54-L57" target="_blank" rel="noopener">distribute a modified version of the rules</a>. Hand your tuned copy to a freelancer outside the company and you are outside the licence.</p>

<p><strong>Verified.</strong> November 30, 2026, at commit <code>68d65eb</code>. 1,513 stars and 67 forks; GitHub cannot name the licence, which fits a custom one. Created November 3, last pushed November 30. Read: the README, <code>LICENSE</code> and <code>LICENSING.md</code>. The README says 802 two-tone and 1,438 line examples; I counted the files in those two folders and got 802 and 1,438.</p>

<h2>What I did not verify</h2>

<ul>
  <li>I did not install or run any of the five. No time figure in this edition is measured.</li>
  <li>The headline "4,800+ icons" for Kubai Icons. I counted 3,216 icon definition files across its three icon folders; the README's figure includes badged and slashed versions, and I did not count those.</li>
  <li>motlab's speed table. It is the author's measurement on the author's laptop. The repository ships the benchmark so you can run it again; I did not.</li>
  <li>The 6,718 public-domain recordings in the sfx-skill library. They live in a release download I did not fetch, so the number and the screening behind it are the author's.</li>
  <li>The answer-me-with-html cost split. I checked the token file against the README; the dollar figures come from the benchmark notes, and I did not rerun the nine answers.</li>
  <li>What the community says. The Hacker News search returned an error page this morning, and I found no discussion I could open for these five, so none is cited.</li>
</ul>

<h2>A rule for Monday</h2>

<p>Before you install any of these, search the skill's own files for "my", "I" and the author's name, and replace each one with your own paths, voice and library before the first run.</p>

<p><strong>Next week:</strong> edition 15, five more, read the same way.</p>
