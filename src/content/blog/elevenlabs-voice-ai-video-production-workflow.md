---
id: "art-074"
title: "How to Dub Videos Like a Pro with ElevenLabs"
description: "ElevenLabs dubbing step by step: Dubbing v2 is now editable in the app, 90+ languages, a 180 minute cap. Plus ADR fixes and where voice AI still breaks."
pubDate: "2026-03-15"
updatedDate: "2026-12-01"
toolVersion: "2026-12"
category: "AI"
tags:
  - "Workflow"
  - "ElevenLabs"
  - "Voice AI"
  - "Audio Production"
  - "Video Workflow"
  - "AI Tools"
heroImage: "https://images.unsplash.com/photo-1587981862622-6416dd2e0399?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwxN3x8ZmlsbSUyMHJlZWwlMjAzNW1tJTIwYW5hbG9nfGVufDF8MHx8fDE3NzY3MjQyNjB8MA&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "9 min read"
---

<!-- Freshness pass 2026-09-01: March article. Dated note added for Dubbing v2 and Dubbing Studio maintenance mode. Removed Runway from the lip sync line, since it is no longer part of the stack and dubbing never bundled lip sync in the first place. -->

<!-- Freshness pass 2026-12-01 (guardiao): dubbing product guide and models overview read on elevenlabs.io the same day. Dubbing v2 dubs can now be edited in the app (API editing is Enterprise only), which supersedes the "no pass to edit" line of the September note. Runway removed from the stack paragraph: it is no longer in use. The "under $100/month" stack cost was removed because it could not be checked against current prices. -->

<p><em>Updated December 1, 2026. One line in the September note below is no longer true. The current <a href="https://elevenlabs.io/docs/product-guides/products/dubbing" target="_blank" rel="noopener">dubbing guide</a> says dubs made with the v2 model "are automatic and can be edited in the UI". Editing the transcript and regenerating audio through the API is limited to Enterprise plans. Dubbing Studio is still in maintenance mode, and the speech model at the top of the <a href="https://elevenlabs.io/docs/overview/models" target="_blank" rel="noopener">model list</a> is now Eleven v4, with 90 plus languages. A step by step dubbing section has been added below.</em></p>

<p><em>Updated September 1, 2026. This was written on March 15, 2026, and the production arguments below held up better than the tool names did. ElevenLabs now dubs by default with a v2 model that runs fully automatic, with no pass to edit the result, while Dubbing Studio, the editable side by side version, sits in maintenance mode taking critical bug fixes only and no new feature work planned. Lip sync is still not part of dubbing, and that is the detail most people get wrong when they budget a localization job. It is a separate tool and a separate step, at ElevenLabs and everywhere else. The multilingual section below has been corrected to say so.</em></p>

<h2>The Mental Model Most People Have Is Too Small</h2>
<p>When producers hear ElevenLabs, they think voiceover. Generate a narration track, paste some text, download an MP3. That is the surface level, and it is useful. But it undersells what voice AI at this quality level enables in a production context.</p>
<p>ElevenLabs has become one of the more practically capable tools in a video production stack, and most of the interesting use cases are ones that solve real production problems rather than just reducing the cost of a single deliverable.</p>

<h2>ADR Without the Studio</h2>
<p>Automated dialogue replacement, re-recording lines in post when on-set audio is unusable, is one of the most expensive and logistically painful parts of post-production. Getting talent back in a studio, matching performance to picture, maintaining consistency with the original recording environment. Even on well-run productions it happens, and it costs time and money every time.</p>
<p>Voice cloning with ElevenLabs does not replace ADR in all cases. But for productions where the talent has provided a voice sample and the changed line is short (a single word, a sentence, a timing fix), the gap between AI-generated and re-recorded has closed enough that the decision is no longer automatic.</p>
<p>The legal and contractual questions around talent agreements and AI voice use are real and vary by territory and union status. But for productions where the talent is willing and the contract permits it, this is a workflow option that did not exist practically two years ago.</p>

<h2>Multilingual Versioning at a Different Cost</h2>
<p>Producing a video in multiple languages used to mean multiple recording sessions, multiple sets of talent, multiple rounds of lip-sync correction. The cost per language version was significant enough that most independent productions stayed in one language regardless of the potential audience reach.</p>
<p>Voice cloning combined with AI translation changes that equation. Take the original performance, translate the script, generate the same voice in the target language, and then correct lip sync in a separate pass, because dubbing and lip sync are two different tools and no dubbing product bundles them for you. The output is not indistinguishable from native-recorded multilingual production at the high end. But for social content, educational video, explainers, and branded content where the standard is "clear and professional" rather than "broadcast-perfect," it is sufficient and the cost difference is substantial.</p>
<p>For any creator with an audience that spans languages, this is the most immediately impactful use case to explore.</p>

<h2>Narration at Scale</h2>
<p>Long-form content (documentary, educational series, branded content libraries) requires narration that is consistent across many hours of material. When a human narrator is unavailable for additional recording, when the project budget does not support additional studio time, or when the volume of material simply exceeds what a single recording session can cover, AI narration fills that gap practically.</p>
<p>ElevenLabs' voice cloning is stable enough across long outputs that the consistency problem, a voice that sounds different in hour three than it did in hour one, is manageable. This was not true of earlier AI voice tools where quality degraded noticeably over extended outputs.</p>

<h2>Eleven Music: The New Layer</h2>
<p>ElevenLabs launched Eleven Music in mid-2025, entering the AI music generation space with a specific positioning: commercially licensed from the start. The platform secured deals with Merlin Network and Kobalt Music Group before launch, and NVIDIA took a strategic investment position in the company.</p>
<p>The differentiator from Suno and Udio is not necessarily generation quality. Those platforms have a head start and Suno in particular remains the quality benchmark for most genres. The differentiator is the licensing posture. ElevenLabs built the commercial clearance into the product architecture rather than fighting it out in court.</p>
<p>For video producers who need both voice and music from a single platform with clear commercial terms, having Eleven Music as part of the ElevenLabs suite is convenient. It is not yet the best music generator on the market. But "commercially cleared and in the same workflow as your voice tools" is a real advantage for professional use.</p>

<h2>Where do you start with this?</h2>

<p>Start with the piece of the chain you already pay somebody to redo, not with the one that looks most impressive in a demo. For most people making video that is ADR, because it is the one that costs a room and a day.</p>

<p>Two practical notes before you open anything. Dubbing v2 is the default and it runs automatically, and since this was first written ElevenLabs has made its dubs editable in the app, so a line you disagree with no longer sends you back to the older model. Dubbing Studio, the v1 editor, is still there, and ElevenLabs is blunt about it: <strong>Dubbing Studio is in maintenance mode and receives critical bug fixes only</strong>. Do not build a long project on it. The current documented language coverage is 90 plus.</p>

<p>The pages worth having open are <a href="https://elevenlabs.io/docs/product-guides/products/dubbing" target="_blank" rel="noopener">the ElevenLabs dubbing product guide</a>, which is where the v1 and v2 difference and the maintenance note are stated, and <a href="https://elevenlabs.io/docs/product-guides/voices/voice-cloning" target="_blank" rel="noopener">the voice cloning guide</a>, which is the part I use most on paid work. Free tiers carry a watermark on dubs, so test on the free plan and price the paid one before you quote a client a multilingual version.</p>

<h2>How do you dub a video with ElevenLabs?</h2>
<p>This is the order the <a href="https://elevenlabs.io/docs/product-guides/products/dubbing" target="_blank" rel="noopener">dubbing guide</a> describes, read on December 1, 2026, with the checks I would add before anything goes to a client.</p>
<ol>
<li><strong>Clean the source first.</strong> The model clones the voice it hears. Room noise and music under the dialogue come along for the ride, so send the cleanest dialogue mix you have.</li>
<li><strong>Check the limits.</strong> On the website, Dubbing v2 takes files up to 2 GB and 180 minutes, and you have to stay under both.</li>
<li><strong>Choose the target languages.</strong> You are charged for every language you tick, per minute of source. The app shows the total and asks you to confirm before the dub starts.</li>
<li><strong>Set Speaker similarity.</strong> It runs from 0 to 10 and defaults to 7. Higher keeps more of the original voice, and more of the original accent with it. Lower sounds more natural in a language far from the source.</li>
<li><strong>Review every line in the app.</strong> v2 dubs are editable in the UI. Read the translation against the picture, not only the transcript, because a correct sentence can still land on the wrong cut.</li>
<li><strong>Do lip sync as its own step.</strong> Dubbing replaces audio. It does not move mouths. Budget a separate lip sync pass for any shot where a face talks to camera.</li>
<li><strong>Never deliver a free plan dub.</strong> Free plan dubs carry a watermark that cannot be removed. Paid plans do not add it.</li>
</ol>
<p>Copy this into the job sheet before you quote a multilingual version:</p>
<pre><code>DUB CHECK
Source: dialogue-only mix? yes / no
Length under 180 min and 2 GB? yes / no
Languages ticked: ____  (each one billed per source minute)
Speaker similarity: 7 (default) / other: __
Every line reviewed against picture by a native speaker? yes / no
Lip sync pass needed on: ____ shots
Talent contract allows voice cloning in these territories? yes / no
Exported from a paid plan (no watermark)? yes / no</code></pre>

<h2>Where the Workflow Connects</h2>
<p>The most efficient setup I have found for independent commercial video production that uses these tools:</p>
<p>Script finalized in Claude. Narration generated in ElevenLabs using a cloned or stock voice. Music generated in Suno for atmosphere and transitions. Video generated in Higgsfield, where Kling and Seedance run, for visual sequences. Final assembly in Premiere or DaVinci.</p>
<p>Each tool handles one clearly defined layer of the production. The handoffs between them are file exports. There is no magic integration, just deliberate workflow design. The time from script to finished cut for a two-minute branded content piece is measured in hours, not days.</p>
<p>The ceiling on quality is still below what a full production with real talent, real locations, and professional post produces. But for the content types where this stack is appropriate, it is appropriate for more than most producers currently use it for.</p>
<p><em>Sources: <a href="https://elevenlabs.io/docs/product-guides/products/dubbing" target="_blank" rel="noopener">ElevenLabs: dubbing product guide (v2 editing, limits, Speaker similarity, watermark)</a> | <a href="https://elevenlabs.io/docs/overview/models" target="_blank" rel="noopener">ElevenLabs: models overview (Eleven v4)</a> | <a href="https://elevenlabs.io/docs/changelog/2026/8/10" target="_blank" rel="noopener">ElevenLabs changelog, August 10, 2026: Dubbing v2 API</a> | <a href="https://www.musicbusinessworldwide.com/eleven-music-new-ai-rival-to-suno-launches-with-merlin-kobalt-licensing-deals-in-the-bag/" target="_blank" rel="noopener">Music Business Worldwide: Eleven Music launches with Merlin, Kobalt deals</a> | <a href="https://elevenlabs.io/blog/suno-ai" target="_blank" rel="noopener">ElevenLabs: Suno AI platform overview</a></em></p>
