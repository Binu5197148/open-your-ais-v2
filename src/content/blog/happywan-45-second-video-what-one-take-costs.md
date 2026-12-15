---
id: "art-206"
title: "Don't Run a HappyWan Take Without This"
description: "HappyWan makes 45 seconds of video with sound in one request. The three defaults that set the bill, the official price per second, and a sheet to copy first."
pubDate: "2026-12-09"
updatedDate: "2026-12-15"
toolVersion: "2026-12"
category: "AI"
tags:
  - "HappyWan"
  - "Alibaba"
  - "Higgsfield"
  - "AI Video"
  - "Pricing"
  - "Directing"
heroImage: "https://images.unsplash.com/photo-1758771816404-d4de53a775fc?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwzfHxhbmFsb2clMjBmaWxtJTIwcGhvdG9ncmFwaHklMjBncmFpbnxlbnwxfDB8fHwxNzk2ODExNTk2fDA&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "7 min read"
---

<p><em>Updated December 15, 2026. HappyWan is no longer the only model with a 45 second take: Kling 4.5 Preview reached the same length on December 14. There is a new section comparing the two, and Higgsfield's credit price for HappyWan, which its page did not print, is now here as quoted by its cost estimator. Nothing was generated for this update.</em></p>

<p>HappyWan is Alibaba's new video model, and the number attached to it everywhere is 45. One request returns up to 45 seconds of video with sound, where Wan 3.0 stopped at 30. Alibaba Cloud's API reference for it is dated December 8, 2026, and Higgsfield, the hub I work in, put it live the same week under the line "HappyWan, formerly Black Falcon."</p>

<p>This is a reading of two sets of official pages, opened on December 9, 2026: Alibaba Cloud's API reference and price list, and Higgsfield's model page. I have not generated anything with HappyWan, so nothing below is a test result. I read these pages the way I read a supplier's quote before a job, looking for what is switched on when nobody chooses.</p>

<p>Everyone is repeating the 45. The part I would read twice is what the model does when you leave a field empty.</p>

<h2>What is HappyWan?</h2>

<p>One model that does five jobs: text to video, image to video from a first frame, a last frame or both, reference to video, video editing and video extension. Alibaba's reference calls it All-in-One. The output runs from 2 to 45 seconds at 24 frames per second, in 480p, 720p or 1080p, in six aspect ratios from 21:9 to 9:16.</p>

<p>The other big number is 70. A single request takes up to 50 reference images, 10 reference videos and 10 audio clips. The videos together cannot pass 45 seconds, and neither can the audio. In the prompt you call each file by its order: Image 1, Video 1, Audio 1.</p>

<p>About the names. Black Falcon was the code name the model carried while it was tested anonymously on Higgsfield Arena, a board where people vote between two clips without knowing who made them. Higgsfield's page says so in plain words. "Wan 4.0" is a label that went around before the launch. Alibaba's API reference does not use it once. If you searched for either name, this is the model.</p>

<p>And there is nothing to download. Neither page mentions weights. It is an API and a hosted tool, which continues what I wrote when <a href="/blog/wan-3-0-ships-closed-open-line-stopped-at-2-2/">Wan 3.0 shipped closed</a>.</p>

<h2>The three defaults that spend your money</h2>

<p>These are from the request body in Alibaba's reference. The middle column is what happens if you say nothing.</p>

<table>
<thead>
<tr><th>Field</th><th>Default</th><th>What that means</th></tr>
</thead>
<tbody>
<tr><td>duration</td><td>-1, "intelligent duration mode"</td><td>The model decides the length from your prompt and files, anywhere from 2 to 45 seconds</td></tr>
<tr><td>resolution</td><td>1080P</td><td>The most expensive of the three tiers</td></tr>
<tr><td>audio</td><td>true</td><td>Sound comes with the clip. The price is the same with it on or off</td></tr>
</tbody>
</table>

<p>Put the first two together. A request with nothing but a prompt can come back as 45 seconds at 1080p. At Alibaba's list price in the Singapore region, 20 cents a second, that is 9 dollars for a take whose length you did not choose.</p>

<p>Nine dollars is not a scandal. But almost no shot is approved on the first take, and a long take has always been the expensive kind for a plain reason: a mistake at second 40 throws away the 39 good seconds before it. That arithmetic is as old as film. Now it has a price per second printed next to it.</p>

<h2>What does HappyWan cost?</h2>

<p>Alibaba Cloud's price list, Singapore region, read on December 9, 2026. Prices are per second of output video.</p>

<table>
<thead>
<tr><th>Model</th><th>480p</th><th>720p</th><th>1080p</th><th>45 seconds at 1080p</th></tr>
</thead>
<tbody>
<tr><td>happywan (standard)</td><td>$0.05</td><td>$0.10</td><td>$0.20</td><td>$9.00</td></tr>
<tr><td>happywan-prime (fast)</td><td>$0.068</td><td>$0.14</td><td>$0.28</td><td>$12.60</td></tr>
</tbody>
</table>

<p>Three lines on that page change a budget more than the table does.</p>

<p><strong>Fast costs more.</strong> The reference describes happywan-prime as the version that finishes sooner with the same capabilities. The price list puts it about 40 percent above the standard model per second of output. Speed is a line item, so decide whether the job is late enough to pay for it.</p>

<p><strong>Input video is billed too.</strong> The rule is written out: "Both input videos and output videos are billed by video seconds." On the standard model the input rate is the same as the output rate. So an edit of a 45 second clip at 1080p pays for the clip twice, 45 seconds in and about 45 seconds out, which is 18 dollars. A new take was 9. If only five seconds are wrong, cut those five seconds out, send them alone, and the same fix is 2 dollars.</p>

<p><strong>There is no free quota.</strong> The page says the HappyWan models "have no free quota in all regions." The one mercy on it is that failed requests are not charged.</p>

<p>Higgsfield charges in credits, and its page prints no number for HappyWan. It says the cost depends on length and resolution and is shown before you generate. On a hub, that figure on the button is the quote. Read it every time.</p>

<p>I asked its cost estimator on December 15 for a full 45 seconds in 16:9. The answer was 45 credits in 480p, 90 in 720p and 180 in 1080p, which is 1, 2 and 4 credits a second.</p>

<h2>HappyWan or Kling 4.5 for a 45 second take?</h2>

<p>Same length, different tools. These are Higgsfield's numbers on December 15, for the full 45 seconds.</p>

<table>
<thead>
<tr><th></th><th>HappyWan</th><th>Kling 4.5 Preview</th></tr>
</thead>
<tbody>
<tr><td>480p</td><td>45 credits</td><td>45 credits, as a draft</td></tr>
<tr><td>720p</td><td>90 credits</td><td>not offered</td></tr>
<tr><td>1080p</td><td>180 credits</td><td>112.5 credits</td></tr>
<tr><td>Reference images, video, audio</td><td>yes</td><td>no, only first and last frame</td></tr>
<tr><td>Edit or extend a clip</td><td>yes</td><td>no</td></tr>
</tbody>
</table>

<p>Kling is cheaper at 1080p, and its 480p draft can be turned into the 1080p version of the same clip. HappyWan takes your character and your product as references. If the person in the shot has to be a specific person, that row decides it before the price does. When the Kling draft pays off and when it does not is worked out in <a href="/blog/kling-4-5-preview-draft-mode-cost/">the piece on Kling 4.5 Draft Mode</a>.</p>

<h2>How do you use HappyWan, and is there a free way?</h2>

<p>I could confirm two doors on official pages.</p>

<ol>
<li><strong>Higgsfield.</strong> Open the video generator, choose HappyWan, add the prompt and the references, generate. Higgsfield's own answer on price of entry: new accounts get 10 free credits that cover earlier Wan models, and HappyWan is on paid plans.</li>
<li><strong>Alibaba Cloud Model Studio, by API.</strong> Three model names: <code>happywan</code>, <code>happywan-prime</code> and <code>happywan-prime-us</code>. One thing that will cost a developer an afternoon: the reference says HappyWan is called only through a workspace-specific address, that the usual DashScope address is not supported, and that the model, the address and the key must belong to the same region.</li>
</ol>

<p>So, free: not through either door on the day I read them. If a video promises unlimited free HappyWan, treat it as somebody's trial credits until the service's own page says otherwise.</p>

<p>Before the first request, copy this and fill it in. Every line comes from the two Alibaba pages.</p>

<pre><code>HAPPYWAN, SET THESE BEFORE YOU SEND
(Alibaba Cloud Model Studio reference and price list, read 2026-12-09)

model: happywan, standard, $0.05 / $0.10 / $0.20 per second
model: happywan-prime, faster, $0.068 / $0.14 / $0.28 per second out
duration: 2 to 45. Default -1, the model picks the length
resolution: 480P, 720P, 1080P. Default 1080P, the dearest
audio: true or false. Default true, same price either way
ratio: adaptive, 21:9, 16:9, 4:3, 1:1, 3:4, 9:16
watermark: default false

REFERENCES
up to 50 images, 10 videos, 10 audio clips
videos 45 s in total, audio 45 s in total
name them Image 1, Video 1, Audio 1 in the prompt

BILLING
input video seconds plus output video seconds
an edit pays for the clip twice, so trim before you edit
failed requests are not billed. No free quota

AFTER
the video link lasts 24 hours. Download it the same day</code></pre>

<h2>How I would shoot with it</h2>

<p>Not as a 45 second button. As a long take, which is a different decision.</p>

<p><strong>Type the duration. Always.</strong> How long a shot lasts is a directing decision. Leaving it at -1 hands that decision to the model before anyone has seen a frame. I made the same argument about multi-shot in <a href="/blog/ltx-2-5-multi-shot-the-model-is-making-your-cut/">the piece on LTX 2.5</a>, and it applies here with a meter running.</p>

<p><strong>Rehearse at 480p.</strong> A full 45 seconds at 480p is $2.25. Blocking, rhythm and where the camera ends up can be judged small. I do not know yet how closely a 480p pass predicts the 1080p one on this model, and that is the first thing I would check before trusting the method.</p>

<p><strong>Ask if the scene wants one take.</strong> In advertising film a 45 second shot without a cut is rare and deliberate. Most of the time three shots of eight seconds say more than one of 45, cost less to redo, and leave the cut with you.</p>

<p><strong>Consider 720p for anything headed to a phone.</strong> It halves the bill. It is how I already run Seedance 2.5, at 720p with an upscale after, for the reasons in <a href="/blog/seedance-2-5-1080p-what-the-resolution-upgrade-costs/">the piece on what 1080p costs</a>.</p>

<p><strong>Download the same day.</strong> The reference gives the result link 24 hours. After that the take exists only if you saved it.</p>

<p>The model can hold 45 seconds now. Somebody still has to know why the shot is 45 seconds and not 12.</p>

<section class="article-note note-sources">
<h2>Sources and verification</h2>
<p>Read December 9, 2026, with the Higgsfield credits and the Kling comparison added December 15. This is a documentary analysis. No video was generated for this article, and every number is the publisher's own.</p>
<ol>
<li>Modes, 2 to 45 seconds, 24 fps, 70 reference inputs and their limits, model names, the defaults for duration, resolution, audio, ratio and watermark, the workspace address rule and the 24 hour result link: <a href="https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference" target="_blank" rel="noopener">Alibaba Cloud Model Studio, HappyWan video generation API reference</a>, last updated December 8, 2026.</li>
<li>Price per second for happywan and happywan-prime in the Singapore region, the billing of input video, no free quota and no charge for failed requests: <a href="https://www.alibabacloud.com/help/en/model-studio/model-pricing" target="_blank" rel="noopener">Alibaba Cloud Model Studio, model pricing</a>. The dollar totals for 45 seconds, the edit example and the 40 percent figure are my arithmetic on those rates.</li>
<li>Availability on Higgsfield, paid plans, the 10 free credits, Black Falcon as the code name on Higgsfield Arena and the 30 second limit of Wan 3.0: <a href="https://higgsfield.ai/happy-wan" target="_blank" rel="noopener">Higgsfield, HappyWan model page</a>.</li>
<li>Kling 4.5 Preview length, inputs and draft: <a href="https://kling.ai/release-note/release-notes/Kling_4_5_Preview" target="_blank" rel="noopener">Kling, 4.5 Preview release note</a>. Its credit price: <a href="https://higgsfield.ai/blog/kling-4-5-on-higgsfield" target="_blank" rel="noopener">Higgsfield, Kling 4.5 guide</a>.</li>
<li>For the three names in one place, an independent summary that reaches the same facts from the same primary pages: <a href="https://www.yottalabs.ai/post/black-falcon-happywan-wan-4-0-specs-pricing" target="_blank" rel="noopener">Yotta Labs, Black Falcon, HappyWan, and Wan 4.0</a>.</li>
</ol>
</section>
