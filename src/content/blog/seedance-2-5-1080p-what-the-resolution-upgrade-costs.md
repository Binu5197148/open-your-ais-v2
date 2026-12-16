---
id: "art-167"
title: "Why Seedance 2.5 Draft Mode Costs More"
description: "A Seedance 2.5 draft is billed on top of a full price final, so one take costs more. See when the 480p draft pays off, with today's credits for 30 seconds."
pubDate: "2026-08-16"
updatedDate: "2026-12-16"
toolVersion: "2026-12"
category: "AI"
tags:
  - "Seedance 2.5"
  - "Higgsfield"
  - "AI Video"
  - "Directing"
  - "Workflow"
  - "Craft"
heroImage: "https://images.unsplash.com/photo-1486693128850-a77436e7ba3c?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHw4fHxmaWxtJTIwZGlyZWN0b3IlMjBvbiUyMHNldHxlbnwxfDB8fHwxNzg2OTA4OTY4fDA&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "6 min read"
---

<p><em>Updated December 16, 2026. Three things changed this week. The Higgsfield sale with 365 days of free drafts closed on December 14, so unless you bought a plan in that window, the draft is charged again and the math below applies to you. Draft Mode moved: it is now the 480p Draft option inside the Quality setting of Seedance 2.5, not a separate model. And ByteDance unveiled <a href="/blog/seedance-2-6-price-length-what-bytedance-published/">Seedance 2.6</a> today, with no 480p tier on its API price list, which makes 2.5 the cheaper place to rehearse. Credits for a 30 second take, quoted today, are in the new table. No generation was run for this update.</em></p>

<p><em>Updated December 11, 2026. Higgsfield announced today, on its official X account (the post was no longer online on December 16), 365 days of unlimited Seedance 2.5 Draft Mode: drafts at 480p for 0 credits, up to 30 seconds each, with the best take finished at 1080p. It runs as a sale on <a href="https://higgsfield.ai/pricing" target="_blank" rel="noopener">Higgsfield's pricing page</a>, where the offer is scheduled from December 11 to December 14, 2026 (UTC), and it is attached to the plan you buy in that window, so read the plan card before you pay. This changes the math below for anyone who gets it, and the new section "Is Seedance 2.5 free now?" says exactly how. The final is still billed at full price. No generation was run for this update.</em></p>

<p><em>Updated November 28, 2026. Two releases landed the week after the last update, both listed in <a href="https://higgsfield.ai/creator-hub/changelog" target="_blank" rel="noopener">Higgsfield's changelog</a>. On November 11, Seedance 2.5 gained a 4K quality setting that works in standard generation, Extend Video and Draft Mode, so a selected draft can now be finalized in 4K as well as 1080p; <a href="https://openart.ai/blog/seedance-2-5-black-friday-pricing/" target="_blank" rel="noopener">OpenArt's pricing comparison</a> also lists 4K Seedance 2.5 clips. On November 12, Higgsfield added Seedance 2.5 Flash, a lighter ByteDance model for previews at 480p or 720p. Both are listed as not available in the US. The <a href="https://higgsfield.ai/blog/seedance-2-5-pricing-2026" target="_blank" rel="noopener">pricing page</a>, updated November 10, now quotes ten seconds at 30 credits in 480p and 70 in 720p, the same per-second rate as the eight-second figures below. The argument holds and gets sharper: a 4K final makes a wasted draft cheaper by comparison and a wasted final more expensive. The new section on Flash explains why it is not the same thing as a draft. No generation was run for this update.</em></p>

<p><em>Updated November 11, 2026. Two numbers moved since September. First, the price: <a href="https://higgsfield.ai/blog/seedance-2-5-pricing-2026" target="_blank" rel="noopener">Higgsfield's pricing page</a>, checked by them on October 20, now lists eight seconds of Seedance 2.5 at 24 credits in 480p, 56 in 720p and 128 in 1080p, so the 52 credits quoted further down is the August figure. Second, the catch: an independent cost test published by Segmind on October 2 showed that finalizing a draft costs exactly what a direct 1080p render costs. One draft plus one final therefore costs more than skipping the draft. The section "When should you avoid Draft Mode?" has the math. I found no announcement of a newer Seedance version as of this date, so 2.5 is still the current model.</em></p>

<p><em>Updated September 28, 2026. This is an analysis written from the published changelogs and pricing, not a hands-on benchmark. Two things changed since it was written in August. First, 1080p is no longer a Higgsfield exclusive: Picsart, OpenArt and ComfyUI now offer it too. Second, and more important, ByteDance shipped Draft Mode for Seedance 2.5 on September 22, and Higgsfield added it on September 23. Draft Mode is the exact workflow this piece argued for in August, now built into the model: rehearse cheap at 480p, then roll the approved take at 1080p. The new section at the end explains how it works and when it changes the math.</em></p>

<p>On August 14, 2026, Higgsfield shipped Seedance 2.5 1080p in early access, included with Plus plans and above. The way it was announced tells you what everyone thinks the story is. Full HD. Sharper. The only place you can currently get Seedance 2.5 at that resolution. Within a day there were quality tests on YouTube putting 480p, 720p and 1080p side by side, which is exactly the comparison the framing invites you to make.</p>

<p>I work inside Higgsfield on paid jobs, so I read that changelog entry the way I read a rental house quote. And the line that stopped me was not the resolution. It was the trial: five 1080p generations, up to 20 seconds each, over 24 hours.</p>

<p>Twenty seconds. The model does thirty in a single native pass. That thirty seconds was the entire reason 2.5 mattered.</p>

<h2>The upgrade that takes something back</h2>

<p>Here is the shape of what Seedance 2.5 changed when it arrived. It generates up to 30 seconds in one pass. It accepts up to 50 references. It edits at the region level, so you can fix one part of a frame without regenerating the whole clip. It writes audio in the same pass as the picture. I went through the working method for all of that in <a href="/blog/how-to-use-seedance-2-5-director-prompting-method/">the prompting piece I wrote when the API opened</a>, and the conclusion I reached then still holds: the 30-second pass is the change that reorganizes how you write. Everything else is a better version of something you already had.</p>

<p>Thirty seconds is not fifteen seconds twice. Thirty seconds is long enough that a shot has to contain an event. You cannot fill it with a description of an image. You have to write beats, in order, with a reason for the order. That is a different job, and it is the job of directing.</p>

<p>So an upgrade that hands you more pixels and takes back a third of your time is not a neutral trade. It is a trade in the wrong direction. It buys resolution with duration, and duration is where this model does its only genuinely new thing.</p>

<h2>Is Seedance 2.5 1080p worth it?</h2>

<p>For most of the work most people are doing right now, no, and I want to be specific about why rather than just contrarian about it.</p>

<p>On Higgsfield, Seedance 2.5 generates natively at 480p and 720p. The published credit cost is 52 credits for eight seconds at 720p and 24 credits at 480p. That ratio is the whole workflow. Drafting at the lower resolution roughly doubles what a month of credits covers, and the thing you are checking when you draft is not the image. It is whether the four beats you wrote happen, in order, in the time available.</p>

<p>Failed generations do not fail at the pixel level. They fail at second eighteen, when the subject you staged runs out of things to do and the model quietly invents an average. That failure is identical at 480p and at 1080p. You can see it perfectly in a soft, cheap draft. Paying more to see it in high definition is paying to be disappointed with better detail.</p>

<p>This is the oldest economy on a set and it has survived every format change I have worked through. You rehearse before you roll. Nobody ever lit a set to find out whether the scene worked.</p>

<h2>Where native 1080p is genuinely the right call</h2>

<p>Now the honest other half, because there is one, and the people dismissing this update are missing it.</p>

<p>There is a real difference between a native 1080p master and a 720p file upscaled to 1080p, and it is not a difference of sharpness. It is a difference of authorship. An upscaler does not recover detail. It invents detail, plausibly, based on what it thinks should be there. On a wide shot with texture, brick, fabric, foliage, hair, it will hallucinate structure that was never generated and never directed. Most of the time you will not notice. On a client master, at a large size, on a good screen, someone will.</p>

<p>I have sat in the conversation where a client asks what the delivery spec is, and the correct answer has never once been "well, it started smaller." If the deliverable is an HD master, native 1080p is not a vanity setting. It is the difference between delivering the frame you made and delivering a guess about the frame you made. That is worth a plan tier.</p>

<p>So the split is clean, and it is a split by deliverable, not by ambition:</p>

<ul>
  <li>If you are cutting for social, vertical crops, paid ads, anything that will be recompressed twice before a human sees it, native 720p is not a compromise. The platform is going to destroy the difference on upload.</li>
  <li>If you are delivering a master, to a client, to a festival, to a site that will play it at full width, generate at 1080p natively and skip the upscale entirely.</li>
  <li>If you are still deciding what the shot is, draft at 480p, always, and stop feeling bad about it.</li>
</ul>

<h2>The number nobody is testing</h2>

<p>Every review of this rollout that I have seen tests the same thing, which is image quality across resolutions. That is a legitimate test and it is also the easy one, because a still frame comparison is the only kind of test you can run in an afternoon.</p>

<p>The test I want is boring and nobody will run it: does a 20-second generation hold its blocking as well as a 30-second one, and does the model handle the compressed timeline by cutting the end or by rushing the middle? Because those are different failures. If it cuts the end, you write a 20-second beat sheet and you lose nothing. If it rushes the middle, your staging gets compressed and the shot arrives at its mark early, which is the kind of error you feel and cannot point at.</p>

<p>That is not a resolution question. It is a rhythm question, and rhythm is the only thing in this craft that has never been solved by a better sensor.</p>

<h2>What I would do this week</h2>

<p>Take the free trial, because it costs nothing but a card verification, and do not spend it on a beauty shot. Spend it on your hardest 20 seconds. The one with two beats and a turn in the middle. Generate the same content at 720p and compare the timing, not the texture.</p>

<p>Then make the decision on the deliverable, not on the headline. This is the same pattern I keep running into with every launch in this space, and I said it about <a href="/blog/higgsfield-cinema-studio-4-emotion-wheel-director-read/">the Emotion Wheel in Cinema Studio 4.0</a> two days before this landed: the feature that gets the announcement is rarely the feature that changes the work. The announcement optimizes for what is easy to photograph. The work is decided by what is hard to describe.</p>

<p>Resolution has never once decided whether something was worth watching. I have never seen an audience leave because a frame was soft, and I have watched plenty of rooms go quiet because a shot held two seconds too long. Seedance 2.5 in 1080p is a good addition and I will use it on masters. It is not the upgrade. The upgrade was time, and it is still the thing almost nobody is writing for.</p>

<h2>How to use Seedance 2.5 Draft Mode, step by step</h2>

<p>Draft Mode splits one generation into two passes. The draft renders at 480p and is billed as a normal 480p render. When a take works, you send that same take to a final pass at 1080p, and the model reuses the prompt, the references, the seed, the duration, the aspect ratio and the audio setting instead of rolling a fresh interpretation. You keep the composition and the motion you approved. ByteDance's own estimate is that twenty drafts plus one final cost up to 77 per cent less than twenty full 1080p takes.</p>

<p>Here is the routine, in the order I would run it on a job:</p>

<ol>
  <li><strong>Write the beat sheet first.</strong> One line per beat, in order, with the time each beat should land. The draft exists to check this, so it has to exist before you spend anything.</li>
  <li><strong>Draft at 480p and judge timing only.</strong> Composition, motion, pacing, and whether the audio lands on the picture. Ignore texture. A soft frame tells you everything a sharp one would about blocking.</li>
  <li><strong>Re-roll the draft, not the final.</strong> Adjust the prompt or the references between drafts. Every change you make at this stage is cheap.</li>
  <li><strong>Lock the seed before you send the final.</strong> In ComfyUI this is manual: with a random seed, the next run creates a new draft instead of reusing the take. On Higgsfield and Picsart the final is launched from the selected draft.</li>
  <li><strong>Render the final within 7 days.</strong> A draft stays renderable at 1080p for seven days after it was created. After that, you are starting over.</li>
  <li><strong>Check your region.</strong> Higgsfield's changelog lists Draft Mode in all regions except the US, where the model is unavailable on the provider's side. Check before you plan a job around it.</li>
</ol>

<h2>When should you avoid Seedance 2.5 Draft Mode?</h2>

<p>This is what a full 30 second take costs on Higgsfield, quoted by its cost estimator on December 16, 2026, in 16:9.</p>

<table>
<thead>
<tr><th>Attempts until it is right</th><th>Every attempt in 1080p</th><th>Draft all at 480p, finish one</th></tr>
</thead>
<tbody>
<tr><td>1</td><td>480 credits</td><td>570 credits</td></tr>
<tr><td>2</td><td>960</td><td>660</td></tr>
<tr><td>3</td><td>1,440</td><td>750</td></tr>
<tr><td>5</td><td>2,400</td><td>930</td></tr>
</tbody>
</table>

<p>A draft is 90 credits and the 1080p final is 480. One attempt costs about 19 percent more with a draft. Two attempts cost 31 percent less. If 720p is enough for the job, it is 210 credits straight, with no draft needed.</p>

<p>If you bought a plan with the free drafts between December 11 and 14, almost never avoid it: read the next section first. Everyone else should avoid it when they expect the first take to be the keeper. That is the part the launch coverage skipped, and it changes how I would budget a job.</p>

<p><a href="https://blog.segmind.com/seedance-2-5-draft-final-5-clips-tested-and-the-real-cost-math/" target="_blank" rel="noopener">Segmind ran the cost math on five clips</a> and published its API rates: about $0.1065 per second for the 480p draft and about $0.5876 per second for the 1080p final. The final is billed at the full 1080p rate. The draft is an extra charge on top, not a discount on the final. On their four second example, draft plus final came to $2.78 against $2.35 for rendering straight to 1080p. That is roughly 18 per cent more.</p>

<p>The saving only appears when you re-roll. Their break-even is 1.22 takes, which in practice means the second attempt. At two takes the draft route cost $3.20 against $4.70. At five takes, $4.48 against $11.75. The 77 per cent figure ByteDance quoted is real, and it describes twenty drafts, not one.</p>

<p>So the rule is the same one a set runs on. You rehearse the hard scene, not the easy one:</p>

<ul>
  <li><strong>Skip the draft on shots that rarely miss.</strong> A locked-off product, a slow push on a still subject, a one-beat insert. If you would bet on the first take, go straight to the resolution you need.</li>
  <li><strong>Skip it when the deliverable is 720p.</strong> The final pass of Draft Mode exists to reach 1080p. If the clip is going to social and will be recompressed on upload, a direct 720p render is cheaper than a draft and a final you did not need.</li>
  <li><strong>Skip it if you cannot finalize within seven days.</strong> After that window the draft is no longer renderable and the draft money is gone.</li>
  <li><strong>Use it when the blocking is hard.</strong> Two beats and a turn, a subject that has to hit a mark, thirty seconds with an event in the middle. That is where you will re-roll, and from the second take on every draft is saving you money.</li>
</ul>

<h2>Is Seedance 2.5 free now?</h2>

<p>No, and the one offer that came close is over. From December 11 to 14, 2026, Higgsfield sold plans with 365 days of free 480p drafts. The finished clip was never free. If you bought in that window, this section is for you. If you did not, the draft is billed at the normal 480p rate.</p>

<p>What <a href="https://higgsfield.ai/pricing" target="_blank" rel="noopener">the same page</a> advertised on December 16 is a different thing: 30 days of unlimited Seedance 2.5 on the annual Scale plan, or 7 days on the monthly one. That is unlimited inside a paid plan, for a window. Read the resolution and length limits on the plan card before you count on it.</p>

<p>The whole money-trap argument above rests on one number: the draft was billed on top of the final. Segmind measured a single draft plus a single final at about 18 per cent more than rendering straight to 1080p. If the draft costs zero, that premium disappears. A draft plus a final then costs exactly what the final costs, and every extra draft is free rehearsal. For an account with the offer, Draft Mode stops being a trap and becomes the default way to shoot.</p>

<p>What stays paid, and what to check before you count on it:</p>

<ul>
  <li><strong>The final is full price.</strong> The 1080p or 4K pass is billed at the normal rate for its resolution and length. Free drafts make the rehearsal free, not the master.</li>
  <li><strong>It is tied to a plan bought in the sale window.</strong> The pricing page schedules the offer from December 11 to December 14, 2026 (UTC). Read which plans include the 365 days, and the parallel limit, on the plan card itself before you pay.</li>
  <li><strong>Drafts are 480p, up to 30 seconds.</strong> Judge timing, blocking and sound on them, never texture.</li>
  <li><strong>The seven-day rule still applies.</strong> A free draft you do not finalize within seven days costs you nothing, but the take is gone.</li>
  <li><strong>Region.</strong> Higgsfield's changelog lists Draft Mode in all regions except the US. The announcement does not change that, so check your account before you plan a job around it.</li>
</ul>

<p>The new routine for an account with free drafts, ready to copy:</p>

<pre><code>1. Beat sheet first: one line per beat, with the second it should land.
2. Draft at 480p until timing, blocking and sound are right. Drafts are free: re-roll freely.
3. Pick one take. Finalize it within 7 days.
4. Finalize at the resolution you deliver: 720p social, 1080p or 4K only for the full-width shot.
5. Never re-roll the final. If the final is wrong, go back to step 2.</code></pre>

<h2>Seedance 2.5 or 2.6 for rehearsing?</h2>

<p>2.5, on what is published today. BytePlus, ByteDance's cloud outside China, lists 480p on Seedance 2.5 at $0.103 a second. On Seedance 2.6 and 2.6 Flash the same column reads "Not supported". The cheapest rehearsal in the new family is Flash at 720p, at $0.160 a second, and it is a different model from the one that makes the final.</p>

<p>Dreamina, ByteDance's own app, says its 2.6 will keep a 480p draft. So check your platform when it arrives. The full comparison is in <a href="/blog/seedance-2-6-price-length-what-bytedance-published/">the piece on what Seedance 2.6 costs</a>.</p>

<h2>What is the cheapest way to use Seedance 2.5?</h2>

<p>People ask this more than anything else about the model, usually with the word "free" attached, so here is the honest version. On December 16 I found no free route to a finished 1080p Seedance 2.5 clip. Higgsfield's pricing page notes that Dreamina's free account refreshes a small daily credit balance that does not cover one 1080p clip, and that Higgsfield's own unlimited Seedance 2.5 window, on its Scale plan, runs at 720p.</p>

<p>The cheap way is not a coupon. It is a routine: draft at 480p for 24 credits, deliver social work at 720p for 56, and pay the 128 for 1080p only on the shot that will be seen at full width. Check the numbers on the pricing page before you plan a month around them, because they have already changed once since August.</p>

<h2>Is native 1080p worth it now?</h2>

<p>When you re-roll, Draft Mode removes most of the argument against native 1080p that I made above. The expensive part was never the final render. It was paying 1080p prices for every failed attempt on the way to it. When the attempts cost 480p money and only the keeper costs 1080p money, a native master becomes something you can budget for on a real job.</p>

<p>It does not remove all of it. Seedance 2.5 at 1080p is still expensive, and on most paid work my own routine is still to run 720p and upscale afterwards, because the social deliverables that make up most of the volume get recompressed on upload anyway. Draft Mode changes the call for the one shot that has to hold up at full width on a good screen. That is where the extra spend is now easy to defend, and the split by deliverable in the list above still stands.</p>

<p>Official pages, if you want to run it yourself: the <a href="https://higgsfield.ai/creator-hub/changelog" target="_blank" rel="noopener">Higgsfield changelog entry for Draft Mode</a>, the <a href="https://higgsfield.ai/seedance-2.5" target="_blank" rel="noopener">Seedance 2.5 model page on Higgsfield</a>, and the <a href="https://comfyui-wiki.com/en/news/2026-09-25-seedance-2-5-draft-mode" target="_blank" rel="noopener">ComfyUI notes on the draft node</a>. For the prompt side, the method is in <a href="/blog/how-to-use-seedance-2-5-director-prompting-method/">my Seedance 2.5 prompting piece</a>.</p>

<h2>Seedance 2.5 Flash or Draft Mode: which is cheaper?</h2>

<p>They look like the same idea, a cheap low resolution pass before the expensive one, and they are not. The difference is what you keep.</p>

<p>Draft Mode keeps the take. The final pass reuses the draft's prompt, references, seed, duration and aspect ratio on the full model, so the composition and motion you approved at 480p are what you get at 1080p or 4K. You pay for the draft and then pay full price for the final, which is why a single take costs about 18 per cent more than going straight to the final.</p>

<p>Flash keeps the idea. It is a separate, lighter model. Higgsfield's changelog says the same prompt and references can be reused in Seedance 2.5 for the final, which means the final is a new generation, not your preview rendered bigger. The motion you liked in Flash is a strong hint of what the full model will do, not a promise.</p>

<p>So the split by job is simple:</p>

<ul>
  <li><strong>Use Flash to choose between ideas.</strong> Several framings, several camera moves, several versions of one beat. You are deciding what the shot is, and you will rewrite the prompt anyway.</li>
  <li><strong>Use Draft Mode to lock a take.</strong> You know what the shot is and you need the version with the right timing to survive into the master. That only works if the final reuses the same seed, which is what Draft Mode does.</li>
  <li><strong>Skip both on a shot that rarely misses.</strong> The money-trap math above still applies when you pay for drafts: one take, no re-roll, render straight to the resolution you deliver. With free drafts, a draft before even the easy shot costs nothing.</li>
</ul>

<p>Flash now has a number. Higgsfield's estimator quoted 150 credits for 30 seconds at 720p on December 16, against 210 for the full model at the same size. A 480p draft is still cheaper than both, at 90.</p>

<section class="article-note note-sources">
<h2>Sources and verification</h2>
<p>Facts verified August 16, 2026. Higgsfield changelog (higgsfield.ai/creator-hub/changelog), entry dated August 14, 2026, verbatim: "Seedance 2.5 now generates in 1080p on Higgsfield, in early access. It's included with Plus plans and above." Free trial, verbatim from the same entry: "Five 1080p generations, up to 20 seconds each, over 24 hours. No charge, card verification only." Independently corroborated by Alvaro Cintas on X (post dated August 14, 2026, stating Higgsfield is currently the only place to generate Seedance 2.5 in full HD and that new users get free generations for zero credits) and by third-party coverage at clipdance.ai and ugccopilot.ai noting that prior Higgsfield unlimited windows for Seedance 2.5 ran at up to 720p. JSFILMZ (120,000 subscribers) published "Seedance 2.5 1080p Update: Higgsfield Review &amp; Quality Test" on August 14, 2026, confirming the rollout date from a third party. Native generation resolutions of 480p and 720p, and credit costs of 52 credits for 8 seconds at 720p and 24 credits for 8 seconds at 480p, come from Higgsfield's own published pricing page. Seedance 2.5 base specification (30-second single native pass, up to 50 references, region-level editing, audio generated in the same pass) was verified for an earlier article on August 9, 2026 against BytePlus, Morphic, XenoSpectrum, kie.ai and Higgsfield's model page. No claim is made here about model benchmarks or rankings. Update verified September 28, 2026: Draft Mode launch on the Seedance 2.5 API on September 22 reported by PANews and Phemex citing Volcano Engine; Higgsfield changelog entry dated September 23, 2026, verbatim: "1080p final: run the selected draft's prompt, references, seed, aspect ratio, and duration on Seedance 2.5," with the availability note "all regions except the US, where the model is unavailable on the provider's side." The 7-day renderable window and the seed-locking requirement come from comfyui-wiki.com (September 25, 2026) and Picsart's Draft Mode explainer; the "up to 77%" saving is ByteDance's estimate as reported by Picsart and AlphaSignal. 1080p availability on Picsart, OpenArt and ComfyUI confirmed on their model pages. Update verified November 11, 2026: current credit costs (24, 56 and 128 credits for eight seconds at 480p, 720p and 1080p), the Dreamina free balance and the 720p unlimited window on the Scale plan come from Higgsfield's Seedance 2.5 pricing page, dated October 20, 2026. Per second rates, the 18 per cent premium on a single take, the 1.22 take break-even and the two and five take totals come from Segmind's cost test dated October 2, 2026, which measured its own API, so other platforms may differ. No generation was run for this update. Update verified November 28, 2026: 4K in standard generation, Extend Video and Draft Mode (November 11) and Seedance 2.5 Flash at 480p or 720p (November 12), both not available in the US, from Higgsfield's changelog read on this date; 4K Seedance 2.5 also listed in OpenArt's Black Friday pricing comparison. Ten-second costs of 30 credits (480p) and 70 credits (720p) from Higgsfield's pricing page, updated November 10, 2026. No Flash credit price was published on that page. Update verified December 11, 2026: "365 days of Unlimited Seedance 2.5 Draft Mode", 480p drafts for 0 credits up to 30 seconds and a 1080p finish, from Higgsfield's official X post dated December 11, 2026; the sale scheduled from 2026-12-11T00:00Z to 2026-12-14T00:00Z under the offer name "seedance_draft_365" read from the code of Higgsfield's pricing page on this date. Which plans include it was not readable outside a logged-in browser and is not stated here. The changelog had no entry for the offer yet (latest entry December 4). No generation was run for this update. Update verified December 16, 2026: the sale window ended on December 14 and the offer name no longer appears in the pricing page code; the move of Draft Mode into the Quality setting is in <a href="https://higgsfield.ai/creator-hub/changelog" target="_blank" rel="noopener">Higgsfield's changelog</a>; 90, 210 and 480 credits for 30 seconds at 480p, 720p and 1080p, and 150 for Flash at 720p, come from Higgsfield's cost estimator, and the attempts table is arithmetic on those quotes; Seedance 2.5 and 2.6 API prices from <a href="https://docs.byteplus.com/en/docs/ModelArk/1544106" target="_blank" rel="noopener">BytePlus ModelArk pricing</a>, last updated the same day. No generation was run for this update.</p>
</section>
