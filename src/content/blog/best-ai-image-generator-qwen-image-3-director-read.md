---
id: "art-151"
title: "Qwen Image 3.5 vs 2.1: Which should you choose?"
description: "Qwen Image 3.5 is cheap and closed. Qwen Image 2.1 downloads but bans client work. Prices, the setting behind the 100 edits claim, and how to set up 2.1."
pubDate: "2026-07-28"
updatedDate: "2027-01-02"
toolVersion: "2027-01"
category: "AI"
tags:
  - "AI Image Generation"
  - "Qwen"
  - "Open Weights"
  - "Typography"
  - "Production Workflow"
  - "Industry"
heroImage: "https://images.unsplash.com/photo-1681137063068-081072cf04b4?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHw1fHxiYWNrc3RhZ2UlMjBwcm9kdWN0aW9uJTIwY3Jld3xlbnwxfDB8fHwxNzg1MTY4MzI0fDA&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "10 min read"
---

<section class="article-note note-update">
<p><strong>Updated January 2, 2027:</strong> Alibaba released Qwen-Image-3.5 on December 30. It is hosted only, like 3.0, and costs about a third of 3.0 Pro. The first section below compares the versions and says which one to pick. The July analysis of 3.0 follows, and the older update notes moved to the end. Nothing was generated for this update.</p>
</section>

<h2>Qwen Image 3.5 vs 2.1: which should you choose?</h2>

<p>Short answer. If you need to edit the same image many times and you are delivering paid work, 3.5. If you need the model on your own machine, 2.1, and not for a client. There is no Qwen Image that is new, downloadable and cleared for commercial use at the same time.</p>

<table>
<thead>
<tr><th>Version</th><th>Can you download it?</th><th>Paid client work?</th><th>Price per image</th><th>Pick it for</th></tr>
</thead>
<tbody>
<tr><td>Qwen-Image-3.5 (Dec 30, 2026)</td><td>No</td><td>Hosted service, read its terms</td><td>$0.012 at 1K, $0.024 at 2K, plus $0.008 per input image</td><td>Long chains of edits, transparent PNG, up to 10 references</td></tr>
<tr><td>Qwen-Image-3.0 Pro (July 2026)</td><td>No</td><td>Hosted service, read its terms</td><td>$0.04 at 1K, $0.075 at 2K</td><td>Negative prompts, which 3.5 does not support</td></tr>
<tr><td>Qwen-Image-2.1 (Sept 2026)</td><td>Yes</td><td>No, research licence</td><td>Your own GPU</td><td>Tests, study, private work</td></tr>
<tr><td>Qwen-Image and Qwen-Image-2512 (Aug and Dec 2025)</td><td>Yes</td><td>Yes, Apache 2.0</td><td>Your own GPU</td><td>Local commercial work, with an older model</td></tr>
</tbody>
</table>

<p>Prices are Alibaba's list prices for the Singapore region, international deployment, read on January 2, 2027.</p>

<h2>Is Qwen Image 3.5 open source?</h2>

<p>No, and neither is 3.0. The Qwen page on Hugging Face has no repository for either one. The newest image model there is still Qwen-Image-2.1-Turbo, from October 9. So the move I describe below, closing the strongest model, was not a one-time exception. It happened twice in six months.</p>

<h2>The setting behind the "100 edits" claim</h2>

<p>The headline for 3.5 is that you can edit an image more than 100 times and the parts you did not touch stay the same. Alibaba shows a Mona Lisa going through 500 outfits. If you have ever watched a face melt on the fourth correction, you know why that matters.</p>

<p>Then open the <a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-generation-and-editing-api-reference" target="_blank" rel="noopener">API reference</a>. The behavior depends on a parameter called <code>consistent_edit</code>, and it is off by default. It also cannot be used together with <code>force_rgba</code>, the one that forces a transparent background. Two of the selling points, and you get one per request.</p>

<p>So the order is: do every edit on the opaque image with consistency on, and only at the end make a separate request for the transparent version. Then look at that last file with care, because it came out of the mode without the protection.</p>

<p>Three more things before you plan a job around it:</p>

<ul>
<li><strong>The cost adds up by round.</strong> Each edit sends the previous image back. At list price, one input plus one 1K output is two cents, so 100 rounds come to about two dollars. Cheap, but not the $0.012 in the headline.</li>
<li><strong>Save the files.</strong> The links the API returns expire after 24 hours.</li>
<li><strong>The evidence is a demo.</strong> TechTimes found one outside test, on two images, that stopped at 16 edits. With the setting on, the measured areas held. Nobody independent has published the 100.</li>
</ul>

<p>Here is the kit to run that check yourself on the image you care about:</p>

<pre><code>LONG EDIT TEST, 20 ROUNDS
Image: one real frame from a finished job, with a face and with text.
Settings: consistent_edit on, same resolution in every round.

Rounds 1 to 20: one small change each, always naming what must not move.
"Change only the jacket to dark green. Keep the face, the hands,
the sign and the background exactly as they are."

Save every round as its own file.
Compare round 20 with the original, at 200 percent:
[ ] Is it still the same person?
[ ] Is every letter and accent still right?
[ ] Did anything change that nobody asked for?
[ ] Did the color of the whole frame drift?
One "no" means: fewer rounds per image, or start again from the original.</code></pre>

<h2>Where this started: Qwen Image 3.0 in July</h2>

<p>On July 21, 2026, Alibaba's Qwen team released Qwen-Image-3.0, and almost everything I normally use to evaluate a model is missing from the release. No benchmark score. No parameter count. No technical report. No model card. No downloadable weights. Choosing the best AI image generator for a job with a client's name on it is part of my work, and this is the first significant release in a long time where the most informative thing is the paperwork that did not ship.</p>

<p>What did ship is a serious claim. Qwen-Image-3.0 accepts prompts of up to 4.5k tokens, roughly four and a half times what the previous generations accepted, and the team says that length is what lets it compose a newspaper page, a three by three infographic grid, or a nested interface mockup in a single pass. It aims straight at the part of image generation that has resisted automation the longest: dense text, real layouts, formulas, multilingual typography, information graphics. Alibaba says it renders type as small as ten pixels legibly.</p>

<p>If that is true, it lands directly on a decision I already made. There is exactly one model in my stack that is there for one reason, and that reason is text inside the image. Every other choice in my pipeline is about motion, consistency, or light. That one is about whether a word survives the render.</p>

<h2>Why does text inside AI images still break?</h2>

<p>Because a generative image model is not writing. It is producing a field of pixels that looks like the statistical neighborhood of writing. Letterforms are a system with rules that are unforgiving in a way that faces and foliage are not. A slightly wrong leaf is a leaf. A slightly wrong letter is garbage, and every human reader detects it instantly, because reading is the one visual task we have all drilled since childhood.</p>

<p>This is why the text problem became the benchmark that mattered commercially rather than artistically. Nobody in advertising needs a model that paints. They need a model that can put a product name on a package and have it still be the product name at the end. I direct advertising film. Pichorra Filmes, the company I ran in São Paulo with Lisandra Barros, produced for WMcCann, and the work included a stop-motion manifesto for Forno de Minas built with Estudio Fue. In that kind of work, type is not decoration laid over the image. Type is a legal object. It has to be approved, and it has to be exactly right, and the difference between right and nearly right is the difference between a delivered job and a reshoot.</p>

<p>So a model that genuinely solved dense multilingual typography would be a real event. Which is precisely why the missing evidence is not a footnote.</p>

<h2>The most important thing in the release is an absence</h2>

<p>Qwen-Image 1.0 arrived in August 2025 with 20 billion parameters of open weights under an Apache 2.0 license and a technical report published the same day. Version 2.0 shipped its own technical report. This series built its reputation on being checkable. Version 3.0 broke that pattern completely: no weights, no report, no benchmark table, no parameter count, no license, and at announcement it was reachable only through Qwen Chat, with no public API.</p>

<p>The usual reading of this is ideological. Open weights get discussed as a community value, a stance about who should control the technology, a fight between the commons and the corporations. That framing is real, and it is not the one that concerns me on a Tuesday with a delivery on Friday.</p>

<p>Not because the ethics do not matter. Because for anyone shipping paid work, open weights and published benchmarks are not a political position. They are a scheduling guarantee.</p>

<h2>The spec nobody lists is reproducibility</h2>

<p>Here is the part of production that never makes it into a model review. The job does not end at delivery. It ends weeks later, when the client comes back and asks for one change. New line of copy. Different flavor on the packaging. Same campaign, same look, one frame different.</p>

<p>At that moment you do not need a model that is good. You need the exact model you used the first time, behaving exactly the way it behaved the first time. If the weights live only on somebody else's server, you have no guarantee that the version answering you in September is the version that answered you in July. Models get updated silently. Endpoints get deprecated. Products get pulled. <a href="/blog/text-to-video-ai-sound-flux-3-director-read/">I wrote about this in the context of frontier video models a few days ago</a>, and the lesson keeps arriving in new packaging: a tool you cannot pin down is a tool you cannot promise.</p>

<p>A benchmark serves the same practical function, and not the one people assume. I do not care much where a model ranks. I care that the company was willing to be measured, because a published number is a commitment you can hold them to later. A sample gallery is not a commitment. A sample gallery is the best output somebody got, selected by the people who want you to adopt it.</p>

<p>Ten pixels of legible type is a wonderful claim. With no benchmark, no weights, and no API, there is no way for me to find out whether it holds on my fonts, in Portuguese, with the accented characters that Brazilian copy is full of, at the aspect ratio the client approved. And I am not going to find that out on a client's clock.</p>

<h2>What I am doing about it this week</h2>

<p>Not switching. Testing, in a sandbox, on my own time, on the ugliest real case I have.</p>

<p>If you work with this stuff commercially, the practical version of all this is short:</p>

<ul>
<li>Test typography claims in your own language before you believe them. English-only demos hide almost every failure mode that matters outside English. Accents, cedillas, and tildes are where letterform models fall apart, and Portuguese copy is full of all three.</li>
<li>Separate the model you explore with from the model you deliver with. Exploration rewards novelty. Delivery rewards a tool that will still behave identically in six weeks. These are different jobs and they do not have to be the same product.</li>
<li>Treat the absence of a technical report as information, not as a neutral gap. A team that published one twice and then stopped made a decision, and you are allowed to price that decision into your trust.</li>
<li>Never let a new model debut on a paying job. <a href="/blog/higgsfield-ai-tutorial-how-a-director-uses-it-on-real-jobs/">The way I keep a hub of models usable on real jobs</a> is that nothing enters the delivery pipeline until it has already failed for me privately in a way I understood.</li>
</ul>

<h2>Can you download Qwen Image 2.1, and can you use it commercially?</h2>

<p>Yes to the first, no to the second without asking. This is the question the Qwen line raises now, because the open release and the strong release are no longer the same model.</p>

<ol>
<li><strong>Qwen-Image-3.0 is hosted only.</strong> As of January 2, 2027 there is no Qwen-Image-3.0 or 3.5 repository on the <a href="https://huggingface.co/Qwen" target="_blank" rel="noopener">Qwen Hugging Face page</a>. You reach it through Qwen Chat or through <a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-0-pro" target="_blank" rel="noopener">Alibaba Cloud Model Studio</a>, where the pro model is documented for dense layouts, small text and 12 languages, with prompts up to 4.5k tokens.</li>
<li><strong>Qwen-Image-2.1 has weights you can download.</strong> <a href="https://huggingface.co/Qwen/Qwen-Image-2.1" target="_blank" rel="noopener">Qwen/Qwen-Image-2.1</a> went up on Hugging Face on September 14, 2026, followed by a Turbo variant on October 9. It runs through diffusers, and ComfyUI workflows exist in the community.</li>
<li><strong>Read the licence before a client job.</strong> The 2.1 repository uses the Qwen Research licence, not Apache 2.0. Its section 2(b) says you shall not use the materials for any commercial purpose without a separate commercial licence, and section 1 defines non-commercial as research or evaluation only. That is different from the original Qwen-Image of August 2025, which shipped under Apache 2.0.</li>
<li><strong>Pin what you deliver with.</strong> If you go the hosted route for 3.0, record the exact model ID and date for every delivered frame, because a hosted model can change under the same name.</li>
</ol>

<p>So the practical map has three squares. Original Qwen-Image: open and commercial. Qwen-Image-2.1: open, research only. Qwen-Image-3.0 and 3.5: commercial, not open. None of them is both newest and checkable, which is exactly the point this piece made in July.</p>

<h2>How do you set up Qwen Image 2.1?</h2>

<p>From the <a href="https://huggingface.co/Qwen/Qwen-Image-2.1" target="_blank" rel="noopener">official model card</a>, in four moves. I am relaying what the card says, not reporting a run of my own, and I would read the licence section above before spending an evening on it.</p>

<ol>
<li><strong>Try it before you install it.</strong> The card links a hosted <a href="https://huggingface.co/spaces/Qwen/Qwen-Image-2.1" target="_blank" rel="noopener">demo Space</a>. If the model fails your typography case there, you saved the download.</li>
<li><strong>Install what the card lists.</strong> PyTorch 2.4 or newer, transformers 5.17 or newer, diffusers from its GitHub main branch instead of the released package, plus accelerate and pillow. The diffusers line is the one people skip, and the pipeline class does not exist without it.</li>
<li><strong>Load the pipeline.</strong> The class is QwenImage21Pipeline, loaded in bfloat16 and sent to a CUDA GPU. The card's example runs 40 steps at 2048 by 2048 with a fixed seed. Keep the seed. It is what makes a later correction comparable.</li>
<li><strong>If memory runs out, use the offload switch.</strong> The card's only memory advice is to skip the move to the GPU and call enable_model_cpu_offload instead. It publishes no VRAM figure, so I will not give you one.</li>
</ol>

<pre><code># Qwen-Image-2.1 quick start, condensed from the official model card
# (huggingface.co/Qwen/Qwen-Image-2.1, read December 6, 2026)
# Research licence: no commercial use without a separate licence.

# 1. In the terminal
pip install "torch&gt;=2.4.0" "transformers&gt;=5.17" accelerate pillow
pip install git+https://github.com/huggingface/diffusers

# 2. In Python
import torch
from diffusers import QwenImage21Pipeline

pipe = QwenImage21Pipeline.from_pretrained(
  "Qwen/Qwen-Image-2.1", torch_dtype=torch.bfloat16
)
pipe.enable_model_cpu_offload()   # or .to("cuda") if it fits

image = pipe(
  prompt="YOUR PROMPT, WITH THE EXACT TEXT IN QUOTES",
  width=2752, height=1536,      # 16:9
  num_inference_steps=40,
  generator=torch.Generator("cuda").manual_seed(42),
).images[0]
image.save("test.png")

# Sizes the card lists:
# 1:1 2048x2048 | 4:3 2400x1792 | 3:4 1792x2400 | 3:2 2528x1696
# 2:3 1696x2528 | 16:9 2752x1536 | 9:16 1536x2752
</code></pre>

<p>Three things on that card matter more to a production than the install. The same model edits as well as generates: pass an image and a prompt to the same pipeline. It accepts up to 10 reference images, which is the feature to test if you hold products or people across frames. And it generates transparent RGBA images natively when the prompt says so, in the wording the card gives. The code and the longer documentation are in the <a href="https://github.com/QwenLM/Qwen-Image-2.1" target="_blank" rel="noopener">GitHub repository</a>.</p>

<p>So is 2.1 your only option? It is the only recent Qwen image model you can download, pin to a version and run again in six weeks, which is the whole argument of this piece. It is also the one you cannot deliver paid work from without a second licence. An option you can check and cannot ship, next to one you can ship and cannot check.</p>

<h2>The claim is the thing you sign</h2>

<p>There is a thread connecting this to nearly everything I have written this month. <a href="/blog/ai-ugc-ads-tiktok-shop-brands-banning-director-read/">When brands started stripping commissions from affiliates using AI-generated product demos</a>, the objection was never that the pixels were synthetic. It was that nobody had taken responsibility for what the image asserted.</p>

<p>Text inside an image is the sharpest version of that problem, because text is an assertion in a way that a landscape is not. A generated forest makes no claim. A generated label that says a product contains something, or costs something, or is certified as something, makes a claim, and somebody is accountable for it. That somebody is you, and the model cannot help you there and never will.</p>

<p>This is what the amplifier argument means when it stops being a slogan. The tool amplifies what you bring to it. Bring a decision you can defend and it executes that decision faster than any team you could hire. Bring a claim you have not checked and it will render that claim beautifully, in crisp ten-pixel type, in as many languages as you like, and your name will be on it.</p>

<p>So my answer on the best AI image generator has not changed shape in three years, only in detail. The best one is the one whose behavior you can predict on the day the client asks for a change. In July, Alibaba asked us to take 3.0 on faith. In December it asked again with 3.5, at a third of the price. The price is new. The missing paperwork is not, and until that changes, that is the review.</p>

<section class="article-note note-sources">
<h2>Sources and verification</h2>
<p>Published Jul 28, 2026. Sources verified before publication:
- Qwen-Image-3.0 release date (Jul 21, 2026), 4.5k-token prompt ceiling, dense text / layout / multilingual typography targeting, and the 10-pixel legible-text claim: Unite.AI, Decrypt, BigGo Finance, digitalapplied, ai-tldr, and RITS (NYU Shanghai) coverage, Jul 2026.
- Absence of open weights, benchmark scores, parameter count, model card, license, and technical report at launch, and Qwen Chat as the only access route with no public API at announcement: Unite.AI ("Alibaba Launches Qwen-Image-3.0 Without Benchmarks or Weights"), corroborated by digitalapplied and RITS.
- Qwen-Image 1.0 shipping 20B weights under Apache 2.0 in August 2025 with a same-day technical report, and Qwen-Image-2.0 shipping its own technical report: Unite.AI, RITS.
Rechecked Oct 12, 2026: <a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-0-pro" target="_blank" rel="noopener">Alibaba Cloud Model Studio, qwen-image-3.0-pro</a> (hosted model, prices, 4.5k-token prompts, 12 languages, no weights or licence listed); <a href="https://huggingface.co/Qwen" target="_blank" rel="noopener">Qwen on Hugging Face</a> (no Qwen-Image-3.0 repository; Qwen-Image-2.1 created Sep 14, 2026, Turbo Oct 9, 2026); <a href="https://huggingface.co/Qwen/Qwen-Image-2.1/blob/main/LICENSE" target="_blank" rel="noopener">Qwen-Image-2.1 LICENSE</a> (Qwen Research licence, non-commercial).
NOTE ON FRAMING: the 10-pixel text-rendering figure is Alibaba's own claim. With no published benchmark or weights, it is not independently verifiable, and this article treats it as a claim rather than a measured result. That distinction is the subject of the piece.
Rechecked Dec 6, 2026: Hugging Face API listing for the Qwen organisation (no Qwen-Image-3.0 repository; newest image model Qwen-Image-2.1-Turbo, Oct 9, 2026); <a href="https://huggingface.co/Qwen/Qwen-Image-2.1" target="_blank" rel="noopener">Qwen-Image-2.1 model card</a> (install lines, QwenImage21Pipeline, aspect ratios, memory switch, 10 reference images, RGBA) and its LICENSE file (Qwen Research licence); Alibaba Cloud Model Studio page for qwen-image-3.0-pro (last updated Dec 4, 2026, same Singapore prices). Nothing was installed or generated.</p>
<p><strong>Earlier update notes.</strong></p>
<p>Updated Dec 6, 2026: four and a half months after launch, nothing in the picture below has moved. The Qwen organisation on Hugging Face still has no Qwen-Image-3.0 repository, and the newest image release there is still Qwen-Image-2.1-Turbo from October 9. The hosted page for qwen-image-3.0-pro was last updated on December 4 and keeps the same Singapore prices, now with Frankfurt and US regions listed beside it. Qwen-Image-2.1 is still under the research licence. Since the model you can hold is 2.1, a new section below walks through setting it up from its own model card. Nothing was installed or run for this update.</p>
<p>Updated Oct 12, 2026: almost three months after launch, Qwen-Image-3.0 still has no public weights, no technical report and no benchmark table. It is now sold as a hosted model on Alibaba Cloud Model Studio, at list prices of USD 0.04 per 1K image and USD 0.075 per 2K image for qwen-image-3.0-pro in the Singapore region. Meanwhile the Qwen team published Qwen-Image-2.1 on Hugging Face in September with downloadable weights, under a research licence that forbids commercial use without a separate licence. A new section below covers both. The argument of the piece is unchanged, and no model was benchmarked for this update.</p>
<p>Checked January 2, 2027: <a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5" target="_blank" rel="noopener">Alibaba Cloud Model Studio, qwen-image-3.5</a> (prices, no negative prompt, 10 references); the API reference linked above (consistent_edit, force_rgba, 24 hour links); <a href="https://www.alibabacloud.com/blog/qwen-image-3-5-from-generation-to-the-100th-edit_603950" target="_blank" rel="noopener">Alibaba's launch post</a> (the demos); <a href="https://www.techtimes.com/articles/333210/20261231/alibaba-launches-qwen-image-35-ai-image-editor-100-edit-stability-opt-excludes-transparency.htm" target="_blank" rel="noopener">TechTimes, December 31</a> (the outside test); Hugging Face listing of the Qwen organisation (no 3.0 or 3.5 repository).</p>
</section>
