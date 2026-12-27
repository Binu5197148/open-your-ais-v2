---
id: "art-218"
title: "OpenAI's GPT-Ada: How to Get Access (And Why)"
description: "GPT-Ada builds animation as an editable 3D scene, not a clip. Who can use it today, what OpenAI left off the page, and what to open while you wait."
pubDate: "2026-12-27"
toolVersion: "2026-12"
category: "AI"
tags:
  - "GPT-Ada"
  - "OpenAI Voyager"
  - "OpenAI"
  - "3D Animation"
  - "Blender"
heroImage: "https://images.unsplash.com/photo-1709114776916-e6e48708bbbe?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwyfHxtYXJpb25ldHRlJTIwcHVwcGV0JTIwc3RyaW5nc3xlbnwxfDB8fHwxNzk4NDE0OTc2fDA&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "7 min read"
---

<p>GPT-Ada is not in ChatGPT, and no paid plan unlocks it. OpenAI announced the model on December 21, 2026, inside an invitation program called Voyager. Two days later it showed what the model does for animation: a goat, a scarf, a storm, a dinosaur valley, every one of them built as a 3D scene that a person can open and change.</p>

<p>That last part is why a director should care. A video model hands you a clip. This hands you the set.</p>

<p>Scope first. I read OpenAI's <a href="https://openai.com/index/voyager/" target="_blank" rel="noopener">Voyager announcement</a>, the <a href="https://openai.com/index/animating-worlds/" target="_blank" rel="noopener">animation preview</a>, the <a href="https://openai.com/index/next-generation-game-development/" target="_blank" rel="noopener">game development post</a> and the <a href="https://openai.com/form/voyager/" target="_blank" rel="noopener">access form</a> on December 27, 2026. I do not have access. This is a reading of the documents, not a test.</p>

<h2>What is GPT-Ada?</h2>

<p>A model that writes code and operates professional 3D software. OpenAI says it creates "the characters, environments, and camera movements that make up an animated film," and that artists can edit each of those separately. It is named after Ada Lovelace, and animation is one item on a list that also has chip design and robotics.</p>

<p>It helps to put the two kinds of tool side by side:</p>

<table>
<thead>
<tr><th>Question on set</th><th>Video model (Seedance, Kling)</th><th>GPT-Ada, as OpenAI describes it</th></tr>
</thead>
<tbody>
<tr><td>What do you receive?</td><td>A finished clip</td><td>A 3D scene, then a render of it</td></tr>
<tr><td>Client wants sunset, not noon</td><td>Generate again, and hope the rest holds</td><td>Change the light, keep the scene</td></tr>
<tr><td>Client wants the camera lower</td><td>Generate again</td><td>Move the camera</td></tr>
<tr><td>Where does it look strongest?</td><td>Live action, faces, texture</td><td>Animation, physics, designed worlds</td></tr>
<tr><td>Can you open it today?</td><td>Yes</td><td>Only by invitation</td></tr>
</tbody>
</table>

<p>I have directed stop motion for a food brand, and this is the closest thing to it I have seen from an AI lab. In stop motion the puppet exists. If the arm is wrong, you move the arm. You do not build another puppet and pray it has the same face.</p>

<h2>How do you get access to GPT-Ada?</h2>

<p>There is one door, and it is a form.</p>

<ol>
<li>Open the <a href="https://openai.com/form/voyager/" target="_blank" rel="noopener">Voyager interest form</a>. It is written for companies and asks for a business email, the company name and its size. The smallest size on the list is 1 to 50 people, so a small studio can fill it in.</li>
<li>Pick the field. "Animation and game development" is one of the options.</li>
<li>Answer the question that decides it: the hardest technical challenge you would like to solve with OpenAI.</li>
<li>Read the line at the bottom. Registering interest does not guarantee access.</li>
</ol>

<p>Partners who get in can use it in Codex, through the OpenAI API and on partner platforms. In some cases they do not touch the model at all: OpenAI's own researchers run the experiment for them. The names on the page are AMD, Shopify, Higgsfield, Epic Games and Diode Computers.</p>

<p>Is there a price? Not on any page I read. Is there a public date? No. OpenAI says it plans to bring many of these capabilities to its widely available models, without saying when. It also says access goes out for specific uses, because the model reached the "Critical" level for cybersecurity in OpenAI's own safety framework.</p>

<p>If a site sells you GPT-Ada access this week, close the tab.</p>

<h2>What did OpenAI show, and what did it leave out?</h2>

<p>The demos are good. In one, the wind moves a scarf until it catches on a goat's horns, all inside one continuous simulation. In another, lightning lights the clouds through more than 12 million calculated light paths. The most useful one for a director is the least spectacular: a dinosaur valley changed eleven times by typed notes. Sunset. Trees. Rain. Red dust. Three horns. Close on the eye.</p>

<p>Now the reading between the lines. Four things to know before you show this to a client:</p>

<ul>
<li><strong>The best results are slow.</strong> The game post shows quality rising with the effort setting, and prints the run time. At the setting it displays first, "Persistent, 12 h," the character model, the walk cycle and the effects pass each took just over twelve hours. That is three overnight jobs for one ferret astronaut, not a chat reply.</li>
<li><strong>One prompt was not one try.</strong> The caption on the launch video says everything was made from a single prompt in a single run, and also that the prompt was refined over several iterations first. How many is not stated.</li>
<li><strong>Some demos are not credited to GPT-Ada.</strong> The rally car in the wet forest, built in Blender, is credited to "a Voyager candidate model." It may be a relative. It is not the same name.</li>
<li><strong>The failures are mentioned, not shown.</strong> OpenAI says animators showed it where the models are useful and where they fall short. The page has the first list. I looked for the second and it is not there.</li>
</ul>

<p>One thing on that page is free to take: OpenAI printed the full prompts for the character model, the animation and the effects, and says they are there so you can run your own tests. They work as briefs for any model that drives Blender. Start with the first one. It is the best written note on how to ask for a clean 3D character that I have read from a vendor.</p>

<h2>How good is it next to what you can use now?</h2>

<p>There is one public scoreboard, and it needs a warning label. Higgsfield runs a <a href="https://higgsfield.ai/arena?board=llm&amp;case=blender+recreation" target="_blank" rel="noopener">blind vote on models that recreate a scene in Blender</a> by writing scripts. Higgsfield is also a Voyager partner, so it is not a neutral referee. Higgsfield is also the hub I work in, so I am not a neutral reader either. This is the board as it stood on December 27:</p>

<table>
<thead>
<tr><th>Model</th><th>Score</th><th>Margin</th><th>Can you use it today?</th></tr>
</thead>
<tbody>
<tr><td>GPT-Ada</td><td>1,436</td><td>±63</td><td>No, partners only</td></tr>
<tr><td>Claude Opus 5.6</td><td>1,285</td><td>±65</td><td>Yes, from the Pro plan up</td></tr>
<tr><td>GPT-6.3 Astra</td><td>1,213</td><td>±62</td><td>Yes</td></tr>
<tr><td>Claude Sonnet 5.6</td><td>1,123</td><td>±53</td><td>Yes, on the free plan</td></tr>
</tbody>
</table>

<p>The gap at the top is bigger than the margins. Second and third place overlap, and both are models you can open tonight. They work the same way: the model writes code, the code builds the scene, the scene stays editable.</p>

<h2>What can you use while you wait?</h2>

<ul>
<li><strong>For a blockout you can edit:</strong> Claude connected to Blender. The setup and its limits are in <a href="/blog/blender-mcp-claude-blockout-previs-director-workflow/">the Blender MCP workflow</a>.</li>
<li><strong>For a shot rendered from code:</strong> <a href="/blog/claude-opus-5-6-video-animation-3d-price-what-changed/">Claude Opus 5.6</a>, with prices and a brief to copy.</li>
<li><strong>For type, charts and versions of the same spot:</strong> <a href="/blog/remotion-claude-code-video-variations-director-method/">Remotion driven by Claude</a>.</li>
<li><strong>For anime with a finished look:</strong> a video model is still the short road. <a href="/blog/higgsfield-anime-studio-price-settings-what-runs-underneath/">Higgsfield Anime Studio</a> has the price per second.</li>
</ul>

<h2>The note sheet for an editable scene</h2>

<p>Working on a scene you can edit takes a different kind of note. With a clip you describe the whole thing again. With a scene you say what changes and, more important, what must not. This sheet works today with Blender and Claude, and it is how I would walk into Voyager if the door opened:</p>

<pre><code>SCENE CHANGE NOTE

Scene file:                    Version:
What this shot is for, one sentence:

LOCKED. Do not touch:
[ ] Character design    [ ] Camera path    [ ] Timing
[ ] Light               [ ] Set            [ ] Sound

CHANGE ONE THING
Element:
From:
To:
Why (what the viewer should feel that they do not feel now):

SHOW ME BEFORE THE FULL RENDER
- Same three frames as the last version: first, middle, last
- A list of every object or setting you changed
- Anything you changed that I did not ask for

DELIVER
- The scene file, not only the video
- Objects named so another person can find them
- Run time and cost of this version

DECISION
Keep / go back to version __ / try again because:</code></pre>

<p>The line that saves you is "anything you changed that I did not ask for." The second one is asking for the scene file. If a supplier shows you an "editable" animation and delivers only an MP4, you bought a clip.</p>

<h2>Why the invitation matters less than it looks</h2>

<p>Most people will read this as a story about a locked door. I read it as a story about what is being automated. Modeling, simulation, rendering, the cloth on the horns. Weeks of technical work that small teams could never afford.</p>

<p>Look at the dinosaur page again. Eleven versions of one valley, each one good looking. Nobody on that page says which one is the film. The model can make the rain arrive. Somebody still has to know that the scene needed rain.</p>

<p>That part never had a waiting list.</p>

<section class="article-note note-sources">
<h2>Sources</h2>
<p>Read on December 27, 2026. Documentary analysis; GPT-Ada was not used for this article.</p>
<ul>
<li><a href="https://openai.com/index/voyager/" target="_blank" rel="noopener">OpenAI: Introducing OpenAI Voyager</a> (partners, availability, safety level, launch video caption, rally car)</li>
<li><a href="https://openai.com/index/animating-worlds/" target="_blank" rel="noopener">OpenAI: Animating worlds</a> (animation studies, the dinosaur scene, sound)</li>
<li><a href="https://openai.com/index/next-generation-game-development/" target="_blank" rel="noopener">OpenAI: The next generation of game development, December 21, 2026</a> (CRITTERZ game, run times)</li>
<li><a href="https://openai.com/form/voyager/" target="_blank" rel="noopener">OpenAI: Voyager interest form</a></li>
<li><a href="https://betanews.com/article/gpt-ada-model-openai-voyager/" target="_blank" rel="noopener">BetaNews: OpenAI Voyager opens unreleased GPT-Ada to select partners</a> (independent report)</li>
<li><a href="https://higgsfield.ai/arena?board=llm&amp;case=blender+recreation" target="_blank" rel="noopener">Higgsfield Arena: Blender Recreation board</a></li>
</ul>
</section>
