---
id: "art-208"
title: "Kling 4.5: Don't Use Draft Mode Until You See This"
description: "Kling 4.5 Preview makes 45 second takes and adds a cheap 480p draft. The draft and the final are billed separately, so here is when drafting saves money."
pubDate: "2026-12-15"
toolVersion: "2026-12"
category: "AI"
tags:
  - "Kling"
  - "Kling 4.5"
  - "Higgsfield"
  - "AI Video"
  - "Pricing"
  - "Directing"
heroImage: "https://images.unsplash.com/photo-1615228426590-fd01651aff47?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwxM3x8ZmlsbSUyMGRpcmVjdG9yJTIwb24lMjBzZXR8ZW58MXwwfHx8MTc5NzI0MzE2OXww&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "7 min read"
---

<p>Kling 4.5 Preview came out on December 14, 2026. One generation now runs up to 45 seconds with sound, against 30 on Kling 4.0, and there is a new Draft Mode: a cheap 480p version you look at before paying for the 1080p one.</p>

<p>Draft Mode is the good part of this release. It is also the part most likely to cost you more than you expected, because the draft is not a discount on the final. On Higgsfield you pay for both.</p>

<p>This is a reading of official pages and price quotes on December 15, 2026: Kling's release notes, Higgsfield's guide and fal's API page. I have not generated anything with Kling 4.5, so nothing below is a test result. The credit figures are quotes I asked Higgsfield for this morning, for a 45 second clip in 16:9.</p>

<h2>What does Kling 4.5 Draft Mode cost?</h2>

<table>
<thead>
<tr><th>45 second clip</th><th>480p draft</th><th>1080p final</th><th>Draft, then final</th></tr>
</thead>
<tbody>
<tr><td>Higgsfield</td><td>45 credits</td><td>112.5 credits</td><td>157.5 credits</td></tr>
<tr><td>fal, by API</td><td>$2.21</td><td>$8.87</td><td>$11.07</td></tr>
<tr><td>Kling, launch week "from" price</td><td>$0.63</td><td>$3.24</td><td>$3.87 if both are charged</td></tr>
</tbody>
</table>

<p>Higgsfield's page says it in one line: draft generation and final rendering are charged separately. fal's price list says the same thing another way, since turning a draft into 1080p costs the full 1080p rate.</p>

<p>Kling's own row needs care. The release note says 480p drafts start at $0.014 a second and 1080p at $0.072, in the same paragraph that offers subscribers up to 50 percent off during launch week. "Start at" plus a launch discount is not the price you will pay in January. The note also does not say how a draft and its final add up, so read the number on the button.</p>

<h2>When does the draft save you money?</h2>

<p>Count attempts. This is Higgsfield, 45 seconds, in credits. One side renders every attempt in 1080p. The other side drafts every attempt and finishes only the good one.</p>

<table>
<thead>
<tr><th>Attempts until it is right</th><th>Every attempt in 1080p</th><th>Draft all, finish one</th></tr>
</thead>
<tbody>
<tr><td>1</td><td>112.5</td><td>157.5</td></tr>
<tr><td>2</td><td>225</td><td>202.5</td></tr>
<tr><td>3</td><td>337.5</td><td>247.5</td></tr>
<tr><td>5</td><td>562.5</td><td>337.5</td></tr>
</tbody>
</table>

<p>If you get it on the first try, the draft made the shot 40 percent more expensive. From the second attempt on, it pays. At fal's rates the turning point is the same: one attempt costs more with a draft, two cost less.</p>

<p>So the question before you press the button is not "do I want to save". It is "do I believe this shot lands on the first take". A locked frame of a product turning on a table, maybe. A 45 second scene with two people, dialogue and a camera move, no. Nobody on a set plans that for one take.</p>

<p>There is a cheaper habit than either column. Draft the hard ten seconds first. On Higgsfield a 10 second draft is 10 credits. If the turn, the hand or the line does not work in ten seconds, it was not going to work inside forty-five.</p>

<h2>What a 480p draft cannot tell you</h2>

<p>You can judge blocking, rhythm, where the camera ends up, where the cut falls, whether the line comes in too early. Those are the expensive mistakes, and they are visible small.</p>

<p>You cannot judge skin, small text on a label, or a logo on a package. If the client's product carries a name, approve the name in 1080p. I would never send a draft to a client without writing "draft" on it, because the first thing they will comment on is the one thing the draft cannot show.</p>

<p>One date matters if you work through the API: fal keeps a draft convertible for 14 days. A client who takes three weeks to answer is a client who costs you a new take.</p>

<h2>How do you use Kling 4.5?</h2>

<p>Three doors were open on the day I checked.</p>

<ol>
<li><strong>Kling, on the web or desktop.</strong> For subscribers. The release note says the mobile app comes later.</li>
<li><strong>Higgsfield.</strong> Video, Create Video, then pick Kling 4.5 in the model list. Choose 480p Draft or 1080p, set 3 to 45 seconds, read the credits on the Generate button. The draft you like is in Assets, with a Generate in 1080p option.</li>
<li><strong>fal, by API.</strong> Two traps in the settings: resolution defaults to 1080p, and if you send the duration empty the model reads it from your prompt and falls back to 30 seconds when it finds none.</li>
</ol>

<p>Higgsfield's guide calls the model exclusive to its platform. Kling's own site and fal were both offering it, so take the word as marketing and compare prices.</p>

<p>As for free: Kling opened it to subscribers. Higgsfield says eligible accounts get some free generations during the launch, depending on the plan. Check your account before you count on it.</p>

<h2>Kling 4.5 or Kling 4.0?</h2>

<p>The newer number does less in one way that matters a lot to a director. Kling 4.5 Preview starts from text, a first frame, or a first and last frame. That is all. No reference images for the character, no reference video for the movement, no editing of an existing clip.</p>

<table>
<thead>
<tr><th>You need</th><th>Use</th></tr>
</thead>
<tbody>
<tr><td>One take longer than 30 seconds</td><td>4.5</td></tr>
<tr><td>To try an idea many times for little money</td><td>4.5, in draft</td></tr>
<tr><td>The same character across several shots</td><td>4.0, with references</td></tr>
<tr><td>To change something in a clip that exists</td><td>4.0, video editing</td></tr>
<tr><td>More than two keyframes, or 4K</td><td>4.0</td></tr>
<tr><td>To repeat one exact movement with another character</td><td>3.0 Motion Control</td></tr>
</tbody>
</table>

<p>The last row is the one I use most on jobs, and 4.5 does not touch it. The full reasoning on the other two is in <a href="/blog/kling-4-0-30-second-long-take-what-directors-get/">the Kling 4.0 analysis</a> and <a href="/blog/kling-3-0-motion-control-multi-shot-director-review/">the Motion Control guide</a>.</p>

<p>It is also not alone at 45 seconds. <a href="/blog/happywan-45-second-video-what-one-take-costs/">HappyWan</a> reached the same length a week earlier and accepts references. On Higgsfield today the two cost the same at 480p, 45 credits for the full length, and at 1080p HappyWan is 180 against 112.5 for Kling.</p>

<h2>The weak points the seller admits</h2>

<p>I trust a supplier more when the brochure has a bad paragraph. Higgsfield's has one. Based on its own tests, it says realism and CG are weaker so far, textures can look flat, complex single takes can morph, and quality varies between batches. It recommends planning for a re-roll on important shots. Where it praises the model without reserve is animation.</p>

<p>Put that next to the headline. The number on the poster is one continuous 45 second take, and the seller's own note says complex single takes are where it can break. That is the strongest argument for drafting that I found anywhere, and it is written by someone who earns when you render.</p>

<p>The word Preview is also in the name for a reason. Kling says it is still refining the full version. I would not quote a fixed price to a client on top of it.</p>

<h2>A brief to copy before the first draft</h2>

<p>Kling accepts prompts of up to 16,000 tokens. That is room for a shot list with times, which is what Higgsfield's guide asks for. Fill this in before you open the tool.</p>

<pre><code>KLING 4.5 PREVIEW, SHOT BRIEF
(specs and prices read 2026-12-15, launch week)

LENGTH: __ s (3 to 45). Why this long? __
FORMAT: 21:9 / 16:9 / 4:3 / 1:1 / 3:4 / 9:16
START FRAME: __   END FRAME: __ (both optional)

0 to __ s: who, where, what they do, camera
__ to __ s: what changes, camera
__ to end: how it stops, last image

PROP THAT MUST STAY: __ (repeat it in every block)
SOUND: room tone, effects, the exact line and language
MUSIC: none, or describe it
DO NOT: __

MONEY (Higgsfield, per second)
480p draft 1 credit, 1080p final 2.5 credits
Attempts I expect: __
  1 = go straight to 1080p
  2 or more = draft all, finish one

DRAFT CHECK, before paying for 1080p
[ ] the action happens in the right order
[ ] nobody changes face, hand or clothes halfway
[ ] the camera ends where I said
[ ] the line starts and stops where it should
[ ] I would still want this shot at 20 seconds</code></pre>

<p>The last box is the one I would fight for. In advertising film, a 45 second shot without a cut is rare and deliberate. The model holding the take is not a reason to hold the take.</p>

<p>Rehearsing before rolling was always the cheap part of the job. Now there is a button for it, and a price on the button.</p>

<section class="article-note note-sources">
<h2>Sources and verification</h2>
<p>Read December 15, 2026. Documentary analysis. No video was generated for this article. Totals, the 40 percent figure and the attempts table are my arithmetic on the published or quoted rates.</p>
<ol>
<li>Launch, 3 to 45 seconds, 480p draft and 1080p, 16,000 tokens, text and first or last frame inputs, subscriber access, launch week discount and the "start at" prices: <a href="https://kling.ai/release-note/release-notes/Kling_4_5_Preview" target="_blank" rel="noopener">Kling, Kling 4.5 Preview release note</a>. Launch date also in <a href="https://www.plataformamedia.com/en/2026/12/14/media-outreach-508146/" target="_blank" rel="noopener">Kling AI's press release, December 14, 2026</a>.</li>
<li>Steps, credit prices, the comparison with Kling 4.0 and the weak points: <a href="https://higgsfield.ai/blog/kling-4-5-on-higgsfield" target="_blank" rel="noopener">Higgsfield, Kling 4.5 guide</a>. Separate charges for draft and final, and the free launch generations: <a href="https://higgsfield.ai/kling/4-5" target="_blank" rel="noopener">Higgsfield, Kling 4.5 Preview page</a>. I confirmed the Kling and HappyWan credits with Higgsfield's cost estimator the same day.</li>
<li>API prices and defaults: <a href="https://fal.ai/models/kling/v4.5-preview/text-to-video" target="_blank" rel="noopener">fal, Kling 4.5 Preview text to video</a>. The 14 day limit and the conversion price: <a href="https://fal.ai/models/kling/v4.5-preview/draft-to-video" target="_blank" rel="noopener">fal, draft to video</a>.</li>
</ol>
</section>
