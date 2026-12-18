---
id: "art-094"
title: "Midjourney for Pitch Decks: Ditch Pinterest"
description: "Build a concept board in Midjourney V9 that a client can approve: prompt with a reference image, keep the look, and stop showing your pitch in public."
pubDate: "2026-03-15"
updatedDate: "2026-12-18"
toolVersion: "2026-12"
category: "Tools"
tags:
  - "Workflow"
  - "Midjourney"
  - "AI Image"
  - "Commercial Production"
  - "Pitch Deck"
  - "Concept Board"
  - "Visual Development"
heroImage: "https://images.unsplash.com/photo-1570459725042-850c4a7ccc70?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwyNXx8ZmlsbSUyMGRpcmVjdG9yJTIwb24lMjBzZXR8ZW58MXwwfHx8MTc3NjcyNDI1Nnww&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "8 min read"
---

<p><em>Updated December 18, 2026. This guide was written for V7. Midjourney's default is now V9, released on December 9, and two habits from V7 no longer work: Omni Reference and Turbo Mode. The steps below were checked against the <a href="https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version" target="_blank" rel="noopener">version page</a> today, and there is a new section on keeping a pitch private. Nothing was generated for this update.</em></p>

<h2>The Pitch That Pays for Itself</h2>
<p>Every commercial director knows the pitch cycle: client issues a brief, production companies submit treatments with visual direction, one company wins the job. The winning treatment is rarely the one with the most words. It's the one where the client can see exactly what they're going to get: the visual language, the tone, the specific shots, the world of the campaign.</p>
<p>Building that kind of visual pitch used to require either stock imagery that only approximately represented your vision or budget spent on a pre-visualization that you hadn't been paid for yet. Most directors assembled moodboards from Pinterest and licensed stock libraries, which inevitably felt assembled rather than original. The client saw references to other work rather than a specific vision for their campaign.</p>
<p>Midjourney V7, the default model from June 2025 to June 2026, changed what's possible in the pitch stage at a practical level. V9 is the one you open today, and it keeps what mattered.</p>

<h2>What V7 Fixed, and What V9 Adds</h2>
<p>The failure modes of earlier Midjourney versions for commercial concept work were consistent: bodies were wrong in ways that made images unusable for client presentation, hands were a persistent source of problems, and lighting that looked good at a small size revealed inconsistencies at the larger display sizes used in pitch decks. The images were impressive as generative art but not plausible as commercial production references.</p>
<p>V7 addressed these specifically. Better coherence in bodies: proportions that hold up at inspection rather than breaking down in the details. Hands that are recognizable as hands rather than abstract approximations. Richer textures that read as materials rather than rendered surfaces. Consistent lighting within an image that would be achievable in an actual production environment.</p>
<p>Draft Mode, introduced with V7, generates at 10x speed at half the cost. For the iteration cycle in a pitch (trying multiple visual directions, exploring different lighting approaches, testing different casting directions), this changes the economics of exploration. You can generate 50 variations and select the 8 that best represent the vision in the time it previously took to generate 5. Draft Mode is still there in V9.</p>
<p>For a board, this is what changed between the two:</p>
<table>
<thead>
<tr><th>On a pitch you need to</th><th>In V7</th><th>In V9</th></tr>
</thead>
<tbody>
<tr><td>Describe a full shot</td><td>Shorter prompts</td><td>Prompts up to four times longer than V8.2</td></tr>
<tr><td>Put a headline in the frame</td><td>Risky</td><td>Midjourney says text is more reliable, including long passages</td></tr>
<tr><td>Keep the same person or product</td><td>Omni Reference (<code>--oref</code>)</td><td>Gone. Use the Edit Model, with up to four images</td></tr>
<tr><td>Keep the same look</td><td><code>--sref</code> and <code>--sw</code></td><td>Same parameters, still work</td></tr>
<tr><td>Show it on a big screen</td><td>Older upscalers</td><td>One 4K upscaler, 4096 px, 2.5 minutes of GPU time</td></tr>
<tr><td>Solve a crowded frame</td><td>Reroll and hope</td><td><code>--thinking</code>, at an extra GPU cost</td></tr>
</tbody>
</table>

<h2>How I Use It in Commercial Pitches</h2>
<p>My current pitch workflow for a commercial brief: after reading the brief and developing the creative concept, I use Midjourney to generate the specific scenes I'm proposing, not stock-adjacent imagery that approximates the idea, but images generated from prompts that describe the exact visual language I'm pitching. Specific talent direction (not real people, but the aesthetic type), specific location or environment, specific lighting condition, specific color temperature.</p>
<p>The prompt engineering is part of the creative work. Describing a scene with enough precision to get the image you've envisioned requires the same specificity of language that a good shot list demands. "Warm 5600K backlight, product in frame left, shallow depth of field, urban industrial environment, late afternoon practical light through windows" is both a Midjourney prompt and a DP brief. Working through what you actually want forces the conceptual clarity that makes pitches stronger regardless of the tool used to visualize them.</p>
<p>The generated images go directly into the treatment. Not as "AI-generated references" but as specific visual direction for the campaign. Clients see a coherent visual world (the same lighting aesthetic across multiple shots, the same color temperature, the same tonal register) because I generated it from a consistent set of prompts rather than assembling it from disparate stock sources.</p>

<h2>How Do You Prompt Midjourney With an Image?</h2>
<p>You paste the image URL at the front of the prompt, before any words. That is the whole mechanic, and it is the step that separates a concept board from a folder of nice pictures. The words describe what you want. The image describes the register you want it in.</p>
<p>The distinction matters more than it sounds. A written prompt asks the model to invent a look. An image reference asks it to stay inside a look you have already chosen. On a pitch, you have already chosen. The client bought a treatment, not a lottery.</p>
<p>Here is the structure I paste, in this order, every time:</p>
<pre><code>[reference image url] [second reference url]
subject and action, in one plain sentence
environment and time of day
light source and direction
lens and framing
--ar 16:9 --sref [style reference url] --sw 100 --v 9</code></pre>
<p>Two things earn their place there. The <code>--sref</code> flag points at a style reference and carries the palette and grain without dragging in the content of that image, which is what you want when the reference is somebody else's commercial. The <code>--sw</code> value sets how hard it pulls. I start at 100 and drop toward 50 when the board starts looking like the reference instead of like the idea.</p>
<p>The moodboard question people ask next is whether you can feed several images at once. You can, and it averages them. That is useful for a palette and actively harmful for a look. Two references that disagree produce a compromise nobody pitched. I use one image for the look, one for the palette, and nothing else.</p>
<p>The official list is <a href="https://docs.midjourney.com/hc/en-us/articles/32859204029709-Parameter-List" target="_blank" rel="noopener">Midjourney's parameter page</a>, and it is worth reading once rather than copying prompts from social posts. If you want the video side of the same argument, I wrote about <a href="/blog/ai-video-prompting-cinematography-director-guide-2026/">prompting as shot listing</a>.</p>

<h2>Can other people see your Midjourney pitch images?</h2>
<p>Yes, unless you stop it. Creations are <a href="https://docs.midjourney.com/hc/en-us/articles/28014645615373-Keeping-Your-Creations-Private" target="_blank" rel="noopener">public by default</a>, and the setting that hides them on the site, Stealth Mode, only exists on the <a href="https://docs.midjourney.com/hc/en-us/articles/27870484040333-Comparing-Midjourney-Plans" target="_blank" rel="noopener">Pro and Mega plans</a>, at $60 and $120 a month. On Basic and Standard, a campaign nobody has announced can sit in a public gallery. Turning Stealth on later does not hide what you already made, and images made in an open Discord channel are visible there either way.</p>
<p>That is a conversation to have before the first prompt, not after the client finds the image. If you are on a smaller plan and the job is confidential, leave the client's name, the product name and the campaign line out of the prompt. Or pay for the month you are pitching.</p>
<p>Two more lines from the same page that matter to a production company:</p>
<ul>
<li>A company with more than $1 million in gross revenue a year must be on Pro or Mega to use the images. Read it with whoever signs the contract.</li>
<li>Basic gives you 200 minutes of Fast GPU time a month and no Relax Mode. An HD job in V9 costs 2 minutes, a 4K upscale 2.5. Forty HD jobs and ten upscales are 105 minutes. One serious pitch can eat half the month.</li>
</ul>
<pre><code>BEFORE THE FIRST PROMPT OF A PITCH

[ ] Plan allows Stealth, and Stealth is ON
[ ] No client, product or campaign name in the prompt
[ ] Version set to V9 for the whole board, or the look will drift
[ ] One image for the look, one for the palette, both with a right to use
[ ] Explore in Draft, then HD only for the frames that survive
[ ] 4K upscale only for what goes on the big screen
[ ] Treatment says the images are visual direction, not final frames</code></pre>

<h2>What It Can't Replace and Shouldn't Try To</h2>
<p>Midjourney generates images. It doesn't understand production. There is no camera direction in the prompt system that corresponds to an actual lens decision. "85mm f/1.4 portrait" produces an approximation of that look, not a technically accurate representation of what that lens does. For clients with sophisticated production teams who will review the treatment technically, the images set a visual direction but cannot serve as a DP spec.</p>
<p>Real talent, specific locations, proprietary products, and anything with brand-specific visual identity cannot be generated with accuracy. A Midjourney image of a smartphone doesn't look like your client's specific product. A generated retail environment doesn't look like your client's store. For pitches where the specific brand environment is part of the visual language, the concept images need to be supplemented with actual photography or careful composite work.</p>
<p>There is also the Midjourney signature aesthetic: a particular rendering quality and color palette that's recognizable to anyone who spends time with the tool. For clients who have been exposed to a lot of AI-generated imagery, the tool's origin is visible. This is a consideration when the visual language of the pitch should feel genuinely original rather than generated. The solution is more specific and unusual prompting, which produces results that are less recognizably Midjourney.</p>

<h2>The Competitive Advantage in the Near Term</h2>
<p>When I wrote this in March, few production companies were using generated imagery in pitches with any care. The ones that do can produce treatments with more specific, coherent visual direction than those assembling moodboards from stock. In a competitive pitch environment, that specificity of vision can be the deciding factor when multiple companies are equally qualified on production capability.</p>
<p>The tool advantage in pitching is likely to be temporary. As more companies adopt it, the differentiation returns to creative vision and production quality rather than the richness of the pitch visuals. A beautiful board is getting easier for everybody. A board where every frame belongs to the same film is still rare, and that part is direction.</p>
<p>For the full list of what V9 changed outside pitching, see <a href="/blog/midjourney-v7-honest-review-personalization-draft-mode-video/">the Midjourney V9 page</a>.</p>
<p><em>Sources: <a href="https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version" target="_blank" rel="noopener">Midjourney, Version</a> | <a href="https://docs.midjourney.com/hc/en-us/articles/27870484040333-Comparing-Midjourney-Plans" target="_blank" rel="noopener">Midjourney, Plans</a> | <a href="https://techcrunch.com/2025/04/03/midjourney-releases-its-first-new-ai-image-model-in-nearly-a-year/" target="_blank" rel="noopener">TechCrunch, Midjourney releases V7</a> | <a href="https://therightgpt.com/midjourney-ai-image-generator-review/" target="_blank" rel="noopener">TheRightGPT, Midjourney V7 Review 2026</a> | <a href="https://www.godofprompt.ai/blog/midjourney-2025-v7-timeline-and-video-features" target="_blank" rel="noopener">God of Prompt, Midjourney 2026 V7 Features</a></em></p>
