---
id: "art-207"
title: "Who Made the Demo? Five Claude Skills, Read to the End"
description: "A film skill, a paper diorama kit, an explainer builder, a Wrapped video maker and a disk cleaner, each read for what produced the demo on its README."
pubDate: "2026-12-14"
toolVersion: "2026-12"
category: "AI"
tags:
  - "AI Tools"
  - "Workflow"
  - "Craft"
  - "Skills"
  - "5 Week Skills"
heroImage: "https://images.unsplash.com/photo-1655401435639-657b905179de?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwxNXx8YmFja3N0YWdlJTIwcHJvZHVjdGlvbiUyMGNyZXd8ZW58MXwwfHx8MTc5NzI0MzIwMHww&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "12 min read"
featured: true
---

<p>I left one skill out this week after reading it twice. <a href="https://github.com/maobao-ai/banana3-25d-parallax/blob/1d1703239fdd2c8043165a8511d57bc57abcf0e8/README_en.md" target="_blank" rel="noopener">banana3-25d-parallax</a> turns one flat image into a 60 fps parallax clip: it splits the picture into transparent layers and moves a camera through them. The render half is plain Python, OpenCV and FFmpeg. The layer split is done by an image model built into another agent, Google Antigravity, and the install paths and the usage line are written for that agent. The requirements add "or any compatible Agent Skills runner", and I could not tell from the page what does the split when the runner is Claude Code. A skill whose first step I cannot place on a reader's machine stays out.</p>

<p>It left me with the question I then put to the other five: who, or what, made the demo at the top of the page? The answers were an agent writing shaders, a game that shipped before the skill existed, an image model, the company that wrote the skill and, in one case, a drawing.</p>

<h2>How I checked</h2>

<p>This is a documentary review, not a hands-on test. I read each repository's own files on December 14, 2026: the README, the skill file, and the reference or source file named in each entry. Stars, forks, licence and last push come from GitHub in one snapshot that morning, between 10:09:25 and 10:09:40 UTC. Where a claim depends on one line, the link goes to that line at a fixed commit.</p>

<p>I did not install or run any of the five. Every number below is the author's unless I say I counted it.</p>

<h2>1. make-the-film</h2>

<p>A 57-line skill that tells a coding agent how to work when it makes a short film with picture and sound from one sentence, and leaves the look to the agent.</p>

<p><strong>Link.</strong> <a href="https://github.com/JamesDimachkie/make-the-film" target="_blank" rel="noopener">github.com/JamesDimachkie/make-the-film</a>, by JamesDimachkie. The README opens on excerpts from a 32-second film and links to the full cut with sound.</p>

<p><strong>What it does.</strong> It sets five steps and gives each one an end you can see. Say the film in two sentences, "this happens, so that happens", and get a first picture within minutes. Test the shot you trust least before building the rest. Get the whole film running end to end as a rough workprint, with its sound on the same clock as the picture. Look where films break: the first frame, the last, every join, the fastest motion, the small text. Then check the delivered file by measurement and by eye. The README recommends one extra line in your prompt: have the agent write its own renderer in low-level code such as NumPy or OpenGL, and encode with ffmpeg, with no 3D package and no video framework.</p>

<p><strong>Who it is for.</strong> The motion designer who needs a 15-second title sequence or a launch bumper, has no footage, and wants a first cut to react to.</p>

<p><strong>What it saves.</strong> It replaces the first day of blocking an animatic to find out whether the idea reads. If the job comes with a brand guide, look elsewhere: the skill hands subject, palette and pacing to the agent on purpose.</p>

<p><strong>Cost to install.</strong> One command, with Node.js, plus <code>ffmpeg</code> and <code>ffprobe</code> on the path.</p>

<pre><code>npx skills add JamesDimachkie/make-the-film</code></pre>

<p><strong>The catch.</strong> The banner's volumetric fur and ray-marched canyon are the kind of work the requirements tie to a GPU: <a href="https://github.com/JamesDimachkie/make-the-film/blob/04f6df4952349a4f6a3abfb4e542f7e1d3817f78/README.md?plain=1#L89" target="_blank" rel="noopener">a strong local or cloud NVIDIA GPU is recommended for best results</a>. The skill's own notes give the size of the gap: <a href="https://github.com/JamesDimachkie/make-the-film/blob/04f6df4952349a4f6a3abfb4e542f7e1d3817f78/skills/make-the-film/TOOLING.md?plain=1#L21" target="_blank" rel="noopener">one reference 1080p scene took 0.39 ms a frame on the GPU and 66 ms on the CPU renderer</a>, measured on headless Linux NVIDIA machines. On a laptop without one, the same notes tell the agent to pick lighter 2D, vector or pixel renderers. The alternative the README offers is a companion skill that rents a Google Colab GPU on your own Colab plan.</p>

<p>The second line is about the sound. <a href="https://github.com/JamesDimachkie/make-the-film/blob/04f6df4952349a4f6a3abfb4e542f7e1d3817f78/skills/make-the-film/TOOLING.md?plain=1#L37" target="_blank" rel="noopener">Most agents cannot play audio back to themselves</a>, so the skill has them measure levels and cue times and report balance and feel as unheard. The score arrives measured and never listened to. Listen before you send it anywhere.</p>

<p><strong>Verified.</strong> December 14, 2026, at commit <code>04f6df4</code>. 834 stars and 84 forks; Apache-2.0; created November 29, last pushed December 6. Read: the README, <code>SKILL.md</code>, <code>TOOLING.md</code>, the changelog and the example prompts. The README says the skill file is complete at 57 lines; I counted 57.</p>

<h2>2. papercraft</h2>

<p>A skill for building scenes, pages, games and short videos in one pop-up papercraft style: printed card pieces that fold up on hinges from a printed ground, seen through a tilt-shift lens.</p>

<p><strong>Link.</strong> <a href="https://github.com/xikhar/papercraft" target="_blank" rel="noopener">github.com/xikhar/papercraft</a>, by xikhar. The README has no pictures; the stills live in the skill's <code>assets/gallery</code> folder.</p>

<p><strong>What it does.</strong> It teaches a method and ships the plumbing for it: six JavaScript modules for paper sheets and cut outlines, hinged cards in three.js, paper motion, procedural paper sounds, a felt-piano score and weather. Your prompt and your references decide the world, and the agent designs and writes that world's pieces. Two templates give a fixed harness, one in three.js and one in Canvas 2D. A capture script renders stills and MP4 clips headless at standard sizes, from a 16:9 film to a 9:16 Reel, and a measuring script compares your frame's palette with a reference image.</p>

<p><strong>Who it is for.</strong> The art director who wants a client's landing page to open like a pop-up storybook, and an 8-second vertical of the same scene for social.</p>

<p><strong>What it saves.</strong> It replaces cutting, lighting and photographing a paper model, or building one in a 3D package. If the brief is a real paper set shot on a table, it saves nothing.</p>

<p><strong>Cost to install.</strong> One command. For video you also need what the skill file lists: Python 3 with numpy and Pillow, Playwright with Chrome, and ffmpeg.</p>

<pre><code>npx skills add xikhar/papercraft</code></pre>

<p><strong>The catch.</strong> None of the pictures in the repository is shown as the output of an agent using this skill. The gallery's own notes say where they come from. The five worlds are <a href="https://github.com/xikhar/papercraft/blob/30e9aaff8aa244e2237f3ea8921952dcd2e8cda8/skills/papercraft/references/gallery.md?plain=1#L6-L7" target="_blank" rel="noopener">stills from the shipped game the skill was distilled from</a>. The sixteen other frames, the reef, the station deck and the rainy city among them, <a href="https://github.com/xikhar/papercraft/blob/30e9aaff8aa244e2237f3ea8921952dcd2e8cda8/skills/papercraft/references/gallery.md?plain=1#L15-L17" target="_blank" rel="noopener">"are generated direction frames, not builds"</a>. They show where the style could go. The skill presents the game stills as the quality bar, and the game is where its numbers were measured.</p>

<p>One wording differs between two files. The README says each world comes <a href="https://github.com/xikhar/papercraft/blob/30e9aaff8aa244e2237f3ea8921952dcd2e8cda8/README.md?plain=1#L19-L20" target="_blank" rel="noopener">"with the prompt that made it"</a>. The gallery notes call it "a prompt that would ask for that world". The second wording suggests the prompts were written after the worlds.</p>

<p><strong>Verified.</strong> December 14, 2026, at commit <code>30e9aaf</code>. 4,613 stars and 444 forks; MIT; created November 21, last pushed November 28. Read: the README, the file tree, <code>references/gallery.md</code> and the frontmatter and image-generation section of <code>SKILL.md</code>. The README promises five worlds, sixteen more frames and six library modules; I counted eleven stills across five worlds, sixteen files in <code>gallery/range</code> and six files in <code>assets/lib</code>.</p>

<h2>3. Visualize</h2>

<p>A skill that turns a one-line question into a standalone HTML explainer: a stepped, narrated 3D cutaway for machines, or a diagram for systems, with the sources one click away.</p>

<p><strong>Link.</strong> <a href="https://github.com/Aaryan1524/Visualize" target="_blank" rel="noopener">github.com/Aaryan1524/Visualize</a>, by Aaryan1524. A <a href="https://aaryan1524.github.io/Visualize/" target="_blank" rel="noopener">public gallery</a> lets you open finished lessons in the browser.</p>

<p><strong>What it does.</strong> You ask how a jet engine works. The skill picks one of two engines, a 3D one for physical things or a 2D one for algorithms and protocols, and builds a small simulation model. The scene, the live readouts and a "Now You Try" challenge all read from that model. The page plays in five to seven steps with captions and optional voiceover, synthesized on your machine. A Tune panel changes a parameter and the model updates. An Evidence panel lists the current step's sources, assumptions and limits. The finished file works offline. Before delivery the skill runs headless Chrome checks and sends the page to two fresh-context AI verifiers, for at most two rounds of fixes.</p>

<p><strong>Who it is for.</strong> The producer of a branded explainer for an industrial client, who needs the engineer to approve how the machine works before anyone storyboards the film.</p>

<p><strong>What it saves.</strong> It replaces the technical animatic you would commission to get that approval. If the client signs off from a slide, nothing.</p>

<p><strong>Cost to install.</strong> One line, with Node.js 24 or newer and Chrome or Chromium. The repository is the skill folder, and GitHub's API lists it at 143,826 KB, about 140 MB. The voiceover model adds about 90 MB the first time you narrate.</p>

<pre><code>git clone https://github.com/Aaryan1524/Visualize.git ~/.claude/skills/visualize &amp;&amp; cd ~/.claude/skills/visualize &amp;&amp; npm install</code></pre>

<p><strong>The catch.</strong> The review that ships with the gallery lessons is the automated one. The project has a second gate, signatures from two registered human reviewers, and the reviewer guide says <a href="https://github.com/Aaryan1524/Visualize/blob/348342586224b5a15c4ab8c78052c844c3f8f9c6/trust/README.md?plain=1#L9" target="_blank" rel="noopener">"The registry ships empty"</a>. I opened it: the reviewers list has no entries. The eight review records in the catalog are all marked <code>independent</code>, the label the skill file tells the agent to write when it merges its two AI verifiers' verdicts. The README is plain about what any of this proves: a matching review records which file was checked, and <a href="https://github.com/Aaryan1524/Visualize/blob/348342586224b5a15c4ab8c78052c844c3f8f9c6/README.md?plain=1#L177" target="_blank" rel="noopener">"cannot guarantee accuracy or certify an expert opinion"</a>. The Evidence panel shows you where a claim came from. Whether the claim is right is still the engineer's call.</p>

<p>The cost receipt has a smaller gap. Each build is meant to end with a model, token, time and cost report, and the usage guide says <a href="https://github.com/Aaryan1524/Visualize/blob/348342586224b5a15c4ab8c78052c844c3f8f9c6/references/usage.md?plain=1#L15" target="_blank" rel="noopener">the tracker reads local Codex usage counters and prices at OpenAI API rates</a>. Other hosts have to pass their own events file, and missing counters must be reported as unavailable. In Claude Code, unless you supply that file, the cost line should read unavailable.</p>

<p><strong>Verified.</strong> December 14, 2026, at commit <code>3483425</code>. 1,969 stars and 226 forks; MIT; created November 11, last pushed December 14 at 05:26 UTC. Read: the README, <code>SKILL.md</code>, <code>trust/README.md</code>, <code>trust/reviewers.json</code>, <code>references/usage.md</code> and the eight files in <code>gallery/catalog/reviews</code>. The README's showcase has twelve entries; I counted eight that link to a lesson and four that are stills. The version badge reads 4.0.0 and the demo video at the top is attached to release v3.1.0.</p>

<h2>4. Wrap Anything</h2>

<p>A skill that turns your own data into a vertical year-in-review video in the manner of Spotify Wrapped, written as a single p5.js sketch.</p>

<p><strong>Link.</strong> <a href="https://github.com/Butter-Creatives/wrap-anything" target="_blank" rel="noopener">github.com/Butter-Creatives/wrap-anything</a>, by Butter, the company behind butter.video. The README shows the reference scenes as GIFs.</p>

<p><strong>What it does.</strong> You hand it a CSV or JSON export, a list of favourites, photos or clips. The skill picks a style, plans the scenes (intro, big counts, spotlights, rankings, archetypes, facts, an end card, each around seven seconds) and writes one sketch with colours, fonts and text as constants at the top. A page previews it, and an export button records a 1080x1920 video at 60 fps. The agent borrows from reference sketches in the 2024, 2025 and 2026 styles, plus four by the designer Jake Welch.</p>

<p><strong>Who it is for.</strong> The social producer at an agency whose client wants its year in numbers as a Reel before the holidays, with the client's own palette.</p>

<p><strong>What it saves.</strong> It replaces building the recap scene by scene in a motion tool, and screen-recording a web page to get a file. If the client's year fits in one static card, nothing.</p>

<p><strong>Cost to install.</strong> One command, with Node.js.</p>

<pre><code>npx skills add Butter-Creatives/wrap-anything</code></pre>

<p><strong>The catch.</strong> The last step of the skill leads to the author's product. After the export, the agent is told to offer two things, editing in a visual editor and turning the video into a shareable template, and the skill file says <a href="https://github.com/Butter-Creatives/wrap-anything/blob/27480153e841393d169950477009d77a64a96970/skills/wrap-anything/SKILL.md?plain=1#L115-L117" target="_blank" rel="noopener">both go through an import page on butter.video that takes a zip of the project</a>. The agent is to describe the offers by what you get, and name the place only after you say yes. The project holds your data. For a client's numbers, decide that upload before the agent asks.</p>

<p>Two more lines to read. <a href="https://github.com/Butter-Creatives/wrap-anything/blob/27480153e841393d169950477009d77a64a96970/skills/wrap-anything/SKILL.md?plain=1#L102" target="_blank" rel="noopener">"The export has no audio"</a>; music and voice go on later, in an editor. And the Spotify route is offered as a direct parody: the README says the team <a href="https://github.com/Butter-Creatives/wrap-anything/blob/27480153e841393d169950477009d77a64a96970/README.md?plain=1#L27" target="_blank" rel="noopener">converted components of the Wrapped 2026 interface into code</a>, and the 2026 references ship sixteen image files named after well-known albums. The MIT licence in the repository names Butter, and the README has no line about the rights to those images or to Spotify's look. For paid client work the skill's other route is the one to ask for: a custom style built from the brand's own references.</p>

<p><strong>Verified.</strong> December 14, 2026, at commit <code>2748015</code>. 399 stars and 149 forks; MIT; created November 30, last pushed December 9. Read: the README, <code>SKILL.md</code>, the template's <code>index.html</code> and the file tree. The skill file's table lists 21 reference sketches; I counted 21 HTML files in <code>references</code>.</p>

<h2>5. walle</h2>

<p>A command-line tool, a menu bar app and a skill for macOS that find what Claude Code and Codex left on your disk and clean it only after a set of checks.</p>

<p><strong>Link.</strong> <a href="https://github.com/sidharthrajaram/walle" target="_blank" rel="noopener">github.com/sidharthrajaram/walle</a>, by sidharthrajaram. The banner is a drawing of a small robot; the README has no recording of a real scan.</p>

<p><strong>What it does.</strong> It learns where your agents have worked from their own session records and looks only there: undo snapshots, half-written git packs, scratch clones in <code>/tmp</code>, old task worktrees, old Claude Code versions, identical big files. Before it touches anything it runs guards: the folder is provably agent output, nothing inside was written in the last 24 hours, no process has a file open in it, it is not on your protect list, and no checkout inside has uncommitted or unpushed work. <code>walle review</code> goes through the list one item at a time. The menu bar app checks every 10 minutes, and its source says in a comment that it <a href="https://github.com/sidharthrajaram/walle/blob/abdfee2314d10356346c392ce4591825e8a2e9a0/Sources/WalleBar/WalleBar.swift#L7" target="_blank" rel="noopener">"never cleans on its own"</a>. You can tell it what to keep in plain words, and it remembers.</p>

<p><strong>Who it is for.</strong> The editor or motion designer who renders video from code with an agent on a laptop, and meets "No space left on device" in the middle of an export.</p>

<p><strong>What it saves.</strong> It replaces an afternoon with a disk usage tool, guessing which folders are safe. If an agent rarely runs on your machine, nothing.</p>

<p>If that laptop disk also takes your card offloads, the freed gigabytes are footage. For a 512 GB drive, <a href="https://axenworks.com/how-many-hours-of-video-can-512gb-hold/" target="_blank" rel="noopener">this page gives the hours by codec</a>.</p>

<p><strong>Cost to install.</strong> One command, on macOS 13 or newer. It installs the tool, the menu bar app and the skill, then asks two setup questions.</p>

<pre><code>curl -fsSL https://raw.githubusercontent.com/sidharthrajaram/walle/main/install.sh | bash</code></pre>

<p><strong>The catch.</strong> To this tool, your renders are agent output. One rule, part of the deep scan, lists <a href="https://github.com/sidharthrajaram/walle/blob/abdfee2314d10356346c392ce4591825e8a2e9a0/Sources/WalleCore/Rules.swift#L508-L511" target="_blank" rel="noopener">big folders inside agent workspaces untouched for N days</a>, and the defaults are <a href="https://github.com/sidharthrajaram/walle/blob/abdfee2314d10356346c392ce4591825e8a2e9a0/Sources/WalleCore/Directive.swift#L51-L54" target="_blank" rel="noopener">7 days and 1 GB</a>. A finished render folder from last week, sitting in the project where the agent worked, fits that description. The rule sits in the "judgment" tier and always asks. The yes is yours, though, and it is easy to give when the list is long. The README's own example is the fix: <code>walle note "keep everything in ~/Documents/renders"</code>. Write that note before the first scan.</p>

<p>The second line is in the installer. By default it <a href="https://github.com/sidharthrajaram/walle/blob/abdfee2314d10356346c392ce4591825e8a2e9a0/install.sh#L62-L67" target="_blank" rel="noopener">downloads a prebuilt binary from the latest release</a> and <a href="https://github.com/sidharthrajaram/walle/blob/abdfee2314d10356346c392ce4591825e8a2e9a0/install.sh#L109" target="_blank" rel="noopener">removes the macOS quarantine flag from the app</a>. The program you run is then a build you did not make. The <code>--source</code> option builds from the code you can read, with Xcode's command line tools.</p>

<p><strong>Verified.</strong> December 14, 2026, at commit <code>abdfee2</code>. 637 stars and 57 forks; MIT; created December 1, last pushed December 12; latest release v0.1.6, published December 12. Read: the README, <code>skills/walle/SKILL.md</code>, <code>install.sh</code>, and the files <code>Directive.swift</code>, <code>Rules.swift</code>, <code>Setup.swift</code> and <code>WalleBar.swift</code>, plus the analyst prompt in <code>Analyst.swift</code>.</p>

<h2>What I did not verify</h2>

<ul>
  <li>I did not install or run any of the five. No time or speed figure in this edition is mine; the 0.39 ms and 66 ms a frame are the make-the-film author's.</li>
  <li>What machine rendered make-the-film's banner film. The README names the code it was written in and says nothing about the hardware.</li>
  <li>The tests behind make-the-film's design. The README cites 19 runs of one prompt and a blind comparison lost 5 times out of 6; the repository does not include that data.</li>
  <li>Which game the papercraft skill was distilled from. The files call it "the source game" and "a shipped three.js pop-up game" and do not name or link it.</li>
  <li>Whether any Visualize lesson is correct. I read the review records and opened none of the lessons' sources.</li>
  <li>The sixteen album-named images in Wrap Anything. I read the file names and did not open the files, so I cannot say what they show or who holds the rights.</li>
  <li>What the walle release binary contains. I read the source at one commit; I did not download the release or compare it with a build.</li>
  <li>What does the layer split in banana3-25d-parallax outside Antigravity. That is why it is not in the list.</li>
  <li>What the community says. I ran no Hacker News or Reddit search this week, so none is cited.</li>
</ul>

<h2>One line to keep</h2>

<p>A demo is a record of one run on its maker's machine. The skill file is where you find out what yours will be asked to do.</p>

<p><strong>Next week:</strong> edition 17, five more, read the same way.</p>
