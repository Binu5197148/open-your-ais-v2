---
id: "art-163"
title: "Why AI Can't Pick Your Best Takes"
description: "How to use AI for video editing in December 2026: which jobs to hand over in Premiere and Resolve, which to keep, and a sheet to copy before the first cut."
pubDate: "2026-08-12"
updatedDate: "2026-12-29"
toolVersion: "2026-12"
category: "AI"
tags:
  - "AI Video Editing"
  - "Post-Production"
  - "Filmmaking"
  - "Workflow"
  - "Craft"
heroImage: "https://images.unsplash.com/photo-1558970439-add78fc68990?auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "7 min read"
---

<section class="article-note note-update">
<h2>Update</h2>
<p>Updated December 29, 2026. AI video editing moved since August: Premiere 27.0 shipped in November, and DaVinci Resolve Studio now lets Claude work inside a project. The tool list is current as of today, and there is a new section on how to split the edit, with a sheet to copy. The Locarno part is from August and stays as it was reported.</p>
</section>

<p>Locarno Pro, the industry arm of the 79th Locarno Film Festival, closed on August 11 after six days built around a single theme: films versus formula, algorithms, consolidation and creative freedom. More than a thousand industry professionals were there. The 15th edition of its StepIn think tank spent a full day on how power, data and AI are reshaping independent cinema. Down the road, on August 10, a film assembled partly from AI-generated imagery premiered Out of Competition at the same festival. For AI video editing in 2026, that week was the whole picture in miniature.</p>

<p>The panels were about the algorithm deciding what gets seen. The film was about a director deciding what gets shown. Those are not the same fight, and the second one is the one you can win this week.</p>

<h2>How do you use AI for video editing?</h2>

<p>Give it the jobs that have a right answer. Keep the ones that depend on what the film is trying to say. In December 2026 the line falls about here:</p>

<table>
<thead>
<tr><th>Job</th><th>Who does it</th><th>Where, today</th></tr>
</thead>
<tbody>
<tr><td>Removing silence, filler words, false starts</td><td>AI, then you listen</td><td>Resolve Studio with an assistant, Descript, or <a href="/blog/claude-video-editing-routes-free-cut-script/">a free script with Claude</a></td></tr>
<tr><td>Masks and tracking</td><td>AI, then you check the edges</td><td><a href="/blog/adobe-premiere-26-ai-object-mask-what-editors-actually-get/">Object Mask in Premiere</a></td></tr>
<tr><td>Syncing cameras, sorting bins, stringing clips in script order</td><td>AI, in beta</td><td><a href="/blog/adobe-max-2026-premiere-agents-what-you-can-use-today/">Premiere's assistant</a></td></tr>
<tr><td>A first draft from loose clips</td><td>AI, to argue with</td><td><a href="/blog/adobe-quick-cut-ai-editor-honest-director-review/">Adobe Quick Cut</a></td></tr>
<tr><td>Choosing the take</td><td>You</td><td>The chair</td></tr>
<tr><td>What to leave out</td><td>You</td><td>The chair</td></tr>
</tbody>
</table>

<p>Before the first cut, fill this in. It takes five minutes and it can be pasted into any assistant.</p>

<pre><code>EDIT SPLIT

What the viewer must feel or know at the end:
Length and format:

AI MAY DO THIS WITHOUT ASKING
- Sync cameras and sound
- Label clips by scene and take
- Transcribe

AI MAY PROPOSE, I APPROVE
- Pauses to shorten (list the times)
- False starts to remove (quote the words)
- Captions (I read every name)

AI DOES NOT TOUCH
- Which take is used
- Pauses inside a performance:
- The order of the scenes
- The last shot

TAKES I ALREADY CHOSE, AND WHY
- Scene:        Take:        Reason:</code></pre>

<p>The last block is the one that matters. If you cannot write the reason, you have not chosen the take yet.</p>

<h2>What Locarno Pro argued about</h2>

<p>The framing at Locarno was distribution and power. Streaming platforms shaping creative choices upstream. Data and algorithms sitting in greenlight decisions. Mergers concentrating who gets to say yes. Giona A. Nazzaro, who runs the festival, has been making the case that the job now is to liberate spectators in the age of the algorithm.</p>

<p>That is a real problem and I do not want to wave it away. But it is a problem about who sees your film. It is not a problem about whether your film is any good.</p>

<p>Those got separated in the last two years, and most of the conversation has not caught up. The bottleneck used to be production. Getting the image at all was the hard part. Now the image is cheap and the bottleneck moved to two places at once: discovery on one end, and judgment on the other.</p>

<p>Discovery is mostly out of your hands today. Judgment never left them.</p>

<h2>Does AI video editing replace the editor?</h2>

<p>No, and the reason is more specific than the usual reassurance.</p>

<p>Look at what the tools do today. Premiere has an AI Assistant, still in beta, that syncs, sorts and strings clips together inside an open project. Object Mask, from Premiere 26.0, tracks a moving subject from a hover and a click. DaVinci Resolve Studio connects to Claude, and since the December update that covers <a href="https://www.cined.com/davinci-resolve-21-2-1-released-ambisonic-microphone-support-2048-audio-buses-panasonic-v-log-rw2/" target="_blank" rel="noopener">transcription, silence removal, clip organization and timeline rendering</a>. On the generation side, <a href="/blog/kling-4-5-preview-draft-mode-cost/">Kling 4.5 Preview</a> goes up to 45 seconds in one generation.</p>

<p>Read that list again and notice what every single item has in common. They all execute a decision. Not one of them makes one.</p>

<p>Object Mask does not know whether the subject should be isolated. Silence removal does not know that the pause was the performance. The assistant does not know why you are on this shot and not the other one. These tools compress the distance between deciding and seeing the result, which is enormous, and they are the reason a small team can now finish work that used to need a floor of people. That is real leverage and I use it daily.</p>

<p>But leverage on execution is not authorship. The edit is a sequence of judgments about meaning, rhythm and withholding. Nothing in the current stack has an opinion about any of those. Ask it to cut a scene and it will cut a scene. It will not tell you the scene should not exist.</p>

<h2>Where AI enters my edit</h2>

<p>My working stack runs through one hub at a time, Higgsfield or Magnific, with Kling, Seedance, Nano Banana Pro and Gemini Omni reached from there, and Premiere Pro as the room where it all gets decided, with After Effects and Resolve alongside. Here is roughly how the labor divides on a real job:</p>

<ul>
<li><strong>Generation is a sketch stage, not a delivery stage.</strong> I use it the way I once used storyboards and animatics. Fast, disposable, meant to be argued with. The mistake I see constantly is treating the first good-looking output as the answer instead of as a proposal.</li>
<li><strong>Cleanup is where automation pays.</strong> Masking, tracking, silence passes, caption passes. This is mechanical work with a correct answer, which is exactly where a machine should be. Handing it over buys back hours with no cost to the film.</li>
<li><strong>Selection stays manual, always.</strong> Which take. Which frame to cut on. What to leave out. I have never once been able to delegate this, and every time I tried, the result was competent and dead.</li>
<li><strong>Sound and timing get decided last and by ear.</strong> A cut that reads fine on paper can be a half second wrong, and no tool has told me that yet.</li>
</ul>

<p>If you want the generation half of this in detail, I wrote up <a href="/blog/how-to-use-seedance-2-5-director-prompting-method/">a director's prompting method for Seedance</a>. For the finishing half, <a href="/blog/ai-color-grading-davinci-resolve-colourlab-production-guide/">how AI color grading fits a professional post workflow</a> covers where I let it in and where I do not.</p>

<h2>The cut is the argument</h2>

<p>I acted and wrote on a talk show years ago, the Ronald Rios Talk Show. Television teaches you something features hide: the material is never the problem. You always have more than you can use. The show is decided in what you throw away, under time pressure, with an audience waiting.</p>

<p>That is the skill that transferred intact into 2026. Not the camera knowledge, though that helps. The willingness to cut something good because it does not serve the thing.</p>

<p>An AI tool will never volunteer that. It has no stake in the argument you are making, because it does not know you are making one. It optimizes for the request. You are responsible for whether the request was worth making.</p>

<p>This is why I keep saying the tool amplifies what you bring. Feed it a thin idea and you get a polished thin idea, faster, at 4K. The polish fools people for about a week. Then it does not.</p>

<h2>Why the Locarno panel and the Locarno film are the same story</h2>

<p>Put the two halves of that week back together and the shape is clear.</p>

<p>The industry side worries that formula will win because algorithms reward formula. They are probably right about the incentive. But the algorithm can only rank what exists. It cannot make anyone's work specific, and specific is the only thing that has ever traveled.</p>

<p>The film that played out of competition made its case by being unmistakably somebody's. Somebody chose the archive. Somebody chose which generated frames earned a place next to it. Somebody chose the seam. That is not a technology story even though technology is all over it.</p>

<p>Not because AI is unimportant to how that film exists. Because AI is not where the film's meaning came from.</p>

<h2>What I would tell someone starting today</h2>

<p>Learn to edit. Seriously, as a craft, before you learn any of the generation tools well.</p>

<p>This is the opposite of the common advice and I will defend it. The generation tools change every quarter and each new one is easier than the last. Prompting skill has a short half-life; I have watched techniques from a year ago become unnecessary. Editing does not decay like that. The judgment behind a cut is the same judgment it was fifty years ago, and it is the part that is still scarce.</p>

<p>The people I see doing the best work with AI right now are not the ones with the best prompts. They are the ones who already knew what they were trying to say and picked up a faster way to say it. The tool found them mid-sentence.</p>

<p>Everything upstream of the timeline is getting cheaper and will keep getting cheaper. The timeline is where it becomes a film. That has not moved, and in one week in Locarno a thousand people argued about the algorithm while somebody proved it in a theater down the road.</p>

<section class="article-note note-correction">
<h2>Correction</h2>
<p>Corrected Aug 16, 2026: biographical accuracy. Ulisses Balbino was an actor and writer on the Ronald Rios Talk Show, not its director or producer. Earlier wording claimed a directing and producing credit he does not hold and it has been fixed here.</p>
</section>

<section class="article-note note-sources">
<h2>Sources and verification</h2>
<p>Added December 29, 2026: <a href="https://www.cined.com/davinci-resolve-21-2-1-released-ambisonic-microphone-support-2048-audio-buses-panasonic-v-log-rw2/" target="_blank" rel="noopener">CineD on DaVinci Resolve 21.2.1</a>, <a href="https://www.blackmagicdesign.com/media/partial/release/20260908-03" target="_blank" rel="noopener">Blackmagic Design on Resolve 21.1</a>, <a href="https://community.adobe.com/announcements-727/welcome-to-adobe-premiere-27-0-1655028" target="_blank" rel="noopener">Adobe on Premiere 27.0</a>, <a href="https://claude.com/connectors/descript" target="_blank" rel="noopener">the Descript connector for Claude</a>. These tools were read about, not tested, for this update.</p>
<p>Facts verified August 12, 2026 against independent sources: 79th Locarno Film Festival dates (5-15 August 2026) per locarnofestival.ch press releases, en.wikipedia.org/wiki/79th_Locarno_Film_Festival and screendaily.com; Locarno Pro 2026 running 6-11 August with the theme "Films vs. Formula: Algorithms, Consolidation and Creative Freedom" and the 15th edition of its StepIn think tank, per hollywoodreporter.com ("Locarno Pro Takes on the Big Issues", 2026) and deadline.com ("Locarno Gets Down To Business With Talk On AI, Algorithms, Investment", August 2026); "more than 1,000 industry professionals" figure per Deadline; Giona A. Nazzaro on liberating spectators in the age of the algorithm per deadline.com ("Locarno Film Festival Head Giona A. Nazzaro Takes On The Algorithm", August 2026); Edgar Pera's "Asphalt Guerrilla" premiering Out of Competition on 10 August 2026 per hollywoodreporter.com and micropsiacine.com; Adobe Premiere AI Assistant announced in public beta on 18 June 2026 per news.adobe.com; Premiere 26.0 AI Object Mask per provideocoalition.com and postperspective.com (Sundance 2026 cycle); Kling 3.0 native 4K and 15-second clips per the Kuaishou/Kling 3.0 launch release (February 2026). No claim here about any tool's performance is reported as fact beyond these sources; everything else is first-hand opinion from my own edits.</p>
</section>
