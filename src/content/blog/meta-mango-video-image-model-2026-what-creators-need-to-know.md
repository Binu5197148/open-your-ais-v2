---
id: "art-080"
title: "Meta AI Video: Is Your Plan Ready?"
description: "Muse Video 2 is out, with an API and a public price. Which Meta app makes video today, which ones only make images, and what to check before a client plan."
pubDate: "2026-03-15"
updatedDate: "2026-12-17"
toolVersion: "2026-12"
category: "AI"
tags:
  - "Meta"
  - "Mango"
  - "AI Video"
  - "Social Content"
  - "Instagram"
heroImage: "https://images.unsplash.com/photo-1709043358728-a6a357ff4c6e?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwyMXx8dXJiYW4lMjBjaW5lbWF0aWMlMjBuaWdodHxlbnwxfDB8fHwxNzc2NzI0MjczfDA&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "8 min read"
---

<!-- Freshness pass 2026-11-05: Mango roadmap superseded by Muse Image (launched) and Muse Video (preview), Meta post of 2026-07-07. Runway and Sora removed as current comparisons. First person brand claim made impersonal because it could not be verified. Documentary analysis, nothing was generated for this piece. Pass 2026-11-06: added the Meta One post of 2026-09-15 and separated product access, model identity and API. Pass 2026-12-17: Muse Video 2 launched 2026-12-16 with public API and price, so the "no API" and "model goes unnamed" statements were replaced. -->

<p><em>Updated December 17, 2026. Yesterday Meta released Muse Video 2 and Muse Image 2 (<a href="https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/" target="_blank" rel="noopener">Meta announcement</a>). That closes the two questions this page kept open in November: the model now has a name, and it has a public API with a price. The piece was first written in March, when "Mango" was only a reported codename (<a href="https://techcrunch.com/2025/12/19/meta-is-developing-a-new-image-and-video-model-for-a-2026-release-report-says/" target="_blank" rel="noopener">TechCrunch</a>). Meta's posts do not use the name Mango, so linking it to Muse is an inference from timing and scope. This is an analysis of public documents, not a hands-on test.</em></p>

<h2>Which Meta App Makes Video Today?</h2>
<p>Meta announced everything in one post, and the apps did not all get the same thing. This is how its announcement divides them.</p>
<table>
<thead><tr><th>Where</th><th>What the December 16 post gives it</th></tr></thead>
<tbody>
<tr><td>Muse</td><td>Full video: clips up to 30 seconds with sound, extensions, references, and longer videos assembled from several clips</td></tr>
<tr><td>Instagram Stories</td><td>Effects that turn a photo into a short, styled video</td></tr>
<tr><td>Edits</td><td>New effects built on the latest models</td></tr>
<tr><td>Meta AI chat on WhatsApp, Messenger and Instagram Direct</td><td>Image creation and editing. The post does not mention video here</td></tr>
<tr><td>Ads Creative Studio</td><td>Video generation for advertisers, described as coming</td></tr>
<tr><td>Meta Model API and Muse Code</td><td>Muse Video 2 for developers</td></tr>
</tbody>
</table>
<p>So if a client says "we will just make it in WhatsApp", the answer from Meta's own text is images, not video. The company adds that more places are coming soon, without dates. It publishes no list of countries for the app, so open it in your own account before you plan around it.</p>

<h2>Is the Meta AI Video Generator Free?</h2>
<p>Meta did not answer that in the launch post. In September its <a href="https://about.fb.com/news/2026/09/introducing-meta-one-subscription-service-more-features-ai/" target="_blank" rel="noopener">Meta One announcement</a> said Meta AI stays free for everyday use and sold more generation in paid bundles such as Core, at $7.99 a month, with benefits that vary by region, app and account. I found no official number for how many videos a free account gets with the new model.</p>
<p>The API is clear. <a href="https://dev.meta.ai/docs/pricing-rate-limits" target="_blank" rel="noopener">$0.08 per second</a> of video made, and the same for each second of video you send in. A 15 second clip is $1.20. How that compares with Seedance and Kling, and where the price hides a catch, is in <a href="/blog/muse-video-2-vs-seedance-price-limits-director-read/">Muse Video 2 vs Seedance</a>.</p>

<h2>What Did Meta Say Was Weak, and What Changed?</h2>
<p>In the July preview, Meta named two weak spots: audio and video synchronization, and physically accurate fast motion (<a href="https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/" target="_blank" rel="noopener">July post</a>). Dialogue and action are where a generated clip stops being a demo and starts being a scene, so they were worth following.</p>
<ul>
<li><strong>Sync:</strong> the <a href="https://dev.meta.ai/docs/muse-video" target="_blank" rel="noopener">documentation for Muse Video 2</a> now lists synchronized dialogue among its strengths. It also says audio quality can vary and a voice can change from one clip to the next.</li>
<li><strong>Fast motion:</strong> still a warning. Meta's <a href="https://dev.meta.ai/docs/skills/muse-video-2-guide.md" target="_blank" rel="noopener">prompting guide</a> says big motion and fast camera moves cost fine detail, and recommends splitting fights and chases into short shots.</li>
<li><strong>The watermark:</strong> in July it covered images. Now Meta says images and videos made in Muse or Meta AI both carry Content Seal, its invisible mark, used to label them when they are shared on its apps.</li>
</ul>

<pre><code>Before you put Meta AI video in a client plan

1. Name the app. Muse makes full video. WhatsApp chat makes images.
2. Test it in your country and account, today.
3. 720p is the only size on the API. Budget an upscale if you need more.
4. Dialogue: check every line and every voice, clip by clip.
5. Fast action: short shots, and a take to spare.
6. Expect a Meta AI label when the clip is posted on Meta's apps.
7. Get written consent for any real face. Celebrities are blocked.
8. Using the API? Illinois and Texas are excluded for this model.
9. Keep a second tool ready for the same shot.</code></pre>

<h2>The Consent Lesson From Muse Image</h2>
<p>Three days after launch, on July 10, Meta pulled a Muse Image feature that let people tag a public Instagram account and generate images from its photos. Public accounts were opted in by default, and the feature went down after backlash from users and talent representatives (<a href="https://engadget.com/2212843/meta-deactivates-muse-image-public-instagram-post-ai-images" target="_blank" rel="noopener">Engadget</a>, <a href="https://the-decoder.com/meta-kills-muse-image-feature-that-let-anyone-generate-ai-photos-of-instagram-users-without-consent/" target="_blank" rel="noopener">The Decoder</a>). Muse Image itself stayed up.</p>
<p>Distribution is Meta's advantage, as the rest of this piece argues. That same advantage means a bad default reaches everyone at once. Anyone building client work on these tools should treat consent as part of the brief, not as something the platform handles for you.</p>

<p><em>The next sections are the March read, kept as a record of what was expected. Where they say Mango or the first half of 2026, they describe the roadmap as reported then, not today's product.</em></p>

<h2>Meta Building Its Own Video Model Is a Different Kind of News</h2>
<p>When Kling, Seedance, or Google release a new model, creators who know those tools notice. When Meta releases a model, it affects everyone on Instagram, Facebook, WhatsApp, and whatever mixed reality platform they are building toward. The scale of distribution is categorically different.</p>
<p>In March, Meta was reported to be developing an image and video AI model internally codenamed "Mango," alongside a text model called "Avocado." The information came from a roadmap presentation by Alexandr Wang (formerly of Scale AI, now at Meta) and Meta's Chief Product Officer, Chris Cox. The planned release window was the first half of 2026.</p>
<p>Mango was described as capable of text-to-video, video-to-video, and fine-grained editing in addition to high-fidelity image generation.</p>

<h2>What the Capabilities Mean in Practice</h2>
<p>Text-to-video from Meta means generating video clips through the same interface where you already manage your Instagram and Facebook presence. No external tool. No file export. No API integration. You prompt, you generate, you post, or you generate directly as part of the content creation flow within Meta's apps.</p>
<p>Video-to-video means you can take existing footage and transform it (change style, alter lighting, replace elements, extend or modify content) using AI within the platform. For brands and creators who produce large volumes of social content, the ability to repurpose and adapt existing footage without a production cycle has real value.</p>
<p>Fine-grained editing, adjusting specific elements of a generated image or video without regenerating the whole piece, is the capability that matters most for professional use. Being able to say "change the background color" or "adjust the lighting on this subject" and have the system execute precisely is what separates a production tool from a generation toy.</p>

<h2>Why Meta's Ecosystem Position Changes Everything</h2>
<p>Seedance has multi scene consistency. Kling has Motion Control. Gemini Omni can fly a camera through almost anything. But none of them have three billion users and built-in distribution to Instagram Reels, Facebook Feed, WhatsApp Status, and Meta's XR platform.</p>
<p>When Meta ships Mango natively into its apps, AI-generated video becomes available to every creator and brand on those platforms without any technical barrier. No account on a separate tool. No API access. No learning curve beyond what already exists in the apps.</p>
<p>This changes the competitive question for independent AI video tools. Their moat is currently quality and control. Meta's moat will be distribution and integration. The question for the next 18 months is whether quality remains differentiated enough that professional creators pay for specialized tools, or whether Meta's "good enough" with built-in distribution captures the majority of use cases.</p>

<h2>What This Means for Brands and Commercial Creators</h2>
<p>For anyone producing commercial social content (brand campaigns, product launches, always-on content for Instagram and Facebook), the implications are worth thinking through now rather than after the launch.</p>
<p>If Mango delivers on its described capabilities, the cost of producing social video content drops further. A brand that currently outsources social content production to agencies or independent creators gains the ability to generate content natively in the platform where it will be distributed.</p>
<p>That is not necessarily bad for skilled creators. It creates a floor: anyone can generate generic content. It raises the premium on content that demonstrates clear creative direction, specific visual identity, and authentic brand voice. The commodity work gets automated. The work that requires genuine creative expertise becomes more valuable by contrast.</p>
<p>The practical response for independent creators and small production companies: define your creative differentiation clearly now, before the tools that commoditize generic content are in everyone's hands. What you make should be clearly yours, not just technically proficient.</p>

<h2>The Timeline, Revisited</h2>
<p>In March the planned window was the first half of 2026, and this piece warned that availability for creators might slide into the second half. It did. Images and a video preview arrived in July, by September Meta was selling video generation inside Meta AI without saying which model ran it, and the version with a name, an API and a price came on December 16.</p>
<p>The useful test now is the one you run in your own account, to find the quality ceiling and how it fits a workflow. The gap between announced capability and usability in production is where the useful evaluation happens.</p>

<h2>What to prepare in advance</h2>
<p>Meta has given its answer, so the preparing can start now. The shift is already happening, unevenly, across the social platforms. A brand feed now has to look distinct from the generic AI output everyone has access to.</p>
<p>The practical move is to lock down a visual identity that survives the homogenization wave. A specific color palette. A consistent crop and pacing. A typographic treatment that does not look generated. None of this is hard. It just requires choosing, and most brands have not chosen, because the volume of content production was always urgent enough that taste decisions got deferred.</p>
<p>As generated video spreads through these apps, the brands without a visible identity will look like everyone else. The ones that picked their look on purpose will stand out by default.</p>

<p><em>Read again on December 17, 2026. Sources: <a href="https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/" target="_blank" rel="noopener">Meta: new Muse image and video features</a> | <a href="https://dev.meta.ai/docs/muse-video" target="_blank" rel="noopener">Meta Model API: Muse Video 2</a> | <a href="https://dev.meta.ai/docs/pricing-rate-limits" target="_blank" rel="noopener">Meta Model API: pricing</a> | <a href="https://dev.meta.ai/legal/geographic-use-policy" target="_blank" rel="noopener">Meta: geographic use policy</a> | <a href="https://about.fb.com/news/2026/09/introducing-meta-one-subscription-service-more-features-ai/" target="_blank" rel="noopener">Meta: Introducing Meta One</a> | <a href="https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/" target="_blank" rel="noopener">Meta: Introducing Muse Image and Muse Video</a> | <a href="https://techcrunch.com/2025/12/19/meta-is-developing-a-new-image-and-video-model-for-a-2026-release-report-says/" target="_blank" rel="noopener">TechCrunch: Meta is developing a new image and video model for 2026</a> | <a href="https://www.contentgrip.com/meta-ai-mango-avocado-models/" target="_blank" rel="noopener">ContentGrip, Meta's new AI roadmap: Mango and Avocado</a></em></p>
