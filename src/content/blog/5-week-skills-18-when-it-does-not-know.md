---
id: "art-219"
title: "What a Claude Skill Should Say When It Doesn't Know"
description: "A documentary maker, a room scanner, a sound designer, a cover maker and a year in review: five Claude skills, read for what each does with a gap."
pubDate: "2026-12-28"
toolVersion: "2026-12"
category: "AI"
tags:
  - "AI Tools"
  - "Workflow"
  - "Craft"
  - "Skills"
  - "5 Week Skills"
heroImage: "https://images.unsplash.com/photo-1737682170996-3eccc13a71ec?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwyfHxtb3RofGVufDF8MHx8fDE3OTg0NTI2NzV8MA&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "11 min read"
featured: true
---

<p>There is a logbook page with a moth held to it by tape. The team running Harvard's Mark II computer stuck it there in 1947, next to a handwritten line that gives the hour, 1545, and the place, relay 70, panel F.</p>

<p>The page is about as direct as evidence gets, and the year still came out wrong. The <a href="https://commons.wikimedia.org/wiki/File:First_Computer_Bug,_1947.jpg" target="_blank" rel="noopener">caption on the archive photograph</a> says the Navy museum that was keeping the log in 1988 had dated it 1945.</p>

<p>That page is the sample film in the first skill below. It also set the question I took to all five: when the material does not say, what does the skill do?</p>

<h2>How I checked</h2>

<p>This is a documentary review, not a hands-on test. I read each repository's own files on December 28, 2026: the README, the skill file, and the reference, script or sample named in each entry. Stars, forks, licence and last push come from one GitHub snapshot at 10:09:54 UTC. Where a claim depends on one line, the link goes to that line at a fixed commit.</p>

<p>I installed none of the skills and ran none of their scripts. I did open some of the sample files they ship, to count things and to measure one video's loudness, and I say so where I did. Every other number is the author's.</p>

<h2>1. true-story-video</h2>

<p>A skill that turns a primary source into a short documentary, with the record behind each claim kept beside the edit.</p>

<p><strong>Link.</strong> <a href="https://github.com/EH-bitcoin/true-story-video" target="_blank" rel="noopener">github.com/EH-bitcoin/true-story-video</a>, by EH-bitcoin. The finished films play on <a href="https://eh-bitcoin.github.io/true-story-video/" target="_blank" rel="noopener">the project page</a>, so you can judge the result before installing.</p>

<p><strong>What it does.</strong> It looks for a question that fits in a picture, then opens the original record before it builds the reveal. The treatment is a timed table: what the viewer sees, the exact line spoken, what they can now work out, and the source for it. By default you get two files, a finished MP4 and a ZIP another editor can open, with a clean picture, separate sound layers, subtitles, a shot list and the rights notes. A script checks the export for length, picture timing, audio and subtitle boundaries.</p>

<p><strong>Who it is for.</strong> The documentary editor or social producer who has one archive photo, one paper or one recording, and has to make a minute of film a stranger can check.</p>

<p><strong>What it saves.</strong> It replaces the source log and the handover folder you would assemble by hand at the end. If you already keep both while cutting, the gain is a second reader.</p>

<p><strong>Cost to install.</strong> One command. The checking scripts need Python 3.8 or newer and FFmpeg. The repository carries its films, and my shallow clone took 324 MB, so take the release ZIP if you only want the skill.</p>

<pre><code>npx skills add EH-bitcoin/true-story-video --skill true-story-video</code></pre>

<p><strong>The catch.</strong> It may hand you a smaller film than the one you asked for. When the rights or the original file are unresolved, the skill tells the agent to <a href="https://github.com/EH-bitcoin/true-story-video/blob/80d23ce60f2333afbfe858aa9a474c4d97ee22cb/skills/true-story-video/SKILL.md?plain=1#L21" target="_blank" rel="noopener">name a substitute "and the smaller claim it can support"</a>, then rewrite the spoken line to match. If a source or a tool is missing, it must <a href="https://github.com/EH-bitcoin/true-story-video/blob/80d23ce60f2333afbfe858aa9a474c4d97ee22cb/skills/true-story-video/SKILL.md?plain=1#L30" target="_blank" rel="noopener">"name the exact missing piece"</a> and mark the handoff as partial. Good behaviour, and worth telling a client before the first cut.</p>

<p>A passing report covers the file. The skill says the checker <a href="https://github.com/EH-bitcoin/true-story-video/blob/80d23ce60f2333afbfe858aa9a474c4d97ee22cb/skills/true-story-video/SKILL.md?plain=1#L24" target="_blank" rel="noopener">"leaves judgments about the story and picture to the reviewer"</a>. The three finished films in the README also <a href="https://github.com/EH-bitcoin/true-story-video/blob/80d23ce60f2333afbfe858aa9a474c4d97ee22cb/README.md?plain=1#L13" target="_blank" rel="noopener">have Mandarin narration</a> with optional English subtitles, so an English voice is something you will be judging for the first time yourself.</p>

<p><strong>Verified.</strong> Commit <code>80d23ce</code>. 202 stars and 13 forks; MIT; created December 8, last pushed December 11. Read: the README, <code>SKILL.md</code>, the edit-pack and audience guides, and the source notes for the logbook and the 1021 film. The README gives the logbook sample 288 frames and 12 seconds; <code>ffprobe</code> gave me the same. The MIT licence covers the code and the author's graphics; each film's images keep their own terms, listed per film.</p>

<h2>2. LiDAR to CAD</h2>

<p>A skill that takes a phone's LiDAR scan of a room, shows it as a private 3D page, and exports a Rhino, Blender or IFC model once you approve the layout.</p>

<p><strong>Link.</strong> <a href="https://github.com/Bochyn/LiDAR-to-CAD" target="_blank" rel="noopener">github.com/Bochyn/LiDAR-to-CAD</a>, by Mateusz Bochyński. An <a href="https://github.com/Bochyn/lidar-to-cad/releases/download/v1.1.0/room.html" target="_blank" rel="noopener">example room</a> opens in a browser with no scan and no install.</p>

<p><strong>What it does.</strong> You export a point cloud from a scanning app and give it to the agent with your photos and tape measurements. The agent proposes walls, lays them over the points and builds one HTML page that works offline. Then it asks for one missing thing at a time: a side view of a sill hidden by a desk, the distance between two bare walls. Items it cannot place stay listed as unverified. Final files wait for your confirmation.</p>

<p><strong>Who it is for.</strong> The production designer or location manager who gets twenty minutes in an apartment and later has to say whether the dolly fits through the door. <a href="/blog/5-week-skills-17-something-only-you-have/">Last week's blender-anything</a> rebuilds a place from ordinary phone video; this one starts from a depth sensor.</p>

<p><strong>What it saves.</strong> It replaces redrawing a floor plan from photos and a page of scribbled measurements. If your art department already surveys with a laser and draws in CAD, it saves little.</p>

<p><strong>Cost to install.</strong> No command. You paste the README's prompt, which points the agent at tag v1.1.0. The first view needs Python 3.10 or newer. The hardware is the real cost: the suggested app, Modelar, is free, and <a href="https://apps.apple.com/app/id1572844190" target="_blank" rel="noopener">its App Store page</a> asks for an iPhone Pro or iPad Pro with LiDAR.</p>

<p><strong>The catch.</strong> Full coverage does not mean the wall is where the model says. The README shows this with its own fictional room: <a href="https://github.com/Bochyn/LiDAR-to-CAD/blob/148c3ade03ac643c011c4568a44bcd7b8378683f/README.md?plain=1#L45" target="_blank" rel="noopener">the east wall has 100% coverage</a>, and half of its patches sit more than 10 mm from the model. I opened the sample page's data and found the same figures, 77 of 154 patches over the limit and a worst patch of 19.8 mm.</p>

<p>The skill file draws the line in one sentence: <a href="https://github.com/Bochyn/LiDAR-to-CAD/blob/148c3ade03ac643c011c4568a44bcd7b8378683f/SKILL.md?plain=1#L50" target="_blank" rel="noopener">"Never infer site accuracy from agreement with the same scan."</a> A scan can agree with itself and be wrong about the room. So the README tells you to <a href="https://github.com/Bochyn/LiDAR-to-CAD/blob/148c3ade03ac643c011c4568a44bcd7b8378683f/README.md?plain=1#L41" target="_blank" rel="noopener">check critical dimensions on site with a tape or laser</a> before ordering or cutting anything. Measure the door you care about while you are standing in it. The page also embeds the scan and your photos, so treat it like a set of keys to the location.</p>

<p><strong>Verified.</strong> Commit <code>148c3ad</code>. 145 stars and 12 forks; MIT; created December 13, last pushed December 16. Read: the README, <code>SKILL.md</code>, the capture, export and Modelar guides, part of the quality guide, and the data inside <code>docs/review.html</code>.</p>

<h2>3. Resolui</h2>

<p>A skill that writes a sound track for a silent motion or interface video, with every sound generated by code.</p>

<p><strong>Link.</strong> <a href="https://github.com/Aymendjmax/Resol-ui-motion-sound-skill" target="_blank" rel="noopener">github.com/Aymendjmax/Resol-ui-motion-sound-skill</a>, by Aymendjmax. The repository has the same 17-second ad <a href="https://github.com/Aymendjmax/Resol-ui-motion-sound-skill/blob/1464400a7a524bd24849c04c27a29fd51671d7ee/examples/clyro/source_silent.mp4" target="_blank" rel="noopener">without sound</a> and <a href="https://github.com/Aymendjmax/Resol-ui-motion-sound-skill/blob/1464400a7a524bd24849c04c27a29fd51671d7ee/examples/clyro/result_v2_with_sound.mp4" target="_blank" rel="noopener">with it</a>.</p>

<p><strong>What it does.</strong> It asks what the sound should feel like, as an object: glass, wood, water, a well-made gear. A script finds the moments of strongest movement, the agent looks at the frames around them, and the result is an event sheet, a list of which sound plays at which second and how loud. Five palettes decide the character. Then it renders, sets the loudness, checks timing against the picture and joins the audio to the video without re-encoding the image.</p>

<p><strong>Who it is for.</strong> The motion designer who delivers a logo sting or an app demo on Friday and has no sound designer booked.</p>

<p><strong>What it saves.</strong> It replaces hunting a library for clicks and whooshes and nudging each one to the frame. On a job with a sound designer, it gives them a timed map to argue with.</p>

<p><strong>Cost to install.</strong> Three commands, with Python 3.9 or newer and <code>ffmpeg</code>. Create <code>~/.claude/skills</code> first if you do not have it.</p>

<pre><code>git clone https://github.com/Aymendjmax/Resol-ui-motion-sound-skill
cd Resol-ui-motion-sound-skill &amp;&amp; pip install -r resolui/requirements.txt
cp -r resolui ~/.claude/skills/resolui-motion-sound</code></pre>

<p><strong>The catch.</strong> The agent never hears the track. The skill file is direct about it: <a href="https://github.com/Aymendjmax/Resol-ui-motion-sound-skill/blob/1464400a7a524bd24849c04c27a29fd51671d7ee/resolui/SKILL.md?plain=1#L234" target="_blank" rel="noopener">"Do not claim you 'listened'."</a> What it has is loudness, frequency balance and timing offsets, and the craft guide splits the work accordingly: <a href="https://github.com/Aymendjmax/Resol-ui-motion-sound-skill/blob/1464400a7a524bd24849c04c27a29fd51671d7ee/resolui/references/craft.md?plain=1#L60" target="_blank" rel="noopener">"you measure, they listen"</a>. A clean report can sit on top of a sound that annoys everyone by the third play. Play it three times, on a phone, before you send it.</p>

<p>It also <a href="https://github.com/Aymendjmax/Resol-ui-motion-sound-skill/blob/1464400a7a524bd24849c04c27a29fd51671d7ee/resolui/SKILL.md?plain=1#L215" target="_blank" rel="noopener">replaces any audio already in the file</a>. The instructions tell the agent to warn you, and to ask for a clean voice track if there is a voice-over. Keep your original.</p>

<p><strong>Verified.</strong> Commit <code>1464400</code>. 55 stars and 1 fork; MIT; created December 20, last pushed December 24. Read: the README, <code>SKILL.md</code>, <code>craft.md</code>, the changelog, the write-up of the example and part of <code>verify.py</code>. I counted 110 events in the example's sheet, as the README says. It gives the result as -16.5 LUFS; <code>ffmpeg</code> measured -16.4 on the published MP4.</p>

<h2>4. collage-cover-design</h2>

<p>A skill that reads an article and makes a collage cover for it from museum and archive images, with no image model involved.</p>

<p><strong>Link.</strong> <a href="https://github.com/ChefZihengChen/collage-cover-design" target="_blank" rel="noopener">github.com/ChefZihengChen/collage-cover-design</a>, by Ziheng Chen. Nine covers are in the README, and <a href="https://chefzihengchen.github.io/collage-cover-design/" target="_blank" rel="noopener">a full report page</a> shows a run from text to final image.</p>

<p><strong>What it does.</strong> The agent finds the relation your text is about and lists two to four layouts that could show it. The program draws one, giving better odds to the layouts chosen less often. It searches the Met, the Art Institute of Chicago, Cleveland, Wikimedia Commons and Openverse, builds one picture, looks at it and revises at most twice. You get a 2400 by 2400 master, six platform sizes and a credits file. A poster mode adds a headline in real type.</p>

<p><strong>Who it is for.</strong> The producer who runs the company newsletter or blog and needs a header that is neither a stock handshake nor a generated face.</p>

<p><strong>What it saves.</strong> It replaces searching open collections, checking each licence and cutting six sizes. The README gives three to eight minutes for a run without text. If you need the covers to match each other, it recommends a template instead.</p>

<p><strong>Cost to install.</strong> One command, with Node 22.20 or newer, Python 3.10 or newer and three Python libraries. Poster mode also needs Chrome. The agent's instructions are in Chinese; the README says it answers in English when your text is English.</p>

<pre><code>npx skills add ChefZihengChen/collage-cover-design</code></pre>

<p><strong>The catch.</strong> On licences, not knowing means no. The function that sorts them returns nothing for <a href="https://github.com/ChefZihengChen/collage-cover-design/blob/3da827a5833bc6dace9bfc72f697a58102df4dc9/skills/collage-cover-design/scripts/collage/sources.py#L21" target="_blank" rel="noopener">"BY-SA, NC, ND, unknown"</a>, and the search drops those images. What passes can still carry a duty: <a href="https://github.com/ChefZihengChen/collage-cover-design/blob/3da827a5833bc6dace9bfc72f697a58102df4dc9/README.md?plain=1#L262" target="_blank" rel="noopener">CC BY items require credit wherever you publish the cover</a>, and the text to paste is in <code>CREDITS.md</code>. The same paragraph warns that aggregators such as Openverse relay the licence they were given. For a paid campaign, open the source page of each piece.</p>

<p>On taste, the author tried and reported the failure. A second agent was asked to pick the best picture by the author's own criteria, and it <a href="https://github.com/ChefZihengChen/collage-cover-design/blob/3da827a5833bc6dace9bfc72f697a58102df4dc9/README.md?plain=1#L189" target="_blank" rel="noopener">"picked the one I liked least"</a>. Since then the program <a href="https://github.com/ChefZihengChen/collage-cover-design/blob/3da827a5833bc6dace9bfc72f697a58102df4dc9/README.md?plain=1#L189" target="_blank" rel="noopener">"checks only what can be measured"</a>: resolution, sharpness, cropping and licence. Whether the cover is any good is left to you.</p>

<p><strong>Verified.</strong> Commit <code>3da827a</code>. 47 stars and 1 fork; MIT; created December 7, last pushed December 15. Read: the README, the opening of <code>SKILL.md</code>, the licence code in <code>sources.py</code> and part of the gallery credits. I counted 13 layouts in the composition file, the number the README gives.</p>

<h2>5. last-1-year</h2>

<p>A set of 17 small skills that build a review of your year from notes, calendars and logs you choose, and mark what those records cannot show.</p>

<p><strong>Link.</strong> <a href="https://github.com/Neeeophytee/last-1-year" target="_blank" rel="noopener">github.com/Neeeophytee/last-1-year</a>, by Neeeophytee. The README works through three invented notes, and there is <a href="https://github.com/Neeeophytee/last-1-year/blob/d18181779845d6f0b6374174c7292b6cd9db7b33/examples/obsidian/README.md" target="_blank" rel="noopener">a sample vault</a> with fictional entries.</p>

<p><strong>What it does.</strong> You pick the records and the dates. The main skill builds a month-by-month timeline with the gaps left visible, then looks for overlooked wins, unfinished projects, decisions and people who helped. Facts carry a short source label. The other skills do one job each: a time audit, a list of stalled projects, a check of which months your records cover at all. The default result is Markdown in the chat, saved only if you ask.</p>

<p><strong>Who it is for.</strong> The freelance director or editor who, in the last days of December, has a calendar full of shoot dates and no idea where the unpaid weeks went.</p>

<p><strong>What it saves.</strong> It replaces scrolling back through twelve months of calendar and trying to remember. If the evidence is missing, it is told to ask you for a small sample first.</p>

<p><strong>Cost to install.</strong> One command for the complete review.</p>

<pre><code>npx skills add Neeeophytee/last-1-year --skill last-1-year</code></pre>

<p><strong>The catch.</strong> Your calendar will not tell you how much you worked. The time-audit skill opens with the reason: <a href="https://github.com/Neeeophytee/last-1-year/blob/d18181779845d6f0b6374174c7292b6cd9db7b33/skills/time-audit/SKILL.md?plain=1#L8" target="_blank" rel="noopener">"A calendar records a plan."</a> It is told <a href="https://github.com/Neeeophytee/last-1-year/blob/d18181779845d6f0b6374174c7292b6cd9db7b33/skills/time-audit/SKILL.md?plain=1#L19" target="_blank" rel="noopener">never to add planned hours to logged hours</a>, so a producer who never logs time gets scheduled hours, labelled as scheduled. If you want a real answer in December 2027, start a log this week.</p>

<p>The other limit is privacy. The README says <a href="https://github.com/Neeeophytee/last-1-year/blob/d18181779845d6f0b6374174c7292b6cd9db7b33/README.md?plain=1#L78" target="_blank" rel="noopener">"A local skill file does not guarantee local processing"</a>, and that its instructions <a href="https://github.com/Neeeophytee/last-1-year/blob/d18181779845d6f0b6374174c7292b6cd9db7b33/README.md?plain=1#L78" target="_blank" rel="noopener">"cannot enforce access controls"</a>. A year of a freelancer's calendar holds client names and unannounced jobs. The README suggests starting with a few redacted excerpts. Do that.</p>

<p><strong>Verified.</strong> Commit <code>d181817</code>. 41 stars and 1 fork; MIT; created December 24, last pushed December 28 at 06:34 UTC. Read: the README, the main skill, the time-audit and coverage skills, and the practice cases. I counted 17 skill folders. The repository is four days old, and its evaluation page says the behaviour cases <a href="https://github.com/Neeeophytee/last-1-year/blob/d18181779845d6f0b6374174c7292b6cd9db7b33/evals/README.md?plain=1#L15" target="_blank" rel="noopener">need separate review</a>.</p>

<h2>What I did not verify</h2>

<ul>
  <li>Whether an agent obeys these instructions. "Mark gaps as unknown" is a sentence in a file; I did not watch any model follow it.</li>
  <li>How a real room scans. The figures for LiDAR to CAD come from a fictional sample, and I had no scan to compare.</li>
  <li>The Smithsonian record for the logbook. Its site refused my request, so the 1945 date rests on the Wikimedia Commons caption.</li>
  <li>The run times of collage-cover-design, and whether each gallery credit matches its source page.</li>
  <li>How Resolui sounds next to a sound designer's version of the same ad. I measured the file and did not compare it with anything.</li>
  <li>Community reports. Hacker News search returned no post about any of the five, and Reddit refused an automated request. Four of the five have fewer than 200 stars, so few people have tested them in public.</li>
</ul>

<p><strong>Next week:</strong> edition 19, the first of 2027.</p>
