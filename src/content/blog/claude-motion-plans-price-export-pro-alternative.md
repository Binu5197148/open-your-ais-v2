---
id: "art-220"
title: "Claude Motion: Why Pro Users Can't Use It"
description: "Claude Motion left beta on December 17 for Team and Enterprise only. What it makes, what it exports, the cheapest way in, and what to use on a Pro plan."
pubDate: "2026-12-28"
toolVersion: "2026-12"
category: "AI"
tags:
  - "Claude Motion"
  - "Motion Graphics"
  - "Claude"
  - "Anthropic"
  - "Pricing"
heroImage: "https://images.unsplash.com/photo-1634335572482-c43700ecbc23?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwxfHxrZXlob2xlJTIwbGlnaHQlMjBkb29yJTIwZGFya3xlbnwxfDB8fHwxNzk4NDUyNzQ0fDA&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "7 min read"
---

<p>Claude Motion came out of beta on December 17, 2026, and it is still closed to most people who search for it. Anthropic's <a href="https://claude.com/pricing" target="_blank" rel="noopener">pricing page</a> marks it No on Free, No on Pro, No on Max and No on Ultra. You can pay $200 a month for the largest personal plan and the button is not there. A company with two people on the Team plan has it.</p>

<p>So if a tutorial told you to open Claude Motion and you could not find it, you did nothing wrong. You are on the wrong plan.</p>

<p>Scope first. I read Anthropic's <a href="https://claude.com/changelog/claude-motion-is-now-generally-available" target="_blank" rel="noopener">release note</a>, the <a href="https://support.claude.com/en/articles/17454997-get-started-with-claude-motion" target="_blank" rel="noopener">official guide</a> and the pricing page on December 28, 2026. I did not make an animation with it for this article. This is a reading of the documents, and it ends with a brief you can copy that works with or without Motion.</p>

<h2>What is Claude Motion?</h2>

<p>It is a feature inside the Claude app that turns your text, charts, shapes and images into a short animation. Claude writes code, the code moves the elements, and the result plays like a video. Anthropic says it plainly in the guide: there is no video generation model in it, so it does not create realistic footage or people.</p>

<p>That is the limit, and it is also the reason to want it. A video model gives you a clip, and a wrong number means generating the clip again. Here the number is a line of code. Ask for "change the Q3 number to 18%" and everything else stays where it was.</p>

<p>One warning about the name. Many people type "claude motion" when they mean any motion graphics made with Claude. That is a wider thing, it works on a Pro plan, and I get to it below.</p>

<h2>Who can use Claude Motion, and what does it cost?</h2>

<p>There is no separate price. It comes with the plan and draws from the plan's usage limit. The guide says longer and more complex animations use more of that limit than a typical message, without giving a figure.</p>

<table>
<thead>
<tr><th>Plan</th><th>Price on December 28, 2026</th><th>Claude Motion</th></tr>
</thead>
<tbody>
<tr><td>Free</td><td>$0</td><td>No</td></tr>
<tr><td>Pro</td><td>$20 a month, or $17 paid yearly</td><td>No</td></tr>
<tr><td>Max</td><td>$100 a month</td><td>No</td></tr>
<tr><td>Ultra</td><td>$200 a month</td><td>No</td></tr>
<tr><td>Team, standard seat</td><td>$25 a month per seat, or $20 paid yearly</td><td>Yes, on by default</td></tr>
<tr><td>Enterprise</td><td>$20 per seat plus usage, 20 seats minimum</td><td>Yes. On by default from January 6, 2027</td></tr>
</tbody>
</table>

<p>Team starts at two people. So the cheapest door is two standard seats: $50 a month, or $40 a month if you pay the year. Taxes are not included. For a studio with a partner or an editor on staff that is a small number. For one freelancer it means paying for an empty chair.</p>

<p>On Enterprise, the January 6 switch has exceptions. Organizations with a HIPAA setup, zero data retention or their own encryption keys do not get it by default, and an owner who already chose a setting keeps it. If you work inside a big client and the option is missing, the person to ask is the owner of the account, under Organization settings, then Artifacts.</p>

<h2>How do you use Claude Motion?</h2>

<ol>
<li>Open a chat and ask for an animation, or select "Output" in the message box and choose "Motion." You can also start from a Motion template in the Artifacts tab.</li>
<li>Attach the report, the data or the images. The guide insists on this, and it is right: without your material you get a generic animation about nothing.</li>
<li>Say who will watch it, where it will play and how long it should be.</li>
<li>Correct it in the chat, or change it by hand in the editor.</li>
<li>Click "Share," go to "Export," and choose the format.</li>
</ol>

<h2>What does it export, and where does it stop?</h2>

<p>This is the part to read before promising anything to a client.</p>

<ul>
<li><strong>Formats.</strong> MP4 or GIF, the whole animation or one scene. If the background is clear, also MOV, which is what an editor wants for placing a lower third over footage.</li>
<li><strong>Length.</strong> The guide sets five minutes as the limit when you add your own video. Up to 12 clips, 60 seconds from each.</li>
<li><strong>Resolution and frame rate.</strong> The guide does not say. I looked. Export a test before you put it on a delivery sheet.</li>
<li><strong>Music and effects.</strong> Made from code. There are no licensed tracks and you cannot upload an audio file. If the piece needs a real song, leave the music out and add it in your editor.</li>
<li><strong>Voice.</strong> Claude can narrate. In the EU and EEA the exported video leaves without that voice. In South Korea it leaves with an "AI-generated voice" label. Your own voice, recorded in the editor, stays in the export.</li>
<li><strong>Privacy.</strong> Animations start private. When you share one, anyone who can open it can see the video you put inside, and hiding your face in a recording does not remove it from the saved file.</li>
</ul>

<p>The voice rule is the one that would catch a producer. You approve the piece in the app with the narration, export it in Lisbon, and the file is silent where the voice was. The guide says Motion warns you before the export. Read the warning.</p>

<h2>What can you use on a Pro plan?</h2>

<p>The same idea, outside the button. Pro includes Claude Code, and Claude Code can write animation as code using open projects. You get more control and you lose the friendly editor.</p>

<ul>
<li><strong>HyperFrames</strong> writes video in plain HTML and is free under Apache 2.0.</li>
<li><strong>Remotion</strong> writes video in React. Free up to three people, paid for bigger companies. The comparison, with licenses and prices, is in <a href="/blog/hyperframes-vs-remotion-license-price-which-to-install/">HyperFrames vs Remotion</a>.</li>
<li><strong>A hand drawn look</strong> has its own skill. That one and three others are in <a href="/blog/claude-animation-skill-free-or-paid-which-to-install/">which Claude animation skill to install</a>.</li>
<li><strong>3D drawn by code</strong> depends more on the model than on the tool. I covered it in <a href="/blog/claude-opus-5-6-video-animation-3d-price-what-changed/">what changed with Opus 5.6</a>.</li>
</ul>

<p>My own work goes through this second road. When a piece needs variations, I use <a href="/blog/remotion-claude-code-video-variations-director-method/">Remotion driven by Claude</a>, because a template I own can be rendered again next year, on any plan, by anybody I send the folder to.</p>

<table>
<thead>
<tr><th>Your situation</th><th>Where I would start</th></tr>
</thead>
<tbody>
<tr><td>Already on Team, need a chart for Thursday</td><td>Claude Motion</td></tr>
<tr><td>Alone, on Pro, comfortable with a terminal</td><td>HyperFrames or Remotion</td></tr>
<tr><td>Forty versions of the same spot</td><td>Remotion</td></tr>
<tr><td>People, faces, real places</td><td>A video model or a camera. None of the above</td></tr>
</tbody>
</table>

<h2>The brief to copy</h2>

<p>It works in Motion, and it works pasted into Claude Code with either project above. The point is to make the decisions before the machine makes them for you.</p>

<pre><code>MOTION BRIEF

Who watches this, and where (phone, meeting room, stage):
Length in seconds:
Format: 16:9 / 9:16 / 1:1

THE ONE THING they must remember when it ends:

MATERIAL (attach it, do not describe it)
- Data file:
- Logo and fonts:
- Images:

SCENES (one idea per scene, maximum five)
1. On screen:            Seconds:
2. On screen:            Seconds:
3. On screen:            Seconds:

WHAT MOVES, AND WHY
- The element that moves first:
- What must stay still while it moves:

RULES
- Every number comes from the attached file. If it is not there, ask me.
- No text on screen for less time than it takes to read it aloud.
- No movement without a reason you can say in one sentence.

BEFORE EXPORT, SHOW ME
- The list of every number on screen and the cell it came from
- One still frame of each scene</code></pre>

<p>Do not skip the last block. An animated chart with a wrong number is worse than a slide with a wrong number, because movement makes people believe it.</p>

<h2>What the button does not decide</h2>

<p>Motion graphics has always had this trap. Everything can move, so everything moves. The bar grows, the title slides, the icon spins, and nobody remembers the number.</p>

<p>Claude Motion makes the movement cheap for a team of two. It does not know that the whole piece exists for one figure on second nineteen, and that the other eighteen seconds should be quiet so people can see it. That has to be in the brief. It was the director's note before there was a button, and it works the same without one.</p>

<section class="article-note note-sources">
<h2>Sources</h2>
<p>Read on December 28, 2026. Documentary analysis; Claude Motion was not used for this article. The seat calculation is mine, from the prices on the page.</p>
<ul>
<li><a href="https://claude.com/changelog/claude-motion-is-now-generally-available" target="_blank" rel="noopener">Anthropic: Claude Motion is now generally available, December 17, 2026</a></li>
<li><a href="https://support.claude.com/en/articles/17454997-get-started-with-claude-motion" target="_blank" rel="noopener">Anthropic Help Center: Get started with Claude Motion</a> (formats, limits, sound, voice, Enterprise date)</li>
<li><a href="https://claude.com/pricing" target="_blank" rel="noopener">Anthropic: plans and pricing</a></li>
<li><a href="https://runway.com/news/company-news/runway-claude-motion" target="_blank" rel="noopener">Runway: Runway is in Claude Motion, October 8, 2026</a> (launch date and plans, from a launch partner)</li>
<li><a href="https://www.digitaltrends.com/computing/claude-can-now-build-live-dashboards-and-animated-explainers-from-your-data/" target="_blank" rel="noopener">Digital Trends: Claude can now build live dashboards and animated explainers</a> (independent report of the October launch)</li>
</ul>
</section>
