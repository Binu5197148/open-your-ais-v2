---
id: "art-090"
title: "Don't Buy Topaz Video Until You Run This Test"
description: "Topaz Video AI has no free plan and costs $59 a month. How to upscale a clip or an edit, where the model drifts between frames, and the test to run first."
pubDate: "2026-03-15"
updatedDate: "2026-12-12"
toolVersion: "2026-12"
category: "Tools"
tags:
  - "Topaz Video AI"
  - "AI Upscaling"
  - "Archival Footage"
  - "Post Production"
  - "Video Restoration"
  - "4K"
heroImage: "https://images.unsplash.com/photo-1716895821588-cd274a682930?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwyfHxhbmFsb2clMjBmaWxtJTIwcGhvdG9ncmFwaHklMjBncmFpbnxlbnwxfDB8fHwxNzc2NzI0MjcyfDA&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "8 min read"
---

<!-- Refresh 2026-11-25 (guardiao): pricing page reread in a browser; Topaz Studio list price now $499 a year (was $399), Black Friday first year $299; Topaz for Web Video $29 a month with Starlight Fast 3 and Astra 2. New H2 answering "how to use Topaz Video AI" with a step list. Title from vidIQ (score 94). -->

<p><em>Updated December 12, 2026. The Black Friday price is gone. Topaz's <a href="https://www.topazlabs.com/pricing" target="_blank" rel="noopener">pricing page</a>, read today, lists Topaz Studio at $499 a year or $79 a month, with 300 cloud video credits a month. Topaz Video on its own is $59 a month or $299 a year and now shows 25 cloud video credits a month. The browser version, Topaz for Web Video, is $29 a month or $299 a year with 200 credits. Starlight Precise 2.6 is still the local flagship. The page still names no free plan and no trial. A new section below covers upscaling a finished edit, the question people now ask after "how do I use it". Still a reading of Topaz's own pages, not a new test.</em></p>
<p><em>Updated November 25, 2026. The pricing page moved again. The plan it now puts first is Topaz Studio, the bundle with every app: list price $499 a year, up from $399 in October, sold at $299 for the first year during the Black Friday sale. Topaz Video on its own is $59 a month, cancel anytime, and the page's plan data still lists it at $299 a year, which means that while the sale runs the whole bundle costs the same as Video alone. The browser version, Topaz for Web Video, is $29 a month with 200 cloud video credits and now lists Starlight Fast 3 and Astra 2, a creative upscaler. Starlight Precise 2.6 is still the local flagship. A new section below walks through how to use it on a clip. Still a reading of Topaz's own pages, not a new test.</em></p>
<p><em>Updated October 21, 2026. Prices were reread on Topaz's <a href="https://www.topazlabs.com/pricing" target="_blank" rel="noopener">pricing page</a> today: Topaz Video alone is $299 a year, the Pro license for companies above one million dollars in revenue is $699, and Topaz now sells a Topaz Studio bundle with every app for $399 a year, offered at $199.50 for the first year at the time of writing. The model list moved too: Starlight Precise 2.6 replaced 2.5 in Topaz Video 1.7. This update also corrects how the article described Magnific, and softens a claim that Topaz "doesn't hallucinate". It is a reading of Topaz's documentation, not a new test.</em></p>
<p><em>Updated 9 September 2026. Two things changed since this was first published, and both cost money. Topaz dropped the "AI" from the product name, so what you download today is called Topaz Video. And the buy-it-once perpetual license is gone for new buyers. It is a subscription now. Everything below about models, settings and where the thing fails still holds.</em></p>

<h2>The Archival Footage Problem Is Older Than AI</h2>
<p>Every producer has been in this situation at least once. A client wants to include archival footage in a brand film: founders at the company's first office, early product footage, a milestone event from ten years ago. The footage exists. The resolution is 720p on a good day, often interlaced, sometimes transferred from tape with field-order problems. It needs to appear alongside 4K production footage in a coherent edit.</p>
<p>Before AI upscaling, the solutions were: accept the footage as stylistically different (sometimes works, often feels like a quality step-down), do a film grain overlay to visually unify resolutions (a workaround, not a solution), or reshoot the story with contemporary footage (expensive, often impossible). Most of the time, the archival footage got used anyway and the quality disparity was managed with editing choices that minimized its screen time.</p>
<p>Topaz Video AI changed this math, and its 2026 model lineup represents the matured version of that change.</p>

<h2>What Topaz Video Does to a Frame</h2>
<p>Topaz Video AI is a standalone application and plugin for Premiere, Final Cut, and Resolve that applies AI enhancement to existing video footage. The AI models are trained to analyze low-resolution frames and reconstruct detail that was lost or never fully captured, filling in what the original footage should have shown based on the visual context of each scene.</p>
<p>The key distinction in the 2026 lineup is between restoration and enhancement. Restoration models ask: "What did this originally look like?" They attempt to recover detail that was present in the source but compressed, degraded by interlacing, affected by noise, or softened by the camera's sensor limitations. Enhancement models ask: "What could this look like at higher resolution while preserving the original's visual identity?" The distinction matters for commercial work because a client's archival footage often needs to be recognized as authentic. You can't hallucinate detail that changes the visual record of real events.</p>

<h2>The 2026 Model Update: Aion for Frame Interpolation</h2>
<p>The flagship 2026 addition is Aion, Topaz's new model for frame interpolation, the process of generating new frames between existing frames to increase a video's frame rate or create smooth slow motion from footage that wasn't shot at a high frame rate. Aion specifically addresses two problems that plagued earlier interpolation models: tiling artifacts that appear when the model processes different regions of a frame independently, and motion handling failures in complex, high-motion sequences.</p>
<p>For commercial work, frame interpolation matters in specific situations: archive footage shot at 25fps being incorporated into 60fps social content, slow-motion extensions from standard-speed footage, and stabilization of handheld shots where frame duplication creates judder. Aion handles large motions and high resolutions (4K+) with significantly fewer of the artifacts that made earlier interpolation tools obvious to any viewer paying attention to motion quality.</p>

<h2>The Topaz vs. Magnific Distinction</h2>
<!-- Correction 2026-10-21: Magnific was described as an image upscaler. It is a hub of AI models, like Higgsfield, and its upscalers are one part of it. -->
<p>A confusion worth clearing up: Topaz Video AI and Magnific are different kinds of product. Magnific is not one upscaler. It is a hub that runs many image and video models under one account, the same way Higgsfield does, and it is a hub I use. Its creative upscalers are generative: they imagine what higher-resolution detail would look like. That is closer to image generation than restoration, which is why the output can be visually stunning but sometimes invents details that weren't in the original. For archival footage in commercial production, that is a liability. You cannot have an AI model add detail to footage of real events that wasn't actually there.</p>
<p>Topaz's restoration models are built the other way: to recover what was present, not to generate what could be present, and that faithfulness to the source is exactly what commercial and documentary work requires. One caution the March version left out. Starlight, Topaz's flagship family, is itself a diffusion model, and Topaz users report frame-to-frame inconsistency on <a href="https://community.topazlabs.com/t/starlight-precise-2-6-inconsistency-between-frames/105325" target="_blank" rel="noopener">Starlight Precise 2.6</a> in its own forum. "It restores, it never invents" is the goal, not a guarantee. Check faces, text and logos frame by frame on anything a client will recognise.</p>
<p>Choosing between them is straightforward: if your source is real-world footage that must be recognized as authentic, Topaz. If your source is AI-generated imagery that you want to enhance with additional detail, Magnific becomes more relevant.</p>

<h2>The Workflow in Commercial Practice</h2>
<p>A typical archival upscaling workflow for commercial production: export the archival clips at their native resolution from the edit, run them through Topaz Video AI as a batch job, review the upscaled output against the 4K production footage in the timeline, adjust denoising and sharpening parameters if the result is over-processed or under-processed, and reintegrate. The batch processing time depends on clip length and target resolution. For a two-minute edit with three archival sequences, expect 20-40 minutes of processing time on current hardware. The manual intervention is minimal once you have your processing settings dialed in for a particular footage type.</p>
<p>The Premiere plugin integration means you can trigger the processing from within the NLE rather than working with a separate application and re-importing files. For productions with multiple archival sequences requiring individual treatment, the round-trip time adds up. The standalone application approach is often faster for batch processing at the cost of a slightly more complex file management workflow.</p>

<p>One thing nobody warns you about until the drive fills up: upscaling multiplies file size, not just resolution. A two minute archival sequence that arrived as a few hundred megabytes can leave the render as several gigabytes of ProRes, and if you are delivering multiple versions the total climbs fast. Before you start a batch, it is worth knowing what the output will actually weigh. I built a <a href="https://axenworks.com/" target="_blank" rel="noopener">video storage and recording time calculator</a> for exactly this, with the <a href="https://axenworks.com/prores-file-size-calculator/" target="_blank" rel="noopener">ProRes data rates</a> taken from Apple's own published figures rather than guessed.</p>

<h2>How Do You Use Topaz Video AI to Upscale a Clip?</h2>
<p>The order below is the one that keeps a client's archive honest. Model names change between releases, so read the model list in your installed version before following any guide, this one included.</p>
<ol>
<li>Export the clip from your edit at its native resolution and frame rate, with handles. Never feed Topaz a file your NLE already scaled up.</li>
<li>If the source is interlaced tape, deal with the fields first, with a deinterlacing model or in your NLE, so the combing is not upscaled along with the picture.</li>
<li>Pick the model by the question it answers. For real footage that must stay true, start with a restoration model such as Starlight Precise or Proteus. Leave creative upscalers like Astra for AI-generated material, where invented detail is not a lie about a real event.</li>
<li>Set the output to the resolution of your timeline, not the largest the app offers. A 4K master needs 4K, and going further only multiplies render time and file size.</li>
<li>Preview five seconds on the hardest part of the shot: a face, a sign, a fast pan. If the text changes shape or the face changes person, change the model before you render the whole clip.</li>
<li>Render to an intermediate codec like ProRes, cut it against your camera footage, and only then run the batch.</li>
</ol>
<p>If you are on the browser version, the same order applies. The difference is that every render spends cloud credits, so the five second preview is also the step that saves money.</p>

<h2>How Do You Upscale an Edit in Topaz Video?</h2>
<p>Decide first whether you are upscaling shots or a master. They are different jobs and they fail in different ways.</p>
<p>Upscaling a finished edit is one long render of one file. It is simple, and it is where frame drift costs the most, because a model that wanders between frames will wander across your cuts too, and a cut is exactly where an eye looks for a change. Upscaling the shots before the edit takes more renders, but each shot gets its own settings, and a shot that comes back wrong is one shot to redo, not the whole film.</p>
<p>The order I would use for AI generated material, the same logic as rendering at 720p and bringing it up later:</p>
<pre><code>1. Lock the cut at the low resolution first. Do not upscale
   anything that might still leave the timeline.
2. List the shots that survived. Only those get upscaled.
3. Export each one as a clean, high quality file, no titles,
   no grade baked in, handles of a few frames on each side.
4. Run the test at the end of this page on the
   hardest shot. Pick the model there, not on the easy one.
5. Upscale the rest with the same model and settings.
6. Relink in the editor, then grade, then titles, at the
   final resolution.</code></pre>
<p>If you only have the master, upscale it, but watch every cut point at full speed before you deliver. That is where it shows.</p>

<h2>Where It Doesn't Work</h2>
<p>Topaz Video AI is not a solution for every archival footage problem. Extremely degraded tape transfers with significant signal corruption (dropout artifacts, color bleed, sync damage) produce inconsistent results because the restoration model is working from source data that doesn't have a coherent reference for what the scene should look like. Footage shot with a very narrow depth of field where focus is critically soft produces mixed results depending on the model and settings. And footage that is historically significant in ways where any alteration of the visual record would be inappropriate should be presented as-is, regardless of the technical capability to upscale.</p>
<p>Two failures show up on exactly the footage people bring to it. Text and logos: signage, lower thirds and product labels in old footage can come back with letters that are sharper but wrong, which is why "upscale without text imperfections" is one of the most searched Topaz questions. Mask the text and treat it separately, or rebuild it as a graphic. And faces at small sizes: a face that is twenty pixels tall in the source has to be guessed, and a guessed face on a real founder is a problem no setting fixes.</p>
<p>For the standard commercial production archival case (brand history footage, event documentation, early product shots) it works well and the quality improvement is substantial enough to change editorial decisions about how much archival material to include.</p>
<h2>Is It Worth $299 a Year?</h2>
<p><em>The paragraph below was written with the October 21 pricing. The November 25 numbers are in the note at the top.</em></p>
<p>That is the number that matters now, because the one-time purchase is no longer on the table for new buyers. On October 21, 2026 the pricing page reads: Topaz Video at $299 a year; Topaz Video Pro at $699 a year, which you need for full commercial rights if your company bills more than one million dollars a year; and Topaz Studio, the bundle with Video, Photo, Gigapixel and the web and mobile apps, at $399 a year, discounted to $199.50 for the first year while that offer runs. The page also lists annual-billed-monthly and monthly options; in September those were $39 and $59 a month, and they were not reconfirmed for this update. Check the current numbers yourself before you buy, because this is the part of the product that has moved most.</p>
<p>My honest answer depends on one question: do you generate footage, or only receive it?</p>
<p>If archival work lands on your desk twice a year, take a monthly plan, run the job, cancel. That is what the monthly plan is for and there is no shame in using it that way.</p>
<p>If you generate video with AI, the math is different and it favors the subscription. I render at 720p on purpose, because the 1080p tier of the model I use is expensive enough to change what a project costs, and then I bring the frames up afterwards. The upscale is not a rescue in that workflow, it is a budget decision made at the start. Used that way the subscription pays for itself inside one job.</p>
<p>What you are renting, concretely, is the model library. Locally you get Starlight Precise (version 2.6 since Topaz Video 1.7), Proteus, Iris, Nyx, Rhea and Rhea XL, Artemis, Gaia, Theia, Apollo, Chronos, Aion, Themis, plus SDR to HDR and stabilization. There are cloud models too, Starlight Mini, Sharp, HQ and Fast, which matter when your machine is the bottleneck rather than the footage.</p>
<h2>Is There a Free Version of Topaz Video AI?</h2>
<p>No. There is no free plan, and the perpetual license is gone for new buyers. Whether you get a trial at all is unclear today: Topaz's product and pricing pages, read on October 21, 2026, do not mention one, and third-party guides disagree, some describing a watermarked trial and others saying there is no desktop trial at all. Keep four things apart: downloading the installer, holding a license, having a trial, and being able to export. The installer itself is free to download from Topaz, and its <a href="https://docs.topazlabs.com/topaz-video/download-and-install" target="_blank" rel="noopener">install documentation</a> links the latest installer directly and sends you to your Topaz account page for older versions you own. What the installer does not settle is what your account lets you export. So get it from Topaz, not from a mirror, sign in, and check the license or trial status the app and your account show you before you plan a job around it. The honest options are three: a monthly plan for a single job, the browser version, Topaz for Web Video, at $29 for a month (December 12 price), or whatever trial or refund terms Topaz shows you at checkout. Read them there, then run the test below inside that window.</p>

<h2>Before You Pay, Run This</h2>
<p>Four steps, in this order. They take an afternoon and they answer the question better than any review.</p>
<ol>
<li>Pull the worst clip in the batch, not the best one. The best clip always upscales well and tells you nothing.</li>
<li>Run it twice, once on a restoration model and once on enhancement, and cut both against your 4K master on a real timeline.</li>
<li>Watch it on the delivery screen, not your grading monitor. Social compression forgives things a broadcast master will not.</li>
<li>Check the file size before you commit the drive. Upscaling multiplies footage weight, and that cost arrives after you have already said yes.</li>
</ol>
<p>If step two already looks acceptable at 720p, you did not need the subscription and you just saved $299.</p>
<p>Plans and the current model list: <a href="https://www.topazlabs.com/topaz-video" target="_blank" rel="noopener">Topaz Video, official page</a>. If the file size question is the one biting you, I keep a <a href="https://axenworks.com/prores-file-size-calculator/" target="_blank" rel="noopener">ProRes file size calculator</a> that answers it before the render, not after.</p>

<p><em>Sources: <a href="https://www.topazlabs.com/topaz-video" target="_blank" rel="noopener">Topaz Labs, Topaz Video AI</a> | <a href="https://www.topazlabs.com/pricing" target="_blank" rel="noopener">Topaz Labs, Pricing</a> | <a href="https://community.topazlabs.com/t/topaz-video-1-7-0/104328" target="_blank" rel="noopener">Topaz Community, Topaz Video 1.7.0 release notes</a> | <a href="https://chasejarvis.com/blog/topaz-vs-magnific-best-ai-image-scaler/" target="_blank" rel="noopener">Chase Jarvis, Topaz vs Magnific: Which Is a Better AI Upscaler?</a> | <a href="https://curiousrefuge.com/blog/best-ai-image-upscalers-for-2026" target="_blank" rel="noopener">Curious Refuge, Best AI Image Upscalers for 2026</a></em></p>
