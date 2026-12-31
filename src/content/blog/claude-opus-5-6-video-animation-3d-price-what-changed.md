---
id: "art-216"
title: "Opus 5.6: Not a Video Model but a Renderer"
description: "Claude Opus 5.6 costs the same as 5.5 and now makes video by writing its own renderer. What Anthropic published, who gets it, and a brief you can copy."
pubDate: "2026-12-23"
updatedDate: "2026-12-31"
toolVersion: "2026-12"
category: "AI"
tags:
  - "Claude Opus 5.6"
  - "Claude"
  - "Anthropic"
  - "AI Video"
  - "3D"
  - "Pricing"
heroImage: "https://images.unsplash.com/photo-1620651575627-2d83969add21?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwyNHx8ZmlsbSUyMHNldCUyMGNpbmVtYXRvZ3JhcGh5fGVufDF8MHx8fDE3OTgwNzExODV8MA&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "7 min read"
---

<p>Claude Opus 5.6 came out on December 21, 2026, at the same price as Opus 5.5. Most of the coverage is about coding scores. The line that matters to anyone who makes moving images is further down the announcement: Anthropic says Opus 5.6 "is not an image or video model" and that it makes images and video anyway, "by writing software."</p>

<p>Scope first. I read <a href="https://www.anthropic.com/news/claude-opus-5-6" target="_blank" rel="noopener">Anthropic's announcement</a>, its <a href="https://claude.com/pricing" target="_blank" rel="noopener">pricing page</a> and the <a href="https://claude.com/resources/articles/claude-3d-builds" target="_blank" rel="noopener">3D Builds page</a> on December 23, 2026. Every number below is Anthropic's own. This is a reading of the documents, not a test, and nothing was generated for this article.</p>

<h2>What is new in Claude Opus 5.6?</h2>

<p>Anthropic describes it as more careful than 5.5, reading sources more deeply and checking its own work more, with the biggest jump in vision and spatial awareness. That second part is the news for film people. It is the skill behind 3D, layout, animation and anything that has to sit in space.</p>

<table>
<thead>
<tr><th>What</th><th>Opus 5.5</th><th>Opus 5.6</th></tr>
</thead>
<tbody>
<tr><td>API price per million tokens, input and output</td><td>$4 and $20</td><td>$4 and $20</td></tr>
<tr><td>Visual reasoning, BenchCAD 2.1 with tools</td><td>65.3%</td><td>91.4%</td></tr>
<tr><td>Agentic coding, FrontierCode 2.0</td><td>47.3%</td><td>57.6%</td></tr>
<tr><td>Agentic coding, Terminal-Bench 4.1</td><td>69.2%</td><td>73.0%</td></tr>
<tr><td>Jigsaw puzzle solved by mouse and keyboard, five runs</td><td>Finished none</td><td>Finished all five, in 13 to 17 minutes</td></tr>
<tr><td>Thinking on the API</td><td>Not covered in the post</td><td>Always on. A request that turns it off returns an error</td></tr>
</tbody>
</table>

<p>Is there a big difference between Opus 5.5 and 5.6? On the work this site cares about, yes, and it sits in one row: the CAD benchmark went from 65.3 to 91.4. The coding rows moved a few points. The spatial row moved 26.</p>

<p>Two things shipped next to it. Claude Sonnet 5.6 is now the default model on the free plan. And Claude 3D Builds is a new kind of artifact: you describe an object, Claude builds a 3D model, you pull it apart, run a stress test, and export files for a printer or another CAD program. It is in beta on Pro, Max and Ultra.</p>

<h2>Can Claude Opus 5.6 make video?</h2>

<p>Not the way Seedance or Kling do. It does not output pixels. It writes a program, and the program renders the frames. Anthropic showed three results made that way in prerelease testing, and a fourth made by operating 3D software by hand:</p>

<ul>
<li>One continuous zoom from a redwood forest down to the atoms in a needle, rendered from code, with a scale bar.</li>
<li>A 20 second commercial of syrup pouring over pancakes. Opus 5.6 wrote its own fluid simulator and its own light renderer first, and Anthropic says everything in the scene was made without external files.</li>
<li>A simulated slow motion reel: a water balloon bursting, milk splashing, a match flaring, popcorn popping.</li>
<li>A Golden Gate Bridge scene from dawn to night, built in Blender using only mouse and keyboard, no scripting.</li>
</ul>

<p>Read that list as a director and two limits show up before you open the app.</p>

<p>The first is whose list it is. Anthropic calls it "a small selection" from its own testing. There is no failure rate, no count of attempts for the video pieces, and no render time. The circuit board demo in the same post states that the video is the middle run of five. The video examples do not say that.</p>

<p>The second is what kind of image this route makes. Code renders what code can describe: geometry, light, fluids, type, charts, camera paths. Pancakes, yes. An actor holding a pause, no. For a face and a performance you still need a video model, with Claude writing the brief and the shot list around it. I wrote down how that side works in <a href="/blog/higgsfield-mcp-claude-setup-credits-director-rules/">the rules I use for Higgsfield inside Claude</a>.</p>

<p>What the code route gives you is the thing generation never did: the shot is a file. Change the pour speed, the label, the aspect ratio, and you render again instead of rolling the dice again. That is the same reason I build variations in code, which I explained in <a href="/blog/remotion-claude-code-video-variations-director-method/">the Remotion method</a>. If you are choosing the engine underneath, the license and price comparison is in <a href="/blog/hyperframes-vs-remotion-license-price-which-to-install/">HyperFrames vs Remotion</a>. A third engine appeared on December 25, free and built for agents: <a href="/blog/bloodshot-ai-code-film-studio-free-what-it-costs/">what Bloodshot does and what it costs in render time</a>.</p>

<h2>How do you get Claude Opus 5.6, and is it free?</h2>

<p>Opus 5.6 is not on the free plan. This is what the announcement and the pricing page say today:</p>

<table>
<thead>
<tr><th>Where</th><th>Price</th><th>What you get</th></tr>
</thead>
<tbody>
<tr><td>Free</td><td>$0</td><td>Sonnet 5.6 by default. No Opus 5.6</td></tr>
<tr><td>Pro</td><td>$20 a month, or $17 a month billed yearly</td><td>Opus 5.6, Claude Code, 3D Builds in beta</td></tr>
<tr><td>Max</td><td>$100 a month</td><td>Five times the Pro usage</td></tr>
<tr><td>Ultra</td><td>$200 a month</td><td>Ten times the Pro usage a week, no five hour limit</td></tr>
<tr><td>API</td><td>$4 in, $20 out per million tokens</td><td>Model name <code>claude-opus-5-6</code>. Also on AWS, Google Cloud and Microsoft Foundry</td></tr>
</tbody>
</table>

<p>One date to know. Anthropic raised usage limits, up to double, on eligible paid plans from December 21 until January 3, 2027 at 4 p.m. Pacific, for accounts created before the launch. If you were going to try a long render job, these are the two weeks to do it. One cost to know as well: the 3D Builds page says each design uses more of your limit than a typical chat.</p>

<h2>Opus 5.6 or GPT-6.3 Astra?</h2>

<p>On Anthropic's own table, Opus 5.6 is ahead of GPT-6.3 Astra on agentic coding (57.6% against 44.1% on FrontierCode 2.0, and 73.0% against 67.3% on Terminal-Bench 4.1) and about level on scientific research tasks (79.3% against 78.9%). Anthropic also says that at high effort Opus 5.6 matches Astra's best score on the Artificial Analysis index for about a third of the cost, and it labels that cost as its own estimate.</p>

<p>That is a vendor grading its own exam. The same table has a row where Opus 5.6 loses: on business workflows, Gemini 4 Neon scores 71.0% against 63.0%. For the Astra side of the story, read <a href="/blog/gpt-6-astra-benchmarks-creative-director-review/">what the Astra benchmarks do and do not measure</a>. None of these tables has a row for "made a shot a client approved."</p>

<h2>A brief to hand it</h2>

<p>The mistake with a model that can write a renderer is to type "make me a commercial." It will. It will make its commercial. Give it yours. Copy this and fill the lines:</p>

<pre><code>BRIEF FOR A CODE RENDERED SHOT

Deliverable: one shot, ___ seconds, ___ fps, ___ x ___ pixels.
Render it by writing code. No stock, no external files unless I attach them.

WHAT THE SHOT IS FOR
One sentence. What should the viewer feel or understand at the last frame?

WHAT IS IN FRAME
Subject:
Surface and background:
What moves, and what must stay still:

CAMERA
Start position, end position, lens feel (wide, normal, long):
One move only. Name it:

LIGHT
Where the key comes from. Hard or soft. Time of day:

WHAT I WILL JUDGE
1.
2.
3.

BEFORE YOU RENDER THE FULL SHOT
- Show me three still frames first: start, middle, end.
- Tell me what you could not do and what you approximated.
- Keep every number I might change (speed, color, duration, text)
  as a named setting at the top of the file.</code></pre>

<p>The last block is where the money is. Three stills before the render is a storyboard check. Named settings at the top is what turns a lucky result into a shot you can revise on Monday when the client changes the label.</p>

<h2>What this does not change</h2>

<p>A model that builds its own fluid simulator for a pancake spot is a real jump in what one person can render. It did not decide to shoot pancakes. It does not know whether the syrup should be slow because the brand is about Sunday morning or fast because the spot is six seconds long. Somebody wrote that request, and somebody chose which of the results went in the reel.</p>

<p>That is the job that stays. The tool now covers more of the distance between an idea and a frame. The idea, and the no to the nine frames that were almost right, still walk in with a person.</p>

<section class="article-note note-sources">
<h2>Sources</h2>
<p>Read on December 23, 2026. Documentary analysis; no generation or test was run for this article.</p>
<ul>
<li><a href="https://www.anthropic.com/news/claude-opus-5-6" target="_blank" rel="noopener">Anthropic: Introducing Claude Opus 5.6 and Claude Sonnet 5.6, December 21, 2026</a> (benchmarks, examples, availability, prices, holiday limits)</li>
<li><a href="https://claude.com/pricing" target="_blank" rel="noopener">Claude pricing page</a> (plans and API prices)</li>
<li><a href="https://claude.com/resources/articles/claude-3d-builds" target="_blank" rel="noopener">Claude 3D Builds</a> (beta on Pro, Max and Ultra, how it works, usage)</li>
<li><a href="https://techcrunch.com/2026/12/21/anthropic-releases-new-sonnet-and-opus-models-with-enhanced-3d-skills/" target="_blank" rel="noopener">TechCrunch, December 21, 2026</a> (independent report of the launch, prices and 3D Builds)</li>
</ul>
</section>
