---
id: "art-214"
title: "These Claude Skills Start With Something Only You Have"
description: "A phone-video-to-Blender rebuilder, a shot planner, a video teardown tool, a design skill and a deck builder, each read for the one input it needs from you."
pubDate: "2026-12-21"
toolVersion: "2026-12"
category: "AI"
tags:
  - "AI Tools"
  - "Workflow"
  - "Craft"
  - "Skills"
  - "5 Week Skills"
heroImage: "https://images.unsplash.com/photo-1771911654347-b1b506fa40f3?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHw2fHxjaW5lbWElMjBoYWxsJTIwZW1wdHl8ZW58MXwwfHx8MTc5Nzg0ODAxMXww&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "12 min read"
featured: true
---

<p>Five skills this week, and each one begins with something it cannot make up for you: a measurement, a decision, a permission, an account, a typeface.</p>

<p>I read each repository looking for that one input. The first skill needs a floor tile.</p>

<h2>How I checked</h2>

<p>This is a documentary review, not a hands-on test. I read each repository's own files on December 21, 2026: the README, the skill file, and the notice, script or reference file named in each entry. Stars, forks, licence and last push come from GitHub in one snapshot that morning, between 10:11:05 and 10:11:12 UTC. Where a claim depends on one line, the link goes to that line at a fixed commit.</p>

<p>Nothing below was installed or run by me. Every number is the author's unless I say I counted it. One of the five, Ref-to-PPTX, is written mostly in Chinese; where I quote it, the English is my translation.</p>

<h2>1. blender-anything</h2>

<p>A Claude Code plugin that rebuilds a real place in Blender from a phone video, in metres, and labels every object as measured, estimated or guessed.</p>

<p><strong>Link.</strong> <a href="https://github.com/TiElixir/blender-anything" target="_blank" rel="noopener">github.com/TiElixir/blender-anything</a>, by TiElixir. The README opens on four synced views of one camera move: the phone clip, the Blender render, the wireframe and a grey shaded model.</p>

<p><strong>What it does.</strong> The agent pulls frames from your clip, picks 20 to 40 sharp ones and marks where corners, screws and tile joints sit in each. A solver finds the camera positions and the surfaces that explain all the marks at once. A Python script then builds the scene, a second pass fits the phone's changing exposure and lens glow, and renders are laid beside the frames until they agree. You get a <code>.blend</code> with a camera that follows your phone's path, a comparison sheet and an evidence table. A robot vacuum's floor plan or a LiDAR scan can be handed over as a second opinion.</p>

<p><strong>Who it is for.</strong> The director or production designer who walked a location with a phone and wants to try camera positions in Blender before the shoot day. Also the artist who needs a CG element to sit in a real clip at the right size.</p>

<p><strong>What it saves.</strong> It replaces going back with a tape measure and modelling the room by hand. If you would never model the location, nothing.</p>

<p><strong>Cost to install.</strong> Two commands inside Claude Code, plus Blender 5, ffmpeg and Python 3.10 or newer on the machine.</p>

<pre><code>/plugin marketplace add TiElixir/blender-anything
/plugin install blender-anything@blender-anything</code></pre>

<p><strong>The catch.</strong> The size has to come from you. The input table lists one known size, a tile, a brick or a door, as "recommended", and says what happens without it: <a href="https://github.com/TiElixir/blender-anything/blob/08adc019ed17a0ffeb8946923c43ddd93b5dd330/README.md?plain=1#L72" target="_blank" rel="noopener">"Without it, sizes are only relative"</a>. The skill file tells the agent how the solver reports that case: <a href="https://github.com/TiElixir/blender-anything/blob/08adc019ed17a0ffeb8946923c43ddd93b5dd330/skills/blender-anything/SKILL.md?plain=1#L80" target="_blank" rel="noopener">"SCALE IS A GUESS"</a>. Measure one tile while you are still in the room, and say the number in the prompt.</p>

<p>Read the accuracy table with its caption. The 0.8 cm and 1.6 cm position errors come from two sample scenes that are made up, <a href="https://github.com/TiElixir/blender-anything/blob/08adc019ed17a0ffeb8946923c43ddd93b5dd330/README.md?plain=1#L163" target="_blank" rel="noopener">"clean test films where a script places the marks"</a>. On the real 33-second clip at the top of the page, the same paragraph reports 32 of 38 frames solved and room sizes within about 5 percent of a careful hand-tuned solve. That room also <a href="https://github.com/TiElixir/blender-anything/blob/08adc019ed17a0ffeb8946923c43ddd93b5dd330/README.md?plain=1#L171" target="_blank" rel="noopener">went through several rounds of corrections by hand</a>, and the README says a detailed room <a href="https://github.com/TiElixir/blender-anything/blob/08adc019ed17a0ffeb8946923c43ddd93b5dd330/README.md?plain=1#L174" target="_blank" rel="noopener">can take an hour or more</a>.</p>

<p>One more line for client locations. The scripts run on your computer, and the README adds that <a href="https://github.com/TiElixir/blender-anything/blob/08adc019ed17a0ffeb8946923c43ddd93b5dd330/README.md?plain=1#L43" target="_blank" rel="noopener">your agent does see the frames it looks at</a>, so its provider's privacy terms apply to them. A walk through someone's home or an unannounced set is footage to clear before it goes in.</p>

<p><strong>Verified.</strong> December 21, 2026, at commit <code>08adc01</code>. 1,724 stars and 129 forks; MIT; created December 16, last pushed December 21 at 02:13 UTC. Read: the README, <code>SKILL.md</code> and the file tree. The README says only Claude Code has been tried so far, with one Claude model. I found two Hacker News posts about the repository, from December 18 and 20, with 4 and 3 points.</p>

<h2>2. shot-director</h2>

<p>A skill that turns "make it cinematic" into a shot list where every camera move has a start, an end, a speed and a note on what must not change. It ships with a second skill, still-to-film, that builds shots from still images.</p>

<p><strong>Link.</strong> <a href="https://github.com/AustinZ21/cinematic-skills" target="_blank" rel="noopener">github.com/AustinZ21/cinematic-skills</a>, by AustinZ21. The README shows the cheat sheets as figures and one before-and-after prompt.</p>

<p><strong>What it does.</strong> It walks the agent through six steps: the brief and its three clocks (story time, screen time, rhythm), the structure, the shot list, the choice of moves, the written instructions and a review. The shot list is a table with a purpose, size, angle and lens, the subject's action, one main move, start and end frames, what holds still and the sound the cut lands on. The reference files name 22 camera moves with an example prompt each, and nine pairs that look alike on screen, such as pan against truck and zoom against dolly. It is written for any video model, for HyperFrames or Blender, or for a real crew. still-to-film is the build side: it upscales a still, estimates its depth and moves a virtual camera through it with parallax.</p>

<p><strong>Who it is for.</strong> The director prompting a video model, or briefing an animatic, whose "pan right" keeps panning until the clip ends.</p>

<p><strong>What it saves.</strong> It replaces writing your own camera vocabulary and review checklist for a team that prompts. If you already write shot lists with start and end frames, it gives you a table format and a second reader.</p>

<p><strong>Cost to install.</strong> One sentence pasted to your agent, or three commands by hand. shot-director is text only. still-to-film also needs Python 3.10 or newer, PyTorch, Transformers, OpenCV, FFmpeg and Node 18 or newer, with Blender and an NVIDIA GPU as options.</p>

<pre><code>Install the skills from https://github.com/AustinZ21/cinematic-skills</code></pre>

<p><strong>The catch.</strong> For shot-director, what you bring is the decision. The skill supplies the words; where the camera starts, where it stops and why the shot exists are still yours. Its review file says so in one sentence: <a href="https://github.com/AustinZ21/cinematic-skills/blob/0e5b3fe575740cd022d9ffdec7b7568684c885a5/skills/shot-director/references/review.md?plain=1#L22" target="_blank" rel="noopener">"A vocabulary buys precision, not a guaranteed first-try result."</a> Its house defaults, music-led pacing and no white flashes among them, <a href="https://github.com/AustinZ21/cinematic-skills/blob/0e5b3fe575740cd022d9ffdec7b7568684c885a5/skills/shot-director/SKILL.md?plain=1#L48" target="_blank" rel="noopener">come from one two-minute sci-fi short</a>, so state your own in the brief.</p>

<p>For still-to-film, what you bring is a licence check. The repository's notice file ends with this: <a href="https://github.com/AustinZ21/cinematic-skills/blob/0e5b3fe575740cd022d9ffdec7b7568684c885a5/NOTICE.md?plain=1#L46" target="_blank" rel="noopener">model weights downloaded at runtime carry their own licences, and "Depth Anything V2 Large in particular has a non-commercial license"</a>. The script that prepares every depth shot <a href="https://github.com/AustinZ21/cinematic-skills/blob/0e5b3fe575740cd022d9ffdec7b7568684c885a5/skills/still-to-film/scripts/prep_plate.py#L61" target="_blank" rel="noopener">loads that model by name</a>, and I found no argument in it to choose another. The warning lives in <code>NOTICE.md</code>; the word "commercial" does not appear in the still-to-film skill file. The MIT badge covers the repository's code. On a paid job, read that model card first.</p>

<p><strong>Verified.</strong> December 21, 2026, at commit <code>0e5b3fe</code>. 414 stars and 60 forks; MIT; created November 12, last pushed November 13. Read: the README, both skill files, <code>NOTICE.md</code>, the still-to-film roadmap, <code>review.md</code>, <code>moves.md</code> and <code>prep_plate.py</code>. I counted 22 numbered moves, twelve basic and ten advanced, and nine look-alike pairs. The notice credits the move vocabulary to a two-part guide by Adrian Punk, rewritten in English, and the roadmap calls still-to-film version 0.1.</p>

<h2>3. reav</h2>

<p>A skill that measures a video's cuts, pace, loudness and finish from a link or a file, then writes a recipe an agent can follow to make an original video with the same choices.</p>

<p><strong>Link.</strong> <a href="https://github.com/kunchenguid/reav" target="_blank" rel="noopener">github.com/kunchenguid/reav</a>, by kunchenguid. The README opens on a 40-second launch film, and <a href="https://github.com/kunchenguid/reav/blob/47d114553590e635e307c5e730adf52bfeeb77f6/docs/launch-film/README.md" target="_blank" rel="noopener">a separate page explains how it was made</a> and what was checked.</p>

<p><strong>What it does.</strong> It fetches the video and measures it before looking at any picture: shot count, average shot length, pace per section, cuts against beats and words, loudness. It turns a broad request into three to five questions, one per lens: edit, camera, colour, sound, type or writing. Every claim in the teardown cites timecoded frames and is tagged measured, seen, inferred or unknown. Ask for a recipe and each choice becomes a rule that can hold for another subject and length, such as cutting at least three times faster while building than while explaining. A script then checks those rules on the reference and on your own cut.</p>

<p><strong>Who it is for.</strong> The editor or creative handed a reference film and the brief "something like this", who wants the shot lengths and the cut points written down before the meeting.</p>

<p><strong>What it saves.</strong> It replaces logging the reference shot by shot with a timer. If you never log your references, nothing.</p>

<p><strong>Cost to install.</strong> One command, with Node.js 22 or newer, uv, and <code>ffmpeg</code> and <code>ffprobe</code> on the path.</p>

<pre><code>npx skills add kunchenguid/reav -g</code></pre>

<p><strong>The catch.</strong> You bring the video and the right to use it. For a link, the fetch script <a href="https://github.com/kunchenguid/reav/blob/47d114553590e635e307c5e730adf52bfeeb77f6/skills/reav/scripts/fetch.py#L3" target="_blank" rel="noopener">declares yt-dlp as its one dependency</a>, and the README asks you to respect platform terms and <a href="https://github.com/kunchenguid/reav/blob/47d114553590e635e307c5e730adf52bfeeb77f6/README.md?plain=1#L216-L219" target="_blank" rel="noopener">"use an authorized file when downloading is inappropriate"</a>. For a client's reference, ask for the file.</p>

<p>You also bring the ears and the verdict. The README says <a href="https://github.com/kunchenguid/reav/blob/47d114553590e635e307c5e730adf52bfeeb77f6/README.md?plain=1#L196-L202" target="_blank" rel="noopener">a pass covers only the measured rules and claims</a>, and the launch film's own page is blunt about the comparison numbers: they <a href="https://github.com/kunchenguid/reav/blob/47d114553590e635e307c5e730adf52bfeeb77f6/docs/launch-film/README.md?plain=1#L57" target="_blank" rel="noopener">"do not say the film is as good as its reference"</a>. The sound has its own limit. Analysis is local by default, and the README says that without the optional hosted step <a href="https://github.com/kunchenguid/reav/blob/47d114553590e635e307c5e730adf52bfeeb77f6/README.md?plain=1#L206-L212" target="_blank" rel="noopener">"the character of the sound stays unknown"</a>. That step sends the public YouTube link to Google Gemini, needs a key and may cost money.</p>

<p>One small line about the review page. The studio opens through a tool called <code>lavish-axi</code>, and the README warns that <a href="https://github.com/kunchenguid/reav/blob/47d114553590e635e307c5e730adf52bfeeb77f6/README.md?plain=1#L221-L223" target="_blank" rel="noopener">its default server may expose its folder to other devices on a tailnet</a>. That folder holds the frames and possibly the video.</p>

<p><strong>Verified.</strong> December 21, 2026, at commit <code>47d1145</code>. 382 stars and 35 forks; MIT; created December 12, last pushed December 17. Read: the README, <code>SKILL.md</code>, <code>fetch.py</code> and the launch film page. That page says the film's pictures are generated stills and its voice is synthetic.</p>

<h2>4. design-taste</h2>

<p>A skill that makes an agent design a page from real websites it has studied, with a curated gallery served to the agent over an MCP server.</p>

<p><strong>Link.</strong> <a href="https://github.com/ethanplusai/designtaste" target="_blank" rel="noopener">github.com/ethanplusai/designtaste</a>, by ethanplusai. The gallery is public at <a href="https://designtaste.wtf" target="_blank" rel="noopener">designtaste.wtf</a> and needs no account to browse.</p>

<p><strong>What it does.</strong> It starts from one question: what should a stranger understand from the first screen alone? The agent studies four to eight sites, takes techniques from at least three, and comes back with two or three directions and a moodboard before it builds. A script reads a reference site and writes down its fonts, type scale, colours by share of the page, buttons, radii and section list. A redesign mode builds three working previews and sets them beside your current page on desktop and phone. At the end it writes a <code>BRAND.md</code> so the next page stays consistent.</p>

<p><strong>Who it is for.</strong> The producer or director whose production company site or portfolio is due a redesign, and who can name the sites they admire.</p>

<p><strong>What it saves.</strong> It replaces collecting references by hand and measuring their type and spacing in the browser's inspector. If your site already has a design system, the skill is told to match that system and skip the moodboard.</p>

<p><strong>Cost to install.</strong> One command. The style script needs Node and Playwright, and the gallery tools need a token, described below.</p>

<pre><code>npx skills add ethanplusai/designtaste</code></pre>

<p><strong>The catch.</strong> The skill is free and so is browsing, and the part your agent reads sits behind an account. The first paragraph of the README calls it <a href="https://github.com/ethanplusai/designtaste/blob/8938908d9c365a6ed0301319986b61dc117fab0b/README.md?plain=1#L9" target="_blank" rel="noopener">"a members-only MCP server"</a>. You <a href="https://github.com/ethanplusai/designtaste/blob/8938908d9c365a6ed0301319986b61dc117fab0b/README.md?plain=1#L95" target="_blank" rel="noopener">sign in with GitHub to create a free token</a>, and the next paragraph sets the limits: <a href="https://github.com/ethanplusai/designtaste/blob/8938908d9c365a6ed0301319986b61dc117fab0b/README.md?plain=1#L101" target="_blank" rel="noopener">one token per account, expiring after 90 days, 60 messages a minute and 1,000 a day</a>. Without it, the skill file tells the agent to <a href="https://github.com/ethanplusai/designtaste/blob/8938908d9c365a6ed0301319986b61dc117fab0b/skills/design-taste/SKILL.md?plain=1#L27" target="_blank" rel="noopener">name the gap and work with the evidence available</a>.</p>

<p>The second thing you bring is the judgment about how close is too close. The README offers <a href="https://github.com/ethanplusai/designtaste/blob/8938908d9c365a6ed0301319986b61dc117fab0b/README.md?plain=1#L49" target="_blank" rel="noopener">"Make it look like linear.app"</a> as a request, and the skill file allows an exact match: <a href="https://github.com/ethanplusai/designtaste/blob/8938908d9c365a6ed0301319986b61dc117fab0b/skills/design-taste/SKILL.md?plain=1#L15" target="_blank" rel="noopener">"use its layout and visual system within the requested scope"</a>. The README says the skill never copies a site's logo, copy, photos or unlicensed fonts. The repository's content policy adds the line that matters for paid work: <a href="https://github.com/ethanplusai/designtaste/blob/8938908d9c365a6ed0301319986b61dc117fab0b/CONTENT_POLICY.md?plain=1#L3" target="_blank" rel="noopener">the MIT licence "does not grant permission to copy or commercially reuse the showcased work"</a>. Where a layout stops being a technique and becomes someone's site is your call, and the files do not make it for you.</p>

<p><strong>Verified.</strong> December 21, 2026, at commit <code>8938908</code>. 379 stars and 40 forks; MIT; created December 3, last pushed December 17. Read: the README, <code>SKILL.md</code>, <code>CONTENT_POLICY.md</code> and the catalog file. The README says "274+" sites in 8 categories; I counted 321 entries in <code>apps/gallery/sites.json</code>, in 8 categories.</p>

<h2>5. Ref-to-PPTX</h2>

<p>A skill that takes a deck, PDF or screenshot whose look you want, plus your own content, and builds an editable PowerPoint in that visual language, with an HTML preview first.</p>

<p><strong>Link.</strong> <a href="https://github.com/forguse/ref-to-pptx-skill" target="_blank" rel="noopener">github.com/forguse/ref-to-pptx-skill</a>, by forguse. The repository ships sample reference decks as PDFs with preview images, and an offline font sample book.</p>

<p><strong>What it does.</strong> You upload the reference and the material: an outline, a paper, a script. The skill studies the reference, plans each page, and tests single pages before it builds the rest. It renders an HTML preview and saves a screenshot per page, then exports through PPT Master, a separate open-source project, and compares the exported file with the preview for fonts, line breaks and image crops. It reads your wording to decide how strict to be: "in the style of this" lets it change layout and type, "must use this template" keeps the master and the fonts.</p>

<p><strong>Who it is for.</strong> The producer assembling a treatment or pitch deck who has one reference deck the client already liked, and needs a file the agency can still edit.</p>

<p><strong>What it saves.</strong> It replaces rebuilding the reference's grid and type sizes by hand in PowerPoint. If your deck lives in a fixed company template, the skill fills it and the design work it saves is small.</p>

<p><strong>Cost to install.</strong> Download the ZIP, put the folder in your agent's skills directory and run one setup command, with Python 3.12 or newer and Node.js 20 or newer. Setup fetches PPT Master and, if no browser is found, Chromium. The README is in Chinese and <a href="https://github.com/forguse/ref-to-pptx-skill/blob/490a1557efe116d19f27e7ef620ee2bb8d954139/README.md?plain=1#L3" target="_blank" rel="noopener">addressed to Codex and similar agents</a>; for other clients it says to import the whole folder in their own way, and gives no Claude Code line.</p>

<pre><code>python scripts/setup.py</code></pre>

<p><strong>The catch.</strong> Much of a deck's look is its type, and the type is what you bring. The dependency file records it in four words: <a href="https://github.com/forguse/ref-to-pptx-skill/blob/490a1557efe116d19f27e7ef620ee2bb8d954139/references/dependency-lock.json#L13" target="_blank" rel="noopener">fonts are "Not bundled; match the supplied reference"</a>. When a font you named is missing, the README says the skill <a href="https://github.com/forguse/ref-to-pptx-skill/blob/490a1557efe116d19f27e7ef620ee2bb8d954139/README.md?plain=1#L70" target="_blank" rel="noopener">points to the affected places and waits for you to supply it or approve a substitute</a>.</p>

<p>The font index helps you look and leaves the rights with you. It lists typefaces with a download source, a licence basis and a checksum, and then the README says <a href="https://github.com/forguse/ref-to-pptx-skill/blob/490a1557efe116d19f27e7ef620ee2bb8d954139/README.md?plain=1#L82" target="_blank" rel="noopener">a download channel does not prove a licence</a>, and that commercial display, embedding in a PPTX and forwarding font files each need their own check. The font notes close the point: <a href="https://github.com/forguse/ref-to-pptx-skill/blob/490a1557efe116d19f27e7ef620ee2bb8d954139/docs/font-sources.md?plain=1#L10" target="_blank" rel="noopener">the repository's MIT licence grants no right to any third-party font</a>. A deck you send to a client is a commercial display with fonts embedded or missing. Sort that before the export.</p>

<p><strong>Verified.</strong> December 21, 2026, at commit <code>490a155</code>. 967 stars and 123 forks; MIT; created November 28, last pushed December 14. Read: the README, <code>SKILL.md</code>, <code>docs/font-sources.md</code>, the dependency lock, the template credits and the two font tables. The README says the default table has 561 font families, 51 of them Chinese, and the extended one 671 and 71; I counted the family codes in both CSV files and got the same four numbers. The shipped sample references are research talks built on open-access papers, credited in <code>TEMPLATE-CREDITS.md</code>.</p>

<h2>What I did not verify</h2>

<ul>
  <li>Whether any of the five works as described. I read files; no skill ran on my machine, and no time or accuracy figure here is mine.</li>
  <li>blender-anything on real footage. The 5 percent figure for the real room is the author's, against the author's own hand-tuned solve.</li>
  <li>The licence of Depth Anything V2 Large itself. I report what the cinematic-skills notice says about it and did not open the model card.</li>
  <li>The guide that shot-director's vocabulary is adapted from. The notice links two posts on X; I did not read them or compare the texts.</li>
  <li>Which video reav's launch film was read from. Its page calls it a three-minute phone launch film and does not link it.</li>
  <li>The design-taste MCP server. I did not create a token or call it, so the limits are the README's.</li>
  <li>The licences of the 561 font families. I counted the rows and opened none of the licence links.</li>
  <li>Ref-to-PPTX in Claude Code. The README names Codex, and I found no statement that it was tried elsewhere.</li>
  <li>Reddit. The search refused an automated request, so nothing from there is cited. Hacker News returned posts only for blender-anything.</li>
</ul>

<h2>Before you install</h2>

<p>Write down the one thing the skill cannot produce: the tile's size, the end frame, the file you may use, the account, the font licence. If you cannot write it down, the install can wait.</p>

<p><strong>Next week:</strong> edition 18, five more, read the same way.</p>
