---
id: "art-143"
title: "Why Your AI Video Drifts: The World Model Fix"
description: "A world model is why AI video keeps a face and a light across a shot. Where Genie 4 stands in December 2026, and a five line test to find where yours breaks."
pubDate: "2026-07-20"
updatedDate: "2026-12-23"
toolVersion: "2026-12"
category: "AI"
tags:
  - "World Models"
  - "AI Video"
  - "Filmmaking"
  - "AI Tools"
  - "Craft"
heroImage: "https://images.unsplash.com/photo-1519608487953-e999c86e7455?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwxfHx1cmJhbiUyMGNpbmVtYXRpYyUyMG5pZ2h0fGVufDF8MHx8fDE3ODQ1NTE0MjJ8MA&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "6 min read"
---

<section class="article-note note-update">
<h2>Update, December 23, 2026</h2>
<p>This piece was written the day of the SIGGRAPH keynote in July. Five months later the newest world model is Google DeepMind's Genie 4, and the video tools named below have moved on by a version or two. The section "What is the newest world model in December 2026?" has the current state and a continuity test you can copy. I have read the announcements and the coverage. I have not had access to Genie 4.</p>
</section>

<h2>NVIDIA put world models on the main stage</h2>

<p>On July 20, 2026, at SIGGRAPH in Los Angeles, NVIDIA gave its marquee keynote a blunt title: "Next Era of Graphics. Neural Rendering, World Models, and Simulation." The 53rd edition of the computer graphics conference opened the day before and runs through July 23 at the Los Angeles Convention Center. The talk, led by NVIDIA research and engineering people including Ming-Yu Liu and Edward Liu, made one argument stick. The next leap in generated imagery will not come from prettier pixels. It will come from AI world models: systems that hold an internal sense of a scene (space, light, physics, cause and effect) and carry it consistently across time.</p>

<p>I direct and edit commercial work, and I use AI video tools on real jobs, with real clients and real deadlines. So when NVIDIA spends its sponsored keynote slot at SIGGRAPH on world models, I read it closely. These are the engines already sitting underneath the tools in my timeline.</p>

<h2>What are AI world models, and why do they matter to filmmakers?</h2>

<p>Most AI video you have seen so far worked like a very talented guesser. It predicted the next frame that looked plausible, one image after another. That is why early clips fell apart the moment anything needed to persist. A face reset between shots. A shadow fell the wrong way. A hand grew a sixth finger and lost it again.</p>

<p>A world model works differently. Instead of guessing frames, it builds a rough internal representation of the scene and then renders from it. It knows, in its own machine way, that there is a room, that the light is coming from the left, that the person who walked behind the pillar is still there. That is the difference between a slideshow of good-looking accidents and a space you can move a camera through.</p>

<p>This is not abstract to me. The tools I use are moving in exactly this direction. Kling 3.0 holds character and motion across a multi shot sequence. Seedance 2.0, and the 2.5 and 2.6 versions that followed it, carries continuity across a long single take instead of handing you fragments to reconcile. Gemini Omni recreates complex camera movement from a still image with a believable sense of depth. Every one of those gains is a world model doing its job. I wrote about this idea before, when Runway framed a world model as the thing creators would need to understand, in <a href="/blog/runway-gwm-1-world-model-what-creators-need-to-know/">what a world model means for video creators</a>. SIGGRAPH just moved it from a product pitch to the center of the research conversation.</p>

<h2>What is the newest world model in December 2026?</h2>

<p>Genie 4, from Google DeepMind. It came out as a research preview on October 27, 2026. I have not used it, so this is what <a href="https://techcrunch.com/2026/10/27/googles-genie-4-world-model-adds-audio-more-realistic-worlds-and-real-time-steering/" target="_blank" rel="noopener">TechCrunch reported from Google's briefing</a>, next to <a href="https://deepmind.google/models/genie/" target="_blank" rel="noopener">DeepMind's own Genie page</a>.</p>

<table>
<thead>
<tr><th>Question</th><th>Genie 4, as reported on October 27, 2026</th></tr>
</thead>
<tbody>
<tr><td>How long does the world hold?</td><td>Up to two minutes of a consistent scene, double Genie 3.</td></tr>
<tr><td>Can you direct it while it runs?</td><td>Yes. You type a prompt mid simulation to change the weather, move the camera, or add a person or an object.</td></tr>
<tr><td>Sound?</td><td>Generated in real time with the world: music, ambience and dialogue.</td></tr>
<tr><td>Who has it?</td><td>Trusted testers at launch. Google said Google AI Ultra subscribers and early API partners would follow in the coming weeks.</td></tr>
<tr><td>What still breaks?</td><td>Google's team said details and objects drift the longer a simulation runs, and that audio accuracy and legible text inside the world are not solved.</td></tr>
</tbody>
</table>

<p>Two lines in that report matter to anyone who makes films. A DeepMind engineer said the testers were pointing to a use Google had not pitched: prototyping films, in the ideation and storyboard phase, where staying in flow is worth more than a clean frame. And the research director described the direction as a hybrid, with Gemini writing the plan and checking frames while Genie simulates. In set language, one model directs and the other is the stage.</p>

<p>That is previs, not a finished shot. Two minutes of a world that drifts is a place to block a scene and find the camera. For the picture you deliver, the world model is still inside the video tools, and those moved too since July: <a href="/blog/seedance-2-6-price-length-what-bytedance-published/">Seedance is at 2.6</a> and <a href="/blog/kling-4-5-preview-draft-mode-cost/">Kling 4.5 Preview makes a 45 second multi shot take in one generation</a>. A longer single generation is a world model being trusted for longer.</p>

<h2>The continuity test, ready to copy</h2>

<p>Every one of these releases sells the same promise: the scene holds. Here is the test I would run before believing it on a paid job. It works on any video model and it costs one generation per line.</p>

<pre><code>CONTINUITY TEST: ONE LOCATION, FIVE WAYS TO BREAK IT

Use one still you already own as the start frame. Same still for all five.

1. OCCLUSION   A person walks behind a pillar and comes out the other side.
               Check: same face, same clothes, same height.
2. LIGHT       Slow push in for the full length of the clip.
               Check: the key light stays on the same side, shadows agree.
3. OBJECT      Someone puts a cup on the table, the camera pans away, pans back.
               Check: the cup is still there, same place, same cup.
4. RETURN      Camera leaves the room and comes back in the same take.
               Check: the room is the room you left.
5. TEXT        A sign or a label is readable in frame from start to end.
               Check: the letters do not change.

Score each line pass or fail on the FIRST generation. No rerolls.
Write down the second where it broke. That number is the real length
of the shot this model can hold for you.</code></pre>

<p>The last line is the one to keep. A model that advertises 45 seconds and breaks the cup at second 12 is a 12 second model for that kind of shot.</p>

<h2>The matte painters saw this coming a century ago</h2>

<p>Cinema has always built worlds that were not there. In the silent era, matte painters put a castle or a canyon on glass and shot the actors through it. Norman Dawn was doing this in the 1900s. Then came rear projection, so a car could drive down a street that lived on a screen behind the actors. Then the blue screen, then the green screen, then digital environments rendered by rooms full of artists.</p>

<p>Each step did the same thing. It let a small production stand inside a world it could not afford to build. And each step came with the same panic, that the painted world would replace the real craft. It never did. The matte painting did not kill the location scout. It gave the director one more place to point the camera. World models are the next painted glass. The difference is that the world now updates itself as the camera moves, which is a real jump, not a small one.</p>

<h2>What an independent filmmaker should do this week</h2>

<p>Nobody reading this controls a research budget at NVIDIA. Here is what is in reach for a small team.</p>

<ul>
<li>Test the continuity, not the spectacle. The demo reels sell you the impossible shot. On a paid job, the value is quieter: a held reaction that does not fall apart, a slow push across a room where the light stays honest. Point your test at the boring thing that used to break.</li>
<li>Keep a flat reference frame from your real edit before you let any tool generate around it. A world model will confidently tell you it preserved your composition. You need ground truth to check whether it lied.</li>
<li>Start on a project you have already shot, on the cheapest tier, never on a client deliverable with a deadline. You learn the failure modes without the pressure, and the failure modes are where the real knowledge lives.</li>
</ul>

<h2>The part the keynote will not tell you</h2>

<p>A model that carries a whole world across thirty seconds is a genuine advance. It is also, still, rendering a plausible world, not the right one. Those are different targets, and the gap between them is the entire job.</p>

<p>The keynote will show you consistency. It will not show you meaning. A world model can hold the room together. It cannot tell you why the scene needs this room, or which half second of a performance is carrying the shot, or what the client is afraid of. It optimizes for coherence. Coherence is not the same as saying something. I have put AI made shots in front of paying brands, and I have thrown far more of them away. Not because the model failed to look real. Because looking real was never the assignment.</p>

<p>So the correction I keep making is small and stubborn. The tool got better at building the world. It got no closer to knowing what to do inside it. This is the same thread I pulled when I argued that <a href="/blog/ai-slop-author-problem-nolan-gen-z-director-take/">AI slop is an author problem, not an AI problem</a>. A better engine does not fill an empty room. It just builds the empty room faster.</p>

<h2>The position</h2>

<p>World models are the most important thing to come out of this year's conference for anyone who makes moving images, and I say that as someone who reaches for these tools every week. They close the last technical excuse. Very soon, no serious filmmaker will be able to say the machine could not hold a shot together.</p>

<p>What is left when the excuse is gone is the only thing that ever mattered. The decision. The point of view. The person who walks onto the set, virtual or real, and knows which world is worth building and why. AI amplifies that person. It has never once replaced them, and a research keynote about better rendering does not change that. The engine got stronger. The author still has to show up. That was always the assignment, and SIGGRAPH just raised the stakes on whether you accept it.</p>

<section class="article-note note-sources">
<h2>Sources and verification</h2>
<p>Updated December 23, 2026: added the Genie 4 section and the continuity test, and brought the Seedance and Kling references up to their current versions. Genie 4 details come from <a href="https://techcrunch.com/2026/10/27/googles-genie-4-world-model-adds-audio-more-realistic-worlds-and-real-time-steering/" target="_blank" rel="noopener">TechCrunch's report of October 27, 2026</a>; nothing here was generated or tested for this article.</p>
<p>Published Jul 20, 2026. SIGGRAPH 2026 dates and the NVIDIA keynote verified against SIGGRAPH.org, NVIDIA, AWN, and PRNewswire coverage of the July 19 to 23 conference.</p>
<p>Corrected Jul 25, 2026: NVIDIA's talk was a sponsored keynote, not the conference's featured keynote. SIGGRAPH 2026's headline keynote on the same day was Lanny Smoot of Disney Research, so the claim that the conference spent "its biggest slot" on world models was wrong.</p>
</section>
