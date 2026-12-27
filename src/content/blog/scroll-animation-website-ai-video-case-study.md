---
id: "art-164"
title: "Can AI Build a 3D Scroll Website? (Yes)"
description: "A live client site where scrolling flies a camera through a port at night. How to make a 3D animated website with Claude, the scroll code and the free skill."
pubDate: "2026-08-12"
updatedDate: "2026-12-27"
toolVersion: "2026-12"
category: "AI"
tags:
  - "Case"
  - "Workflow"
  - "Scroll Animation"
  - "Web Design"
  - "AI Video"
heroImage: "https://images.unsplash.com/photo-1532800783378-1bed60adaf58?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHw4fHxmaWxtJTIwc2V0JTIwY2luZW1hdG9ncmFwaHl8ZW58MXwwfHx8MTc4NjUzNjkyN3ww&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "7 min read"
---

<p>The site is live, so start there: <a href="https://www.danielferreira.adv.br/" target="_blank" rel="noopener">danielferreira.adv.br</a>. Scroll it on a desktop and watch what happens around the middle of the page. The camera descends into a port at night, cranes and containers laid out like a model on a table, then travels on to a logistics warehouse, then to the road. You are not scrolling past pictures. You are flying a camera, and your scroll wheel is the dolly grip.</p>

<p>It is a labor lawyer's website. Daniel Ferreira works in Santos, the largest port city in Brazil, and his clients are dock workers, truck drivers, warehouse crews, people who spend their lives inside those exact spaces. That is the whole reason the technique earns its place, and I will come back to it.</p>

<section class="article-note note-update">
<h2>Update</h2>
<p>Updated Dec 27, 2026: the site is still live. This page now has the parts people were asking for: how to do it with Claude, the scroll script to copy, the export command, and the skill to download for free.</p>
</section>

<h2>What is a scroll animation website?</h2>

<p>The effect people call scroll animation usually means one of two very different things. The common one is CSS: elements fade in, slide, parallax as they enter the viewport. Cheap, fast, and everywhere, which is exactly why nobody notices it anymore. Browsers now do it without any script: <a href="https://developer.mozilla.org/en-US/docs/Web/CSS/animation-timeline" target="_blank" rel="noopener">animation-timeline</a> ties a CSS animation to scroll, and MDN's compatibility data lists it in Chrome since version 115 and Safari since version 26.</p>

<p>The other one is scroll scrubbing, and it is closer to editing than to web design. You pre render a single continuous camera move as a video file, then you stop letting the video play on its own. Scroll position becomes the playhead. Scroll down, time moves forward. Stop, the camera freezes mid flight. Scroll up, the camera reverses. Apple has used this for years on product pages, and most visitors never realize they are watching a video at all.</p>

<p>On Daniel's site the file is one 47 second flight. Eleven sections of page, thirteen thousand pixels of scroll, and underneath the middle of it, a single continuous shot that never cuts.</p>

<h2>How the flight gets built</h2>

<p>The pipeline has four stages, and only the last one is web development.</p>

<p><strong>First, the scenes as stills.</strong> Each beat of the story gets one image: the port, the warehouse, the road. I generate them as isometric dioramas, everything lit like a model shot on a black table, so the world reads as a single physical object rather than three unrelated illustrations. Consistency here is the entire budget. If the three scenes do not look like they were built by the same hands, no amount of camera work saves it.</p>

<p><strong>Second, the dive in clips.</strong> Each still becomes a camera move that starts outside the scene and descends into its interior. This is where a director earns the fee: the descent has to arrive at the exact framing where the headline will sit, because the text is not floating over decoration, it is landing on a mark.</p>

<p><strong>Third, the connectors.</strong> Between scene one and scene two there is a clip that flies out of the first world and into the second. Same for two to three. These are the shots nobody notices when they work and everybody notices when they fail.</p>

<p><strong>Fourth, the scrub engine.</strong> A small piece of code that maps scroll position to video time. That part is simple, and a working version is further down this page. The illusion is not built in the browser, it is built upstream, in the generation.</p>

<h2>The one rule that breaks everything</h2>

<p>The seams have to be frame identical. The last frame of the dive into the port and the first frame of the connector leaving the port must be the same image, pixel for pixel, or the visitor sees a jump cut in what is supposed to be one unbroken flight.</p>

<p>This is the single most common failure in the whole technique, and it is unforgiving in a way that will be familiar to anyone who has ever cut picture. A model that generates a beautiful clip starting one frame off is worse than useless, because it looks almost right, which is the worst thing a shot can look. You extract the exact last frame, you feed it as the first frame of the next generation, and you check it by eye before building anything on top.</p>

<p>Every hour I have lost on this technique was lost at a seam. Not one was lost in the code.</p>

<h2>The decision that is not technical</h2>

<p>Here is the part that has nothing to do with AI, and everything to do with why the page works.</p>

<p>A lawyer's website could have flown through anything. Marble columns, gavels, a courthouse, the stock imagery of the profession. We flew through a port at night, a warehouse, a truck on a road at the hour when the shift ends.</p>

<p>Those are not the lawyer's spaces. They are his clients' spaces. A dock worker landing on that page sees his own gate, his own containers, his own night. Before reading a single word about hazard pay or overtime, he has already been told the thing that matters: this person knows where I work.</p>

<p>Not because the animation is impressive. Because the animation is about the reader instead of about the firm. The tool decided nothing there. A model can render a thousand worlds; choosing which one the visitor lives inside is the job, and it is the same job I do on a set, just with a different machine at the end of the arm.</p>

<h2>What mobile taught me</h2>

<p>On phones, the flight does not load at all. The video element sits there with preload off, display none, and a poster frame in its place.</p>

<p>That was deliberate, and it is the least glamorous decision in the project. Scroll scrubbing a video on a mid range phone over mobile data is a bad experience: heavy download, stuttering scrub, hot battery. The people this site is built for are frequently reading it on the phone, on the way home from a shift. So the desktop gets the cinema and the phone gets a fast, still, perfectly legible page that loads in about a second.</p>

<p>Ship the version that serves the person, not the version that serves the demo reel. I wrote about that same tension when <a href="/blog/ai-replacing-jobs-nobel-economists-letter-directors-answer/">the economists warned about AI and jobs</a>: the tools are getting extraordinary, and the judgment about where to point them is still the entire value.</p>

<h2>How do you make a 3D animated website with Claude?</h2>

<p>The method on this page is packaged as a Claude skill called scroll-world, and it is a free download: <a href="/skills/scroll-world.zip" download>scroll-world.zip</a>. The rest of the library is on the <a href="/skills/">skills page</a>. The steps:</p>

<ol>
<li>Unzip it into <code>~/.claude/skills/</code>, so the file sits at <code>~/.claude/skills/scroll-world/SKILL.md</code>.</li>
<li>Have two things installed first: the Higgsfield command line tool, logged in to your own account, and ffmpeg. The skill checks for both and stops if one is missing.</li>
<li>Open Claude Code in an empty folder and describe the business in one sentence. The skill interviews you: subject, colors, the scenes in order, and whether you want a second version for phones.</li>
<li>Approve the still images before any video is generated. This is the cheap moment to change your mind.</li>
<li>Let it generate the clips, join them, and write the page. Then scroll slowly over every seam and look for a jump.</li>
</ol>

<p>Is it free? The skill is. The generation is not. Three scenes need three stills and five clips: three dives and two connectors. The skill's own notes, measured in July 2026, put a standard clip at roughly 40 to 55 Higgsfield credits and a still at about 15, so a three scene flight lands somewhere between 245 and 320 credits before any retake. Prices move, so generate one still and one clip, look at what left your balance, and multiply.</p>

<h2>The scroll script, to copy</h2>

<p>If you already have a continuous camera move as one video file, from any tool or from a real camera, you do not need the skill at all. You need these lines. They load the video fully, then let the scroll position decide which frame is on screen.</p>

<pre><code>&lt;section id="flight" style="height:600vh"&gt;
  &lt;video id="cam" muted playsinline poster="first-frame.jpg"
   style="position:sticky;top:0;width:100%;height:100vh;object-fit:cover"&gt;&lt;/video&gt;
&lt;/section&gt;

&lt;script&gt;
const box = document.getElementById("flight");
const cam = document.getElementById("cam");

function tick() {
  const r = box.getBoundingClientRect();
  const p = Math.min(1, Math.max(0, -r.top / (r.height - innerHeight)));
  const t = p * (cam.duration || 0);
  if (!cam.seeking &amp;&amp; Math.abs(cam.currentTime - t) &gt; 0.02) cam.currentTime = t;
  requestAnimationFrame(tick);
}

// Desktop only, and never for people who asked for less motion.
if (matchMedia("(min-width: 900px) and (prefers-reduced-motion: no-preference)").matches) {
  fetch("flight.mp4").then(r =&gt; r.blob()).then(b =&gt; {
   cam.src = URL.createObjectURL(b);
   tick();
  });
}
&lt;/script&gt;</code></pre>

<p>The height of the section is the speed of the flight. At <code>600vh</code> the visitor scrolls six screens to see the whole move. Make it taller and the camera slows down.</p>

<h2>Why does a scroll video stutter?</h2>

<p>Almost always because of how the file was exported. A normal video stores a full picture only every few seconds and describes the changes in between. That is fine for playing and terrible for scrubbing, because every scroll tick makes the browser rebuild the frame from the last full picture. Export with a full picture every eight frames and the stutter mostly goes away:</p>

<pre><code>ffmpeg -i flight-master.mp4 -an -c:v libx264 -preset slow -crf 20 \
  -pix_fmt yuv420p -g 8 -keyint_min 8 -sc_threshold 0 \
  -movflags +faststart flight.mp4</code></pre>

<p>The number that matters is <code>-g 8</code>. Lower it to 4 and scrubbing gets smoother while the file gets heavier. That trade is the whole technical budget of the effect.</p>

<h2>What it takes to do this yourself</h2>

<p>The honest list, in order of how much they matter:</p>

<ul>
<li>A story with real beats. Three worlds your visitor recognizes beat ten worlds that look expensive. Write the beats before generating anything.</li>
<li>Ruthless scene consistency. One art direction, one light, one scale. I build the first still until it is undeniable, then everything else inherits from it.</li>
<li>Frame identical seams. Extract, feed forward, verify by eye. No exceptions.</li>
<li>A fallback you are not ashamed of. Nobody on a phone will ever see the flight, and that person still has to call.</li>
</ul>

<p>The generation runs on the same stack I use for client film work, Higgsfield driving the image and video models, and the page itself is plain code that any framework can host. There is no plugin to buy. There is a method, and the method is mostly discipline about seams and taste about worlds.</p>

<p>This is the first entry in a section I am opening for finished work: what shipped, what it took, and what broke on the way. The next one is a film, and it has a client logo on it. For the tool level version of these pipelines, the <a href="/workflows/">workflows section</a> has the guides.</p>

<section class="article-note note-sources">
<h2>Sources</h2>
<ul>
<li><a href="https://www.danielferreira.adv.br/" target="_blank" rel="noopener">danielferreira.adv.br</a>, the live site, checked December 27, 2026</li>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/CSS/animation-timeline" target="_blank" rel="noopener">MDN: animation-timeline</a> and its <a href="https://github.com/mdn/browser-compat-data/blob/main/css/properties/animation-timeline.json" target="_blank" rel="noopener">browser compatibility data</a></li>
<li><a href="https://ffmpeg.org/ffmpeg-codecs.html" target="_blank" rel="noopener">FFmpeg codec documentation</a> for the keyframe options</li>
</ul>
</section>
