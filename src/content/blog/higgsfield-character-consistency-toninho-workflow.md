---
title: "How to Build the Perfect AI Character Sheet"
description: "An AI character sheet keeps the same person in every shot. What goes in it, a prompt to make one, when to use Elements or Soul ID, and a free kit to download."
pubDate: "2026-09-10"
toolVersion: "2027-01"
updatedDate: "2027-01-01"
category: "Filmmaking"
tags:
  - "Higgsfield"
  - "Seedance"
  - "Character Consistency"
  - "Creative Workflow"
heroImage: "https://openyourais.com/images/cases/toninho/bianchi-sheet.webp"
author: "Ulisses Balbino"
readTime: "7 min read"
---

<p>An AI character sheet is one image that shows who the person is before you ask for any scene: the face up close, the body from the front and the back, the clothes that do not change. Without it, the model invents the person again in every shot.</p>

<p><em>Updated January 1, 2027. New in this version: what goes in the sheet and a prompt to make one, a table to choose between a sheet, an Element and a Soul ID, and a section on faces that hold while still and drift when they move fast. The method did not change.</em></p>

<p>In September 2026, I put the reference and prompt lessons from <em>A Saga de Toninho Sagatiba</em> into a skill called Seedance Lab. I had used Claude with Higgsfield to turn characters from my improvised WhatsApp recordings into scenes. Keeping the same person recognizable across those scenes required decisions I could inspect and repeat.</p>

<p>This tutorial is a small exercise based on that production. The images are actual development assets; the teaching prompt below is a new example. It is not a transcript of a successful generation, and I have not run a new video test for this article. The broader story, including the original voice performances, is in <a href="/blog/toninho-sagatiba-whatsapp-voices-ai-film/">the Toninho production account</a>.</p>

<p>Continuity is familiar work in filmmaking: a shirt, a hand holding an object, a person's position relative to a doorway. With generated footage, I need to describe those choices and retain the references that show them. Otherwise a correction can quietly change the shot I wanted.</p>

<h2>Start with one character and one shot</h2>

<p>For a first exercise, choose a short listening shot. Leave dialogue and complicated object handling for later. Write down who is present, where they sit, where they look and what changes during the shot. A person listening off camera gives you something useful to judge without asking the model to solve the entire film.</p>

<p>Bianchi's production sheet fixes a light-blue polo shirt, a beige cap, khaki trousers, brown shoes and a gold wristwatch. Its close portrait and front and back views make those choices visible. Compare the generated frame with the sheet instead of trying to remember whether the face feels approximately right.</p>

<figure><img src="/images/cases/toninho/bianchi-sheet.webp" alt="Bianchi's generated production sheet, with a portrait and front and back views in the same clothes." width="3840" height="2160" loading="lazy" decoding="async" /><figcaption>The original Bianchi sheet has three views. The newer Seedance Lab method proposes a more extensive sheet; that later recommendation should not be confused with how this particular asset was made.</figcaption></figure>

<p>Choose references that agree with one another. If one image shows different clothes, say which image controls the wardrobe, or prepare a corrected reference first. My production notes record a written description contradicting an image and producing another person. Adding more description without resolving that contradiction gave the model competing instructions.</p>

<h2>How do you make an AI character sheet?</h2>

<p>Start from one approved face. Then ask for the other views of that same person, in one image, with nothing else in the frame. Higgsfield's <a href="https://higgsfield.ai/blog/consistent-characters-locations" target="_blank" rel="noopener">own guide</a> gives the minimum: a full-length view and a close-up portrait in one image, face clearly visible, full outfit, and any prop you want on screen already there.</p>

<p>I add the back view, because sooner or later somebody walks away from the camera. This is a prompt to adapt in any image model that accepts a reference. It is a teaching example, not the one that produced the sheet above:</p>

<pre><code>Character sheet of the person in the attached image.
One wide image, plain light grey background, even soft light.

LEFT:   close-up portrait, facing the camera, neutral expression.
CENTER: full body, front view, standing, arms relaxed.
RIGHT:  full body, back view, same pose, same distance.

FIXED, identical in every view:
- Face: [age, shape, one mark that identifies the person]
- Hair: [length, colour, parting]
- Clothes: [each item with its colour]
- Accessories: [item and which side: watch on the LEFT wrist]

Do not add text, props, furniture or a second person.
Do not make the person younger, thinner or more symmetrical.</code></pre>

<p>Then check it like a continuity supervisor. Is the watch on the same wrist in all three views? Same number of buttons? Is the back of the hair possible, given the front? Whatever is wrong here will be wrong in every shot, so fix the sheet and not the prompt of shot twelve.</p>

<p>The last line of that prompt is there for a reason. Left alone, a model can make people prettier than you asked. Bianchi has to look like somebody from the neighbourhood, not like an actor playing him.</p>

<h2>Connect the tool, then prepare the materials</h2>

<p>The connection and the skill have different jobs. The connection lets the agent reach Higgsfield; the skill helps organize what you ask it to do. Downloading a prompt file does not connect an account or supply generation credits.</p>

<p>Higgsfield's <a href="https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent">official connection guide</a> currently describes a custom connector for Claude web and Desktop, and a CLI route for Claude Code. Follow the instructions for the application you actually use. My original project account describes the MCP workflow; the later full Seedance Lab package also contains CLI helpers. They are different ways of reaching the platform.</p>

<section class="editorial-cta" id="try-higgsfield" aria-label="Try Higgsfield">
<p class="editorial-cta__eyebrow">MAKE YOUR OWN SCENE</p>
<h2>Try the platform I used for Toninho</h2>
<p>I used Higgsfield to develop characters and generate scenes for this project. If you want to try this workflow, explore the platform and its plans through my link.</p>
<p class="editorial-cta__actions"><a class="editorial-cta__button" href="https://higgsfield.ai?fpr=ulisses-2ed0b5" rel="sponsored noopener">Explore Higgsfield →</a></p>
<p class="editorial-cta__disclosure">Affiliate link: I may earn a commission if you purchase through this link. Your purchase can also help support Open Your AIs.</p>
</section>

<p>If your agent stopped connecting this week, there may be a reason. Higgsfield's connection guide says that from January 1, 2027 its MCP server accepts only clients that support a newer sign-in standard called CIMD. Update the agent and sign in again. In Claude, the custom connector stays at the same address.</p>

<p>Once connected, ask the agent to inspect your character sheet and location reference and summarize their roles. Check that summary before asking for a generation. The model options, reference inputs and estimated cost should be confirmed for the selected mode. This exercise does not depend on a fixed price or a claimed maximum number of attachments.</p>

<h2>Approve the frame before animation</h2>

<p>The bar reference used in Toninho establishes a counter, tables and a bright opening behind the room. Those relationships matter when placing a person. A new image of a similar bar may move the doorway or replace the counter, leaving the next shot in a different room.</p>

<p>Use the existing location reference to prepare the intended scene frame. Inspect it at a useful size. Compare the face and clothing with the character sheet. Look at the hands and any objects near them. Decide whether the eye-line belongs to someone listening to another person or addressing the viewer.</p>

<p>The Toninho notes describe an unwanted look into the lens carrying into animation. That is a reason to correct the starting frame before spending on another moving shot. A prompt asking someone to look elsewhere cannot establish that the actual result obeyed.</p>

<p>Keep the intended composition while correcting identity. If the scene needs someone entering from a distance, replacing it with a close-up changes the scene. Better identity control is useful only if it preserves the directing decision.</p>

<h2>A prompt you can adapt</h2>

<p>This example is for a silent listening shot with an approved starting image. Replace the bracketed text and attach the corresponding materials through the selected mode's supported inputs. The instructions express a target; inspect the result to find out what held.</p>

<pre><code>Prepare one continuous listening shot.

References:
- Starting frame: [approved scene image].
- Character identity and wardrobe: [character sheet].
- Room layout: [location reference].

[Character] sits at [position], listening to someone off camera.
Keep the eye-line established in the starting frame.
The character breathes and makes one small head movement.
No dialogue is needed for this exercise.

Preserve the face, clothing and accessories in the character sheet.
Keep the furniture and doorway in the same positions.
Keep the camera at the approved height and shot size.
Do not introduce a cut, a zoom or a new prop.

Before generating, show me the selected mode, supported reference
inputs, duration and estimated cost. Wait for my approval.</code></pre>

<p>The first comparison should be simple: starting frame beside the result. Then scrub through the clip. A convincing first frame can hide a face or accessory changing later. Save a note describing the earliest visible failure, rather than a general verdict that the whole thing is bad.</p>

<h2>Diagnose before rewriting everything</h2>

<ul>
<li><strong>The wardrobe is wrong from the start:</strong> compare the source images and resolve conflicting clothes before changing the video prompt.</li>
<li><strong>The face changes during the shot:</strong> check whether the starting face is clear and whether the intended identity reference was actually attached.</li>
<li><strong>The room changes:</strong> compare the doorway and furniture against the location reference. Reuse the approved environment.</li>
<li><strong>An object changes hands:</strong> inspect its starting position and describe the intended action. Simplify the exercise if that action is unnecessary.</li>
<li><strong>The same defect returns:</strong> inspect the source asset at full size. A repeated prompt can keep reproducing a defect already present in the image.</li>
</ul>

<p>These are investigation steps drawn from the project and the skill, not guarantees about every Seedance generation. Change one relevant input and compare again. Keeping the previous version makes it possible to notice when a correction fixed one thing and damaged another.</p>

<p>When you add dialogue, listen to the actual output against the source recording. My notes describe transcription normalizing a mispronounced word into the expected spelling. A matching transcript alone does not establish that the performance survived.</p>

<h2>Why does the face hold when still and drift in fast motion?</h2>

<p>Someone found this page searching for almost exactly that sentence, and it is a good question. When the person turns, runs or covers the face, the model loses sight of what it was copying and has to invent the next frames. I found nothing official from Higgsfield on fast motion, so take this as directing advice, not as a setting:</p>

<ul>
<li><strong>Cut before the turn.</strong> Two short shots, each starting from an approved frame, beat one long shot where the face leaves and comes back.</li>
<li><strong>Let the fast shot be wide.</strong> In a run or a fight the body tells the story. Save the close-up for the moment the person stops.</li>
<li><strong>Attach the view you are going to need.</strong> If the person spins, the model needs the back view on the sheet.</li>
<li><strong>One movement per shot.</strong> Either the camera moves or the actor does. Both at once is the hardest thing you can ask.</li>
</ul>

<p>That is how action was shot long before AI, with a stunt double in the wide and the actor in the close-up. The reason was different. The cut is the same.</p>

<h2>How do you create a consistent character in Higgsfield?</h2>

<p>The short answer is that consistency is decided before the generation, in the materials you attach. The checklist below condenses the steps above into the order I would run them. Copy it into your notes or hand it to your agent.</p>

<pre><code>CHARACTER CONSISTENCY CHECKLIST (Higgsfield + Seedance)

1. One sheet per character: close portrait, front view, back view,
   fixed wardrobe and accessories written next to it.
2. Sheets for everything recurring: costume, vehicle, prop, product.
3. Resolve conflicts first. If two references disagree on clothes,
   fix the reference, do not add more prompt text.
4. Location reference fixed: doorway, counter, furniture positions.
5. Approve the starting frame at full size before any animation:
   face, hands, eye-line, objects near the hands.
6. Re-attach every sheet on every generation, including regenerations,
   plus the approved starting frame. Never send the frame alone.
7. Ask the agent for mode, supported inputs, duration and estimated
   cost before it generates. Approve, then run.
8. Compare result and starting frame side by side, then scrub.
   Write down the earliest visible failure, change one input, repeat.</code></pre>

<p>The official route for connecting Claude to the platform is Higgsfield's <a href="https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent">agent connection guide</a>. The longer production story behind these rules is in <a href="/blog/ai-character-consistency-prep-problem-not-model-problem/">why character consistency is a prep problem</a>.</p>

<h2>Character sheet, Element or Soul ID?</h2>

<table>
<thead>
<tr><th></th><th>What it is</th><th>When to use it</th></tr>
</thead>
<tbody>
<tr><td>Character sheet</td><td>One image you make and attach</td><td>Always. It is also what you save as an Element</td></tr>
<tr><td>Element</td><td>The sheet saved in Higgsfield and called with an @ tag. It can start from a single image</td><td>The character returns in many shots of Cinema Studio</td></tr>
<tr><td>Soul ID</td><td>An identity trained on 20 to 80 photos of one real person</td><td>A real person, with permission and enough photos</td></tr>
</tbody>
</table>

<h2>Should you use Elements or attach the sheets every time?</h2>

<p>On November 4, 2026, Higgsfield published <a href="https://higgsfield.ai/blog/consistent-characters-locations" target="_blank" rel="noopener">its own guide to keeping characters and locations consistent</a>. The core idea is the same as this tutorial: give the model the same reference for the person and the same reference for the place, every time. What changed is where those references live.</p>

<p>In Cinema Studio 4.0 you can save a reference as an Element. Each Element is a character, a location or a prop, built from one or more images or videos, and it gets an ID that works as an @ tag inside the prompt. Elements sit in My elements in the Cinema Studio sidebar, so they carry across projects instead of living inside one. According to the same guide, one Cinema Studio 4.0 generation accepts up to 50 references.</p>

<p>Here is how the materials from this exercise translate:</p>

<ul>
<li><strong>The character sheet becomes a Character element.</strong> Upload the sheet itself, not a single portrait, and write the fixed wardrobe in the element's description field: polo colour, cap, watch.</li>
<li><strong>The location reference becomes a Location element.</strong> Higgsfield's guide asks for a wide establishing shot with nobody in it and three or four details that are easy to check later, which is the same thing the bar reference above does.</li>
<li><strong>Two people in the scene means two Character elements.</strong> The guide puts several characters in one space by giving each person and the place their own tag. Write in the prompt who stands where, because the tags carry identity, not blocking.</li>
<li><strong>The approved starting frame stays an attachment.</strong> It belongs to one shot, not to the whole film, so it does not need to be saved.</li>
<li><strong>Soul ID is a different tool.</strong> The guide describes it as a trained identity built from 20 to 80 photos of one real person. A sheet made for a fictional character, like Bianchi, fits an Element better.</li>
</ul>

<p>Elements do not remove the rule in the checklist above. They make it cheaper to follow. Step 6 still applies: every element for every person, costume, vehicle and place that appears in the shot goes into every generation, plus the approved frame, including regenerations. Typing the tags is faster than re-uploading the files, and that is exactly why it is easy to forget one. Ask your agent to list the tags it is about to send before it runs, and compare that list with the shot description.</p>

<p>The same sheet-first discipline applies to still images too. For how Midjourney now handles it with a two-image edit, see <a href="/blog/midjourney-v7-honest-review-personalization-draft-mode-video/">how to use Midjourney like a pro</a>.</p>

<h2>Download the exercise kit</h2>

<p>The <a href="/skills/seedance-lab-starter.zip" download>free Seedance Lab starter kit</a> contains a short skill, the teaching prompt and a review checklist. It is an English teaching edition adapted from my production method. It excludes the full package's generation scripts and the other authors' skills. Reading it or asking an agent to draft a prompt does not launch a generation.</p>

<p>Unzip it, open the README and give the SKILL.md file to your agent with your own references. Start by asking for a proposed frame and a list of unresolved choices. The useful output of this first exercise is one shot you can explain: which references it used, what failed, and why you accepted the version you kept.</p>
