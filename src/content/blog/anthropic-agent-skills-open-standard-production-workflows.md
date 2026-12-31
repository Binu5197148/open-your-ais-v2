---
id: "art-102"
title: "The Truth About Claude Skills and How to Use Them"
description: "Claude Skills are folders of instructions, not app connections. How to add one on any plan, free included, how to create your own, and a full one to copy."
pubDate: "2026-03-15"
updatedDate: "2026-12-31"
toolVersion: "2026-12"
category: "Automation"
tags:
  - "Workflow"
  - "Anthropic"
  - "Agent Skills"
  - "Open Standard"
  - "Workflow Automation"
  - "Figma"
  - "Notion"
  - "Zapier"
  - "Production Stack"
heroImage: "https://images.unsplash.com/photo-1680695918112-2909e0fc8796?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwyOXx8bmVvbiUyMGNpdHklMjBuaWdodCUyMHN0cmVldHxlbnwxfDB8fHwxNzc2NzI0MjcwfDA&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "9 min read"
---

<p>Claude Skills are folders. Inside each one there is a text file that says how a job is done, and Claude opens it when the job shows up. That is all a skill is. It does not log in to anything, it does not see your Figma, and it does not read your Notion.</p>

<p>I start there because an earlier version of this page got it wrong.</p>

<section class="article-note note-update">
<p><strong>Corrected December 31, 2026:</strong> the version from March said skills let Claude reach into Figma, Notion, Zapier and Stripe. They do not. That is what connectors do. It also said skills were for paid plans, and today they work on Free too. The page was rewritten from Anthropic's help center and the open specification, both read today.</p>
</section>

<h2>What are Claude Skills, and what are they not?</h2>

<p>Anthropic's own description is "folders of instructions, scripts, and resources" that Claude loads when a task needs them. Four things in Claude look alike from the outside, and mixing them is why people install the wrong one.</p>

<table>
<thead>
<tr><th>What</th><th>What it gives Claude</th><th>Example from a production</th></tr>
</thead>
<tbody>
<tr><td>Skill</td><td>A way of doing a task, opened only when that task comes up</td><td>How we check a cut before it goes to the client</td></tr>
<tr><td>Connector (MCP)</td><td>Access to another app or to data</td><td>Opening the brief that lives in Notion</td></tr>
<tr><td>Project</td><td>Background that is always there in that project's chats</td><td>The brand book and the script</td></tr>
<tr><td>Custom instructions</td><td>A preference for every conversation</td><td>Answer me in Portuguese, short</td></tr>
</tbody>
</table>

<p>A connector is the key to the room. A skill is what to do once you are inside. Partners such as Figma, Notion and Atlassian publish skills too, and Anthropic says those are designed to work together with the connector. Install only the skill and Claude will know the steps for a file it cannot open.</p>

<h2>How do you add skills to Claude?</h2>

<p>Skills are available on Free, Pro, Max, Ultra, Team and Enterprise. One switch comes first: in Settings, under Capabilities, code execution and file creation has to be on. If skills seem to be missing from your account, look there before anything else.</p>

<p>Then there are three doors.</p>

<ol>
<li><strong>Take one from the directory.</strong> Open your skills, click "+", then "Browse skills". Anthropic's own skills for Word, Excel, PowerPoint and PDF are already there for everyone, and Claude calls them by itself.</li>
<li><strong>Upload a ZIP.</strong> Click Plugins in the sidebar, then Add, then "Upload plugin". If your sidebar still says Customize, the path is Customize, Skills, "+", Create skill, "Upload a skill". The ZIP must contain the folder, with the file inside the folder. A ZIP with loose files at the top is the mistake the help page warns about.</li>
<li><strong>Drop the folder in Claude Code.</strong> Put it in <code>~/.claude/skills/</code> to have it in every project on that computer, or in <code>.claude/skills/</code> inside one project to have it only there.</li>
</ol>

<p>The ones I give away on this site are on <a href="/skills/">the skills page</a>, as ZIP files.</p>

<h2>How do you use a skill once it is there?</h2>

<p>Ask for the job. Claude reads the name and the description of every skill you have, and opens the full instructions only of the one that fits. That is why you can keep many of them without filling the conversation.</p>

<p>In Claude Code you can also call it by name, with a slash: <code>/client-delivery-check</code>.</p>

<p>If a skill never wakes up, the problem is almost always the description. "Helps with video" says nothing. "Run before sending any cut to a client" says when.</p>

<h2>How do you create a Claude skill?</h2>

<p>Write it, or show it.</p>

<p><strong>Show it.</strong> In Claude for Mac, inside Cowork, you can record your screen for about ten minutes while you do the task and talk through it. Claude watches and proposes the skill, and you read it before saving. It is on Pro, Max, Ultra and Team, not on Free, not on Enterprise and not on Windows. Close the client's files first. Everything on the screen is captured.</p>

<p><strong>Write it.</strong> One folder, one file called SKILL.md. On top go a name, up to 64 characters, and a description, up to 1,024. Below that, plain instructions, as you would brief a good freelancer on the first day.</p>

<p>Here is a complete one. Change the words and it is yours.</p>

<pre><code>---
name: client-delivery-check
description: Run before sending any cut to a client. Checks
  format, captions, loudness and file naming.
---

&#35; Client delivery check

Before a cut goes out, verify each item and report what fails.

1. Format matches the brief. If the brief says 9:16, a 16:9
   export is a fail, not a note.
2. Captions burned in for social, separate SRT for broadcast.
3. Loudness at the platform target. Say the measured number.
4. Filename carries client, project, version and date.
5. First frame is not black and last frame is not a cut to black
   unless the brief asked for it.

Report as a short list. Say PASS or FAIL per item, then the one
thing you would fix first.
</code></pre>

<p>Notice what is in there. No magic words. A list of things that go wrong on delivery day, written by someone who has had them go wrong. The model did not know that a black first frame is a problem in a feed. Now it does.</p>

<h2>Do Claude Skills work outside Claude?</h2>

<p>Yes, and this is the part I would not skip. Anthropic introduced the format in October 2025 and published it as an open standard that December. The <a href="https://agentskills.io/clients" target="_blank" rel="noopener">list of products that read it</a> includes Cursor, VS Code, GitHub Copilot, Gemini CLI, OpenCode and Goose.</p>

<p>So the folder you write is not a bet on one company. Tools change owner, change price, lose a model. The way you check a cut stays yours, in a text file you can open in ten years.</p>

<p>The fine print: the format travels, the surroundings may not. A skill that depends on a script, a paid account or a connector needs those on the other side too.</p>

<h2>Before you install someone else's</h2>

<p>A skill can carry code, and it gives orders to an assistant that has access to your files. Read the SKILL.md. It is text, it takes two minutes. Look for three things: what it deletes or overwrites, where it sends anything, and what it assumes about the computer of the person who wrote it.</p>

<p>I keep a longer version of that habit in <a href="/blog/5-week-skills-04-the-step-you-never-chose/">the six step check for Claude Code skills</a>, and the scanners I looked at are in <a href="/blog/5-week-skills-05-the-check-the-install-skips/">four scans to run before you install</a>.</p>

<p>I write skills for my own work, and the reason is not speed. It is that writing one forces me to say what I do. Half of the first draft is always "you know, make it good". The other half is the job.</p>

<section class="article-note note-sources">
<h2>Sources, read on December 31, 2026</h2>
<ul>
<li>Claude Help Center: <a href="https://support.claude.com/en/articles/12512176-what-are-skills" target="_blank" rel="noopener">What are skills?</a>, <a href="https://support.claude.com/en/articles/12512180-use-skills-in-claude" target="_blank" rel="noopener">Use skills in Claude</a> and <a href="https://support.claude.com/en/articles/12512198-how-to-create-custom-skills" target="_blank" rel="noopener">How to create custom skills</a></li>
<li><a href="https://code.claude.com/docs/en/skills" target="_blank" rel="noopener">Claude Code documentation: skills</a> (folders and slash command)</li>
<li><a href="https://agentskills.io/home" target="_blank" rel="noopener">Agent Skills specification</a> and its client list</li>
<li><a href="https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills" target="_blank" rel="noopener">Anthropic's engineering post on Agent Skills</a>, and <a href="https://the-decoder.com/anthropic-publishes-agent-skills-as-an-open-standard-for-ai-platforms/" target="_blank" rel="noopener">The Decoder on the open standard</a></li>
</ul>
<p>Documentary reading. The menus are described as the help center describes them today and may move.</p>
</section>
