---
id: "art-222"
title: "MAGI-2: The 'Open' Weights You Can't Bill For"
description: "MAGI-2 opened its weights on December 29, and the license blocks paid work, even a company test. Which version you can bill, what it costs, and who to ask."
pubDate: "2026-12-30"
toolVersion: "2026-12"
category: "AI"
tags:
  - "MAGI-2"
  - "Sand AI"
  - "AI Video"
  - "Licensing"
  - "Higgsfield"
heroImage: "https://images.unsplash.com/photo-1777652062282-9b2985cd28d9?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHw1fHxiYW5rJTIwdmF1bHQlMjBkb29yJTIwZGFya3xlbnwxfDB8fHwxNzk4NjI1NzI4fDA&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "7 min read"
---

<p>MAGI-2 is now a free download, and you cannot use it on a paid job. Sand AI published the weights on December 29, 2026: a video model with 482 billion parameters that makes picture and sound together. The <a href="https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE" target="_blank" rel="noopener">license</a> that came with them asks for a separate written contract before any commercial use, with no minimum size. One client, one video, one dollar: same rule.</p>

<p>The word going around is "open". The door is open. Read what is written on it before you walk a client through.</p>

<p>Scope first. I read the license, the <a href="https://huggingface.co/sand-ai/MAGI-2" target="_blank" rel="noopener">model card</a>, the code repository and Higgsfield's terms on December 30, 2026. I did not run the model for this article, and I am a director, not a lawyer. This is a reading, and it ends with an email you can send.</p>

<h2>Can you use MAGI-2 for client work?</h2>

<p>It depends on which MAGI-2. Three different things carry almost the same name, and each one has its own rules.</p>

<table>
<thead>
<tr><th>What you use</th><th>Terms</th><th>Paid work</th></tr>
</thead>
<tbody>
<tr><td>MAGI-2, the weights from December 29</td><td>MAGI Model Community License v1.0</td><td>No, unless Sand AI signs a contract with you</td></tr>
<tr><td>MAGI-2 Preview, the smaller model from August</td><td>Apache 2.0</td><td>Yes, the license allows it</td></tr>
<tr><td>MAGI-2 or MAGI-2.5 inside Higgsfield</td><td>Higgsfield's terms, plus the model provider's usage policy</td><td>Yes by Higgsfield's terms, with the detail below</td></tr>
</tbody>
</table>

<p>So the tutorial that says "MAGI-2 is open, use it for anything" is mixing the first line with the second.</p>

<h2>What does the license count as commercial?</h2>

<p>More than you would guess. Section I.6 is where it lives, and these are the parts that touch people like us.</p>

<ul>
<li><strong>Making ads.</strong> Advertising and commercial content production are named in the text.</li>
<li><strong>Monetizing a channel.</strong> Ads, commissions, tips and membership benefits are all listed.</li>
<li><strong>Testing it at a company.</strong> Any use by a for-profit organization counts, including choosing a tool, research and training. The studio that downloads it on a Friday "just to see" is already inside the definition.</li>
<li><strong>Working for a company.</strong> Use on behalf of, or commissioned by, a for-profit organization counts too. A freelancer does not escape by being one person.</li>
<li><strong>Making no money.</strong> It applies even when no fee is charged and no profit is made.</li>
</ul>

<p>What stays free: personal learning, personal creative work that is not commercial, non-profit teaching, academic research and non-profit open projects.</p>

<h2>The restriction follows the clip</h2>

<p>This is the part I would underline. The license does not cover only the model. It covers what comes out of it, which it calls Output, and it says that editing, combining or converting that Output does not change what it is.</p>

<p>Think of a normal job. You generate one background at home, for fun, with the free weights. Six months later you need a night sky for a commercial, you remember that file, and it goes under the product shot. By the text of this license, that background is still Output and the spot is commercial use.</p>

<p>Nobody on the timeline can see it. The file has no memory. You need to have one.</p>

<p>Sand AI also says, in Section V.3, that it does not claim to own your Output. Both things are true at once: the clip is not theirs, and you agreed not to earn with it. Owning a file and being free to sell it are separate questions, and it is the same trap I wrote about with <a href="/blog/suno-commercial-rights-sync-licensing-what-producers-need-2026/">songs made in Suno</a>.</p>

<h2>How do you use MAGI-2 for free?</h2>

<p>For personal, non-commercial work, legally, yes. In practice you need a building.</p>

<p>The model card asks for eight GPUs with about 240 GB of memory each. It says cards with 80 GB or 141 GB cannot hold the weights in the standard setup. The main file is about 965 GB. The output is 540p or 720p, not the 1080p you see in the hosted version.</p>

<p>There are lighter roads. The card itself points to compressed versions for cards of 80 GB and up. <a href="https://emergent.sh/news/sand-ai-open-sources-magi-2-video-model" target="_blank" rel="noopener">Emergent reports</a> an unofficial ComfyUI build that fits in 12.4 GB of video memory and took 21 minutes on an RTX 4090 to make a clip of 5.2 seconds at 848x480. I did not verify that build. Compressing the model does not change the license either: compressed versions are named as derivatives, with the same limits.</p>

<p>Free, then, means free to study. If that is what you want, it is a generous thing to publish.</p>

<h2>What about MAGI-2 and MAGI-2.5 on Higgsfield?</h2>

<p>Here the ground is different, because you are not downloading anything. You are using a service.</p>

<p>Higgsfield's <a href="https://higgsfield.ai/creator-hub/help-center/account/who-owns-my-generations-and-can-i-use-them-commercially" target="_blank" rel="noopener">help page</a> says it does not restrict commercial use of what you generate, names ads and client work as examples, and says there is no extra license to buy. The <a href="https://higgsfield.ai/terms-of-use-agreement" target="_blank" rel="noopener">terms</a>, updated on December 16, add one line in Section 8 that few people reach: some models come from other companies, and when you use one you also agree to that company's acceptable use policy. Where the two disagree, the stricter one wins.</p>

<p>An acceptable use policy is about what you make, not about whether you charge. The one attached to MAGI-2's weights forbids showing identifiable real people without their consent, among other things. I found no page that says which policy applies to the hosted version. If a job has a recognizable face in it, have the consent in writing and the question disappears.</p>

<p>MAGI-2.5 came out at the same time as the weights, and <a href="https://www.launchvideo.com/directory/sand-ai-4" target="_blank" rel="noopener">at launch it was only on Higgsfield</a>. I found no open weights for it. I asked Higgsfield's own price calculator today, without generating anything:</p>

<table>
<thead>
<tr><th>Clip at 1080p with sound</th><th>MAGI-2</th><th>MAGI-2.5</th></tr>
</thead>
<tbody>
<tr><td>10 seconds</td><td>25 credits</td><td>25 credits</td></tr>
<tr><td>30 seconds</td><td>75 credits</td><td>75 credits</td></tr>
</tbody>
</table>

<p>Same price on both, on December 30. So on Higgsfield, cost is not a reason to stay on the older one. For how that compares with the other names on the menu, I did the same exercise with <a href="/blog/seedance-2-6-price-length-what-bytedance-published/">Seedance 2.6</a> and <a href="/blog/kling-4-5-preview-draft-mode-cost/">Kling 4.5</a>.</p>

<h2>And the Preview from August?</h2>

<p>It is the one that is open in the way people mean. <a href="https://huggingface.co/sand-ai/MAGI-2-preview" target="_blank" rel="noopener">MAGI-2 Preview</a> has 114 billion parameters, makes clips of exactly 10 seconds up to 1080p with sound, and carries Apache 2.0, a license that permits commercial use. It still needs eight NVIDIA Hopper GPUs.</p>

<p>If your studio needs a model running on its own machines for paid work, start the conversation there, and write the exact name in the contract. "MAGI-2" alone is not enough anymore.</p>

<h2>Four questions before any "open" model touches a job</h2>

<ol>
<li><strong>Which file, exactly?</strong> Name, version and the date you downloaded it.</li>
<li><strong>Does the license cover the output, or only the model?</strong> Search the text for the word "Output".</li>
<li><strong>Does it have a size limit?</strong> Some licenses are free under a certain revenue. This one says there is no threshold.</li>
<li><strong>Where is it running?</strong> Your machine follows the model's license. A platform follows the platform's terms.</li>
</ol>

<p>Save the license as a PDF on the day you download. Pages change, and you want the one you accepted.</p>

<h2>The email to copy</h2>

<p>The license gives one address for commercial requests, opensource@sand.ai, and warns that asking, negotiating or even paying is not permission. Silence is not permission either. Only a signed agreement is. So ask for everything in one message.</p>

<pre><code>To: opensource@sand.ai
Subject: Commercial license request, MAGI-2 (weights of Dec 29, 2026)

Hello,

We want to use MAGI-2 on commercial work and request a written
license under Section III of the MAGI Model Community License v1.0.

WHO
- Company or person:
- Country:
- Our end client, if any:

WHAT
- Exact model and version:
- Where it will run (our machines / rented GPUs / which provider):
- Fine-tuning or LoRA: yes / no

THE JOB
- Type of piece (ad, film, social, internal):
- Territories and media where it will be shown:
- Period of use:

PLEASE CONFIRM IN WRITING
1. Does the license cover the Output after our contract ends?
2. Can our client use the final piece without a license of its own?
3. Is there a fee, a royalty or a revenue share?
4. May we test internally while this request is open?

We will not start before a signed agreement.</code></pre>

<p>Question one is the one I would not drop. A campaign stays online for years, and Section III.3 says that when a commercial license ends, the commercial use under it stops, unless the contract says otherwise.</p>

<p>I do not think Sand AI did anything wrong. They built it, they published it, and they wrote the limits in plain language on the first page. The problem is what happens to the word on the way, when "you can look inside" turns into "it is yours".</p>

<p>Your client will never ask which model made the sky. Your client's lawyer might. Know the answer first.</p>

<section class="article-note note-sources">
<h2>Sources, read on December 30, 2026</h2>
<ul>
<li><a href="https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE" target="_blank" rel="noopener">MAGI Model Community License Agreement v1.0</a></li>
<li><a href="https://huggingface.co/sand-ai/MAGI-2" target="_blank" rel="noopener">MAGI-2 model card</a> and <a href="https://github.com/SandAI-org/MAGI-2" target="_blank" rel="noopener">code repository</a></li>
<li><a href="https://huggingface.co/sand-ai/MAGI-2-preview" target="_blank" rel="noopener">MAGI-2 Preview model card</a></li>
<li><a href="https://higgsfield.ai/terms-of-use-agreement" target="_blank" rel="noopener">Higgsfield Terms of Use, updated December 16, 2026</a></li>
<li><a href="https://www.techtimes.com/articles/333103/20261229/chinas-magi-2-video-model-opens-weights-bars-unlicensed-business-use-even-tests.htm" target="_blank" rel="noopener">Tech Times on the business restriction</a></li>
</ul>
</section>
