---
id: "art-223"
title: "Bloodshot AI: No Video Models, Just Pure Code"
description: "Bloodshot AI is a free film studio where Claude writes code and the code renders the film. What it runs on, the hours it takes, and a one shot brief to copy."
pubDate: "2026-12-31"
toolVersion: "2026-12"
category: "AI"
tags:
  - "Bloodshot"
  - "Claude"
  - "OpenCode"
  - "Animation"
  - "Open Source"
  - "3D"
heroImage: "https://images.unsplash.com/photo-1672787905105-71f8cde83233?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwxfHxjbGF5JTIwc2N1bHB0b3IlMjBoYW5kcyUyMGRhcmt8ZW58MXwwfHx8MTc5ODcxMjAyN3ww&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "7 min read"
---

<p>Bloodshot AI went public on December 25, 2026, and six days later its repository had about 8,000 stars. It is a free film studio with no video model inside. You ask an agent like Claude for a shot, the agent writes code, and the code draws every frame: the character, the light, the camera, the cut, the music.</p>

<p>The first long film I found made with it has 40 shots and runs 4 minutes and 50 seconds. The automatic check read all 6,960 frames and answered "CLEAN". One of the shots was completely black. The camera was inside the girl's head.</p>

<p>That is the whole review, if you are in a hurry. The machine can tell you that nothing is broken. It cannot tell you that nothing is there.</p>

<p>Scope first. I read the <a href="https://github.com/anomalyco/bloodshot" target="_blank" rel="noopener">Bloodshot repository</a>, its setup guide and agent instructions, and the <a href="https://alexop.dev/posts/bloodshot-animated-film-in-code/" target="_blank" rel="noopener">production notes of that film</a>, by developer Alexander Opalic, on December 31, 2026. I did not install it or render anything for this article.</p>

<h2>What is Bloodshot AI?</h2>

<p>It comes from Anomaly, the team behind the coding agent OpenCode, and it is written in Blood, a programming language the same team made. The project calls itself a code-first film studio. In one place it does the 3D modeling, the materials and light, physical simulation, motion graphics, editing and the sound mix.</p>

<p>The "AI" in the search is you bringing your own. Bloodshot ships with a skill, the folder of instructions that tells an agent how to use it. The agent writes. Bloodshot renders. If you never heard of that kind of folder, start with <a href="/blog/anthropic-agent-skills-open-standard-production-workflows/">what a Claude skill is and how to add one</a>.</p>

<p>The idea underneath is simple. You give the film a time, and it gives back one picture. Second 41.7 is always the same second 41.7. So when shot 12 is wrong, you render shot 12 again and the other 39 stay exactly as they were.</p>

<p>Anyone who has asked a video model to "keep everything and just fix the hand" knows what that is worth.</p>

<h2>Is Bloodshot free?</h2>

<p>The program is. It has an MIT license, which allows commercial use. The bill comes in other places.</p>

<table>
<thead>
<tr><th>What</th><th>Cost</th></tr>
</thead>
<tbody>
<tr><td>Bloodshot</td><td>Free, MIT license</td></tr>
<tr><td>The agent that writes the film</td><td>Whatever you already pay for Claude, Codex or another one</td></tr>
<tr><td>Rendering</td><td>Your own computer, for hours. Opalic reports that the 1080p version of his film takes hours on an M4 Pro</td></tr>
<tr><td>Voices</td><td>Separate. His came from Qwen3-TTS, running on his Mac</td></tr>
<tr><td>Stability</td><td>None promised. The project says it will change a lot, with no backward compatibility before version 1.0</td></tr>
</tbody>
</table>

<p>That last line matters more than the render time. A film you start in January may not compile in March. If you use it on anything with a client, freeze the version and keep the finished master, not only the code.</p>

<h2>What does it run on?</h2>

<ul>
<li><strong>Mac:</strong> Apple Silicon only. Building from source asks for macOS 15 or newer. This is the best supported route, with hardware ray tracing and the denoiser.</li>
<li><strong>Linux:</strong> 64 bit Intel or AMD. The setup page has a long list of packages to install first.</li>
<li><strong>Windows:</strong> experimental, built from source.</li>
<li><strong>Intel Mac:</strong> not on the list.</li>
</ul>

<p>On a supported Mac, the install is one line with Homebrew:</p>

<pre><code>brew install anomalyco/tap/bloodshot</code></pre>

<p>There are rough edges, and the team keeps them in the open. One <a href="https://github.com/anomalyco/bloodshot/issues/530" target="_blank" rel="noopener">issue still open today</a> describes the graphics processor restarting, now and then, while rendering the bundled ceramic cup at 4K on a Mac.</p>

<h2>Bloodshot or Seedance?</h2>

<p>They answer different questions, so I would not put them in the same fight.</p>

<table>
<thead>
<tr><th></th><th>Code, like Bloodshot</th><th>Video model, like Seedance</th></tr>
</thead>
<tbody>
<tr><td>Same request twice</td><td>Same picture, every time</td><td>A new take, every time</td></tr>
<tr><td>Fix one detail</td><td>Change a number, render that shot</td><td>Edit or generate again, and watch what else moved</td></tr>
<tr><td>Good at</td><td>Products, type, diagrams, simple characters, exact timing</td><td>Faces, skin, crowds, places, accidents</td></tr>
<tr><td>Weak at</td><td>People. Opalic says the hair looks like clay and the hands are simple</td><td>Exact text, exact numbers, doing the same thing again</td></tr>
<tr><td>You pay with</td><td>Time</td><td>Credits</td></tr>
</tbody>
</table>

<p>If your work is titles, charts and product versions, you may not need 3D at all. The comparison I would read first is <a href="/blog/hyperframes-vs-remotion-license-price-which-to-install/">HyperFrames vs Remotion</a>. They do less, and your browser already knows how to draw what they make.</p>

<h2>What the first film teaches</h2>

<p>Opalic's prompts are published with the typos in. He asked for a "pixel" look when he meant Pixar, and the agent drew him pixel art. He approved a story in one line and gave no shot list. The agent wrote about 2,000 lines of code and he got a film with three characters, four voices and its own music.</p>

<p>Then came the part nobody puts in the headline. The night scenes were so dark you could hardly see anyone. In one shot the girl stood exactly in front of the robot and hid him. An arm reaches for the other character and never touches. His own words on it are the best line in the post: "The code was valid. The film was bad."</p>

<p>I directed a stop motion manifesto for Forno de Minas with Estudio Fue. In stop motion nothing is in the frame unless a person put it there. Code has the same rule and the opposite discipline. Nobody's hands get tired, so nobody stops at frame 40 to ask if the shot is any good.</p>

<p>So put the question back in by hand. Before the render, not after.</p>

<h2>A one shot brief to copy</h2>

<p>Opalic's advice is to start with one character in one shot. I agree, and I would not let the agent render a single second before showing stills. Paste this and fill the lines.</p>

<pre><code>ONE SHOT, BLOODSHOT

Read the Bloodshot skill first. Use version ____ and do not update it.

THE SHOT
Length: ___ seconds, 24 fps, 1920x1080
Who or what is in frame:
What changes between the first and the last frame:
What the viewer must understand at the end:

CAMERA
Starts at:            Ends at:
One move only:
Nothing may stand between the camera and the subject.

LIGHT
Where the main light comes from:
I must be able to read the face / product on a phone, in daylight.

BEFORE YOU RENDER
1. Run the check. CLEAN is the minimum, not the approval.
2. Show me 5 small stills: first frame, last frame, and the three
   moments where something touches, turns or appears.
3. For each still, tell me in one line what a stranger would see.
4. Wait for my yes.

AFTER MY YES
Render a small version first. I watch it once with no sound.
Put every number I may change (speed, color, light, text)
at the top of the file, with a plain name.</code></pre>

<p>Line 3 is the one that catches the camera inside the head.</p>

<h2>Should you use it now?</h2>

<p>Play with it now, if you have an Apple Silicon Mac and a free night for the render. Learn how it thinks, because a film that lives as text is going to be useful for product versions, languages and corrections.</p>

<p>Do not sell it this month. The program is less than a week old in public and the language under it is described as pre-alpha. If a client needs an animated piece in January, the older roads are still there. I wrote about one of them in <a href="/blog/blender-mcp-claude-blockout-previs-director-workflow/">Claude working inside Blender</a>, and about the model behind most of these demos in <a href="/blog/claude-opus-5-6-video-animation-3d-price-what-changed/">what Opus 5.6 does with video</a>.</p>

<p>People will say this kills the animation studio. Look at what the first film needed: someone who had read Asimov, had a question stuck in his head, and noticed that a shot was black. The code did 6,960 frames. It did not notice.</p>

<section class="article-note note-sources">
<h2>Sources, read on December 31, 2026</h2>
<ul>
<li><a href="https://github.com/anomalyco/bloodshot" target="_blank" rel="noopener">Bloodshot repository</a>: description, install options, license, release dates and star count</li>
<li><a href="https://github.com/anomalyco/bloodshot/blob/main/docs/setup.md" target="_blank" rel="noopener">Bloodshot setup guide</a>: systems and requirements</li>
<li><a href="https://github.com/anomalyco/bloodshot/blob/main/skills/bloodshot/SKILL.md" target="_blank" rel="noopener">Bloodshot agent skill</a>: the check, stills before render</li>
<li><a href="https://alexop.dev/posts/bloodshot-animated-film-in-code/" target="_blank" rel="noopener">Alexander Opalic, "I Made an Animated Film with Bloodshot, and Everything Is Code"</a>, December 30, 2026: every figure about the film, and the pre-alpha note on Blood</li>
</ul>
</section>
