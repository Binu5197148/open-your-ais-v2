---
id: "art-211"
title: "How to Turn Off AI in Photoshop (and What Stays On)"
description: "Photoshop 28.1 and Lightroom now have one checkbox that turns generative AI off. Where it is, what it disables, and the metadata it leaves in your files."
pubDate: "2026-12-18"
toolVersion: "2026-12"
category: "Tools"
tags:
  - "Photoshop"
  - "Lightroom"
  - "Adobe"
  - "Generative AI"
  - "Content Credentials"
  - "Client Work"
heroImage: "https://images.unsplash.com/photo-1635868797256-e4817c6ecb73?auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "7 min read"
---

<p>To turn off AI in Photoshop, update to version 28.1, open Settings on a Mac or Preferences on Windows, click Generative AI and uncheck "Enable Generative AI features". That is the whole operation. Adobe <a href="https://blog.adobe.com/en/publish/2026/12/16/expanding-choice-control-transparency-over-generative-ai-across-creative-cloud" target="_blank" rel="noopener">shipped it on December 16, 2026</a>, for Photoshop and Lightroom.</p>

<p>I work with generative AI every day, and I am glad this exists.</p>

<p>Some jobs have a rule. A newspaper has one. A photo contest has one. A client's legal department has one, usually in a sentence nobody on set has read. Until this week you respected that rule from memory, tool by tool, at two in the morning. Now there is a checkbox.</p>

<p>It has limits, though, and they sit in the help pages, not in the headline. I read those pages this morning. I have not tested every greyed out tool myself, so what follows is Adobe's documentation, with my reading of what it means for a delivery.</p>

<h2>How do you turn off generative AI in Photoshop and Lightroom?</h2>

<table>
<thead>
<tr><th>App</th><th>Version you need</th><th>Where the checkbox is</th></tr>
</thead>
<tbody>
<tr><td>Photoshop, Mac</td><td>28.1</td><td>Photoshop &gt; Settings &gt; Generative AI</td></tr>
<tr><td>Photoshop, Windows</td><td>28.1</td><td>Edit &gt; Preferences &gt; Generative AI</td></tr>
<tr><td>Photoshop on the web</td><td>Current</td><td>Main menu &gt; Settings</td></tr>
<tr><td>Lightroom desktop</td><td>10.1</td><td>Preferences &gt; General, then restart the app</td></tr>
<tr><td>Lightroom Classic</td><td>16.1</td><td>Preferences</td></tr>
</tbody>
</table>

<p>The Photoshop paths come from <a href="https://community.adobe.com/announcements-710/photoshop-28-1-you-can-now-turn-generative-ai-features-on-or-off-1660537" target="_blank" rel="noopener">Adobe's release post</a>, which also says the update is going out in phases. If you do not see the section yet, that may be why. The Photoshop beta does not have it.</p>

<p>Set it in each app. Adobe says the Lightroom desktop setting does not touch Lightroom Classic, mobile, iPad or web. Classic and the web version have their own checkbox. One machine with the box unchecked and a phone with it checked is still a hole.</p>

<h2>What does the switch turn off?</h2>

<p>In Photoshop the tools stay on screen, greyed out. <a href="https://helpx.adobe.com/photoshop/desktop/generative-ai/turn-generative-ai-features-off-or-on.html" target="_blank" rel="noopener">Adobe's list</a> includes the ones you expect: Generative Fill, Generative Expand, Generate Image, Generate Background, Generative Upscale, Harmonize, Relight, Rotate Object, the AI Assisted Editor.</p>

<p>Then it includes a few you may not expect: <strong>AI Denoise, AI Sharpen and Neural Filters</strong>. If your retouching depends on those, unchecking the box changes your routine, and it is better to find out today than on delivery day.</p>

<p>The Remove tool survives, as long as you run it in its "Generative AI off" mode. Select Subject survives too. It uses AI, but it finds pixels. It does not invent them.</p>

<p><a href="https://helpx.adobe.com/lightroom/desktop/edit-photos/turn-generative-ai-features-off-or-on.html" target="_blank" rel="noopener">Lightroom's list</a> is shorter: Generative Remove, Generative Expand, Distraction Removal for people, Generative Upscale, Prompt to Edit, Open Eyes and Generate Video. Most of them disappear from the app instead of turning grey. Denoise is not on that list.</p>

<p>Even if you never plan to work with AI off, do this once. Uncheck the box and look at the toolbar. The grey is a map of what generates in your own software, and most of us have been guessing.</p>

<h2>What the switch does not do</h2>

<p>This is the part I would print.</p>

<ul>
<li><strong>It does not clean a file.</strong> If a photo already carries generative AI metadata, the metadata stays. Same for anything you import.</li>
<li><strong>It does not undo an edit.</strong> In Lightroom, a photo that already had Generative Remove exports with that edit, box unchecked or not. Copy and paste settings from that photo and the generative edit travels to the next one.</li>
<li><strong>It does not reach plugins.</strong> A third party plugin with its own generative tools keeps working.</li>
<li><strong>It does not cover video yet.</strong> Illustrator and InDesign get the setting in January. Premiere and After Effects wait until spring. Until then, a "no generative AI" edit in Premiere depends on you.</li>
</ul>

<p>Adobe says finer control is coming, so you can choose feature by feature, plus a version for company admins. Today it is all or nothing.</p>

<h2>Can you turn off the AI label on your photos?</h2>

<p>No, and people mix up these two things. The checkbox decides which tools you can use. The label comes from metadata attached to the file when a generative tool was used.</p>

<p>Adobe's <a href="https://helpx.adobe.com/creative-cloud/apps/generative-ai/ai-content-labeling-faq.html" target="_blank" rel="noopener">labeling FAQ</a> answers it in one word. Can you turn the automatic metadata off? "No." It cites new transparency laws, including the one in California and the <a href="/blog/eu-ai-act-labelling-rules-filmmakers-director-read/">EU AI Act</a>. The record can include the app, the model, the date and whether the piece was fully generated or only modified.</p>

<p>That is how a real photograph ends up with an AI tag because somebody erased a cable. In November, <a href="https://www.videomaker.com/news/ai-flags-push-new-york-times-photographers-off-photoshop-2027/" target="_blank" rel="noopener">The New York Times told its freelance photographers</a> to avoid Photoshop 2027 for exactly this fear: tools that generate without making it obvious, and a file that says so later.</p>

<p>What each social network shows is up to the network. Adobe says that clearly too.</p>

<p>So the order matters. Uncheck the box <strong>before</strong> the first edit. After the edit, the box has nothing to say about that file.</p>

<h2>The contract is still yours to read</h2>

<p>"No generative AI" in a contract rarely says what it means. Does AI Denoise count? Adobe's own switch now puts it on the generative side in Photoshop. Does Select Subject count? Adobe says no. Your client may have never thought about either.</p>

<p>Ask before the job, with names of tools, and write the answer down. I would send something like this:</p>

<pre><code>NO GENERATIVE AI: DELIVERY NOTE
(based on Adobe's help pages, read 2026-12-18)

Before the first edit
[ ] Photoshop 28.1 or later, "Enable Generative AI features" unchecked
[ ] Lightroom and Lightroom Classic unchecked separately, app restarted
[ ] Generative plugins removed or disabled
[ ] Start from the camera original, not from an edited file

Agreed with the client, by name
[ ] Remove tool, "Generative AI off" mode:   allowed / not allowed
[ ] Select Subject, masking:                 allowed / not allowed
[ ] Denoise and sharpening with AI:          allowed / not allowed
[ ] Stock and supplier files:                who checks them?

Before sending
[ ] Open the final file in Adobe's Inspect tool and read the metadata
[ ] Keep the original and the layered file
[ ] If one image used AI, say which one and what was done</code></pre>

<p>Adobe's Inspect tool is at <a href="https://contentauthenticity.adobe.com/inspect" target="_blank" rel="noopener">contentauthenticity.adobe.com/inspect</a>. Drop the export there, not the project file. The export is what the client will open. A clean result only means no record was found, so it supports your note. It does not replace it.</p>

<h2>Why someone who uses AI wants an off switch</h2>

<p>Because the choice of tool belongs to the job. On a film where everything is invented, I want every generator I can get. On a portrait of a real person that will run as a document, I want none, and I want to be able to say so without crossing my fingers.</p>

<p>A light switch is not a protest against electricity. It is how you get a dark room when the scene needs one.</p>

<p>What I still want is the spring version, in Premiere, with one line per feature. If you are following what Adobe does with AI in editing, I keep the current state in <a href="/blog/adobe-max-2026-premiere-agents-what-you-can-use-today/">the piece on Premiere's agents</a>. And if your doubt is about what happens to what you upload, that is another page: <a href="/blog/adobe-firefly-30-models-what-it-means-for-independent-creators/">Firefly and privacy</a>.</p>

<p><em>Sources, all read on December 18, 2026: <a href="https://blog.adobe.com/en/publish/2026/12/16/expanding-choice-control-transparency-over-generative-ai-across-creative-cloud" target="_blank" rel="noopener">Adobe Blog</a> | <a href="https://helpx.adobe.com/photoshop/desktop/generative-ai/turn-generative-ai-features-off-or-on.html" target="_blank" rel="noopener">Photoshop help</a> | <a href="https://helpx.adobe.com/lightroom/desktop/edit-photos/turn-generative-ai-features-off-or-on.html" target="_blank" rel="noopener">Lightroom help</a> | <a href="https://helpx.adobe.com/creative-cloud/apps/generative-ai/ai-content-labeling-faq.html" target="_blank" rel="noopener">Adobe labeling FAQ</a> | <a href="https://techcrunch.com/2026/12/16/adobe-will-let-photoshop-and-lightroom-users-turn-off-generative-ai/" target="_blank" rel="noopener">TechCrunch</a> | <a href="https://www.provideocoalition.com/adobe-adds-an-off-switch-for-generative-ai-in-photoshop-and-lightroom/" target="_blank" rel="noopener">ProVideo Coalition</a></em></p>
