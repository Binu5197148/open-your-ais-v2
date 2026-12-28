---
id: "art-171"
title: "How to Survive the AI Search Apocalypse"
description: "About two in three US Google searches end without a click. The data, what Google asks for, and a worksheet to find the pages people still need to open."
pubDate: "2026-08-22"
updatedDate: "2026-12-28"
toolVersion: "2026-12"
category: "AI"
tags:
  - "AI Search"
  - "Tools"
  - "Workflow"
  - "Craft"
  - "Case"
heroImage: "https://images.unsplash.com/photo-1771911655658-7420dae0322a?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwzfHxjaW5lbWElMjBoYWxsJTIwZW1wdHl8ZW58MXwwfHx8MTc4NzQwOTgwMXww&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "8 min read"
---

<p><em>Updated December 28, 2026. In August this page described a habit and cited no study. Now it has three, plus the guide Google publishes on the subject and a worksheet to run on your own archive. The calculator story below is from August and stays as it was.</em></p>

<p>In August I put a calculator online. It is at <a href="https://axenworks.com" target="_blank" rel="noopener">axenworks.com</a>, it works out how much video fits on a card and how long you can record before it fills, and the part I care about is not the arithmetic. It is that every data rate inside it comes from a document somebody published, and the site names the document.</p>

<p>That single decision is the whole article. I will explain why I made it, what it cost, and what I cannot prove yet.</p>

<h2>The pages that are being eaten</h2>

<p>Start with the behaviour, because it is not controversial and everyone reading this has done it.</p>

<p>You want to know how many gigabytes an hour of ProRes 422 HQ takes at 4K. You ask a chatbot. It answers on its own screen. You never click anything. The blog post that used to hold that answer, the one wrapped in eight hundred words of introduction about why storage planning matters, does not get the visit, does not get the ad impression, does not get you.</p>

<p>When I wrote this I had only a habit to point at, one I watched change in myself and then in everybody around me. The numbers are in the next section, and they agree. The informational blog post is not dying because Google punished it. It is dying because the thing it was for now happens somewhere else, in a window that has no link in it.</p>

<p>I wrote about the flood of machine written pages back when <a href="https://developers.google.com/search/docs/essentials/spam-policies#scaled-content">Google addressed scaled content abuse in its spam policies</a>, and about <a href="/blog/perplexity-vs-google-search-2026/">what replaced my own research habit</a>. Both of those were about quality. This is a different problem, and quality does not solve it. A brilliant page that answers a question is still a page that answers a question, and the answer now arrives without it.</p>

<h2>Is SEO dead because of AI search?</h2>

<p>No. But one kind of page is in serious trouble, and three measurements show the size of it.</p>

<table>
<thead>
<tr><th>Who measured</th><th>What they found</th><th>Read it with care because</th></tr>
</thead>
<tbody>
<tr><td><a href="https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/" target="_blank" rel="noopener">Pew Research Center</a>, 900 US adults, March 2025</td><td>With an AI summary on the page, people clicked a normal result in 8% of visits. Without one, 15%. A link inside the summary got a click 1% of the time</td><td>It is from 2025, and the search pages were collected again weeks after the visits</td></tr>
<tr><td><a href="https://ahrefs.com/blog/ai-overviews-reduce-clicks-update/" target="_blank" rel="noopener">Ahrefs</a>, 300,000 keywords, December 2025</td><td>An AI Overview goes with a 58% lower click rate for the page in first place</td><td>It is a correlation, against a forecast. Ahrefs sells SEO software</td></tr>
<tr><td><a href="https://www.searchenginejournal.com/google-search-sends-23-of-queries-to-the-open-web/578724/" target="_blank" rel="noopener">SparkToro, with Similarweb data</a>, January to April 2026</td><td>68% of US Google searches ended without any click</td><td>It leaves out Google's own app, and the author calls the comparison with older years "a bit of apples and oranges"</td></tr>
</tbody>
</table>

<p>Google does not accept that picture. Its head of Search has said that organic clicks are "relatively stable," and, as the same report notes, Google has not published the data behind that.</p>

<p>What Google does publish is <a href="https://developers.google.com/search/docs/appearance/ai-features" target="_blank" rel="noopener">a guide to appearing in its AI answers</a>, and it is shorter than the industry around it. The company says that what is sold as AEO or GEO is still SEO, because the AI answers are built from the same index and the same ranking. Then it asks for one thing above the others: content that is not a commodity. A first-hand view. Something the reader could not get from a summary of everybody else.</p>

<p>Put the two together. If your page says what every other page says, the summary replaces it. If your page contains something that has to be used, seen or trusted at the source, the summary has to point at it.</p>

<h2>The thing a model will not do for you</h2>

<p>Now watch what happens when the question stops having one answer.</p>

<p>Ask how long you can record. The honest reply is a set of questions. Which codec. Which frame size. Which frame rate. How big is the card. Are you shooting handheld pickups or a locked interview that runs forty minutes without stopping. Six variables, and the person asking has to supply them, look at the result, change one, and look again.</p>

<p>That loop is not an answer. That is a decision being made, and it happens in the user's head with something under their hands. You do not know what you think until you have seen three results sitting next to each other and felt one of them be wrong.</p>

<p>A model can describe that loop. It can run one pass of it for you. What it cannot be is the surface you run the loop on. So it does the sensible thing and points at the surface.</p>

<p>This is a light meter. The meter gives you a reading. It has never once told anybody where to put the light.</p>

<h2>Why the cited source is the whole advantage</h2>

<p>Here is the part I understood only by building the thing, and here is where I have to be careful about what I claim.</p>

<p>A system that answers questions carries one problem above all others. It has to stand behind a number. A page that says ProRes 422 HQ at 4K is roughly this much is a liability to lean on. A page that says this figure is printed in the Target Data Rates appendix of Apple's ProRes white paper, April 2022, document 028-00500-A, pages 19 to 21, is something you can safely repeat, because the attribution travels with it.</p>

<p>That is my reasoning, and I want to be exact about its status. It is a bet. It is not a measurement. When I wrote this the site was days old, and I am still not publishing a traffic result for it here, because one site would prove nothing. Anyone who tells you they have proven how these systems pick their sources should be asked to show you the experiment before you rearrange your work around their answer.</p>

<p>But I built it that way, and building it that way is what taught me the real lesson, which turned out not to be about search at all.</p>

<h2>What citing the source actually costs</h2>

<p>The ProRes tables are not derived and not rounded into friendlier numbers. All 58 rows and 348 cells of the target data rate table were carried across from the white paper, and the calculator reads from that table and nothing else.</p>

<p>Blackmagic does not publish a rate table. It publishes compression ratios. So the site derives the rate from the ratio and prints the working on the page, and it lands within two percent of Blackmagic's own data rate calculator on every setting tested. The assumption of twelve bits per photosite sits on the page as an input you can change, rather than as a constant hidden in the code where nobody can argue with it.</p>

<p>GoPro's HERO13 Black capacity chart, from a support article dated 04/09/2024, ships unmodified and scales linearly, because that is the method GoPro itself recommends. Where the site shows an implied data rate next to those times, every page carrying that number says out loud that it is arithmetic done on GoPro's published recording times and not a rate GoPro ever published.</p>

<p>SMPTE ST 12-1 defines the drop frame rules. It is a paid standard, so it gets cited and not quoted.</p>

<p>Then there are the refusals, which took longer than any of the tables. No list of camera models with bitrates, because manufacturers mostly do not publish them and the tables circulating online have been copied off each other for years. No Instagram recommended bitrate, because Instagram does not publish one. No file size for constant quality BRAW, because that mode is unpredictable by design and a number there would be a lie with a decimal point on it.</p>

<p>The site states plainly that it will not show you a table of camera models with invented bitrates. That sentence was the most expensive thing on the whole build, because writing it meant deleting the page with the most obvious search demand.</p>

<p>Which is the point. The citation is not decoration on the product. The citation is the product. Everything else is a formula a competent person could write in an afternoon.</p>

<h2>The same rule in the edit room</h2>

<p>Now the part that matters more to me, because I direct commercial film in São Paulo and I also spend my days building automation.</p>

<p>What AI eats is what requires information. What survives is what requires a decision. That is the same sentence in both halves of my week.</p>

<p>A model renders forty versions of a frame in the time it used to take to brief the illustrator. That is information, and it has been absorbed, permanently, and I am not mourning it. Which of the forty carries the client's story, and which beautiful one I kill because it is beautiful and wrong, is a decision. Nothing has moved that job by an inch.</p>

<p>On the <a href="/blog/scroll-animation-website-ai-video-case-study/">scroll site I built for a labor lawyer in Santos</a>, the generation was the cheap half. Choosing to fly the camera through a port at night instead of through marble columns and gavels was the entire film. The machine would have rendered the columns beautifully. It had no opinion about who was going to be reading that page on the bus home from a shift.</p>

<p>The tools amplify what you hand them. That has been the argument of this site since <a href="/blog/why-open-your-ais-exists/">the first thing I published here</a>, and a calculator is a strange place to find it confirmed, but there it is. The arithmetic was free. Deciding which numbers were allowed in the building was the work.</p>

<h2>Where this could be wrong</h2>

<p>Three limits, and I would rather state them than have them found.</p>

<p>Not every subject has a tool hidden inside it. Some things are genuinely one answer, and the page that used to hold that answer is gone, and no amount of interface design brings it back. Pretending otherwise is nostalgia with a business plan attached.</p>

<p>The tool has to be worth the trip. A thin wrapper around a sum anybody can do in their head is not a moat, it is a landing page with a text field. The reason mine has any claim on your attention is the sourcing underneath, and the sourcing is the slow part by a wide margin.</p>

<p>And these systems change. What gets surfaced and cited this month is not a law of physics. I have watched enough platform behaviour shift under a finished job to know better than to build a career on one assumption about how a model picks its sources.</p>

<h2>What I would do on Monday</h2>

<p>Take your archive and sort it into two piles. Posts that answer a question, and posts that make somebody decide something.</p>

<p>The first pile is already being eaten, whether or not your analytics have caught up. The second pile is the raw material for something with inputs in it.</p>

<p>This is the sheet I would use. One line per page, and be cruel in the third column.</p>

<pre><code>ARCHIVE TRIAGE

Page:
The question it answers, in one sentence:

1. Ask that question to a chatbot. Is its answer good enough
   that a normal person stops there?            YES / NO

2. What is on my page that is not in that answer?
   [ ] Something I measured or did, with proof
   [ ] A file, a template or a tool to use
   [ ] A choice that depends on the reader's own numbers
   [ ] A source document nobody else quotes
   [ ] Nothing

DECISION
- YES + Nothing        -> merge it or retire it
- YES + one box        -> move that box to the top of the page
- NO                   -> leave it, check the facts, add the source

IF IT BECOMES A TOOL
Inputs the reader changes:
Result they compare:
Published document behind each number:
What it refuses to answer, and why:</code></pre>

<p>Then show your sources, and not as a trust badge in the footer. As the actual thing you are selling. In a period when anybody can generate a confident number in four seconds, the number that can be traced back to a document is worth more than the number that sounds right, and that is true for a data rate table and it is true for the claim you are about to make to a client.</p>

<p>I said the same thing in a different key when <a href="/blog/ai-replacing-jobs-nobel-economists-letter-directors-answer/">the economists wrote their letter about jobs</a>. The machine is extraordinary at handing you information. It has not once decided anything for me. That is not a limitation of the current models that some future version will patch out. That is the job description, and it did not change.</p>

<section class="article-note note-sources">
<h2>Sources and verification</h2>
<p>Updated December 28, 2026: the three studies and Google's guide were read that day, at the links in the table. The count of 68% was read in Search Engine Journal's report, not in SparkToro's own post. A career length that is not on the verified biography was removed.</p>
<p>Verification note, August 22, 2026. Every factual claim about axenworks.com in this article was read directly off the live site on August 22, 2026 (HTTP 200, served from Vercel), not recalled: the seven calculators; the sources page listing the Apple ProRes white paper of April 2022, document 028-00500-A, with the Target Data Rates appendix on pages 19 to 21; the on-page line "All 58 rows and 348 cells of the target data rate table from the Apple ProRes white paper, April 2022"; the BRAW derivation and its stated agreement within two percent of the Blackmagic RAW data rate calculator on every setting tested; the twelve bits per photosite figure exposed as a user input; the GoPro Support HERO13 Black SD card capacity article dated 04/09/2024, shipped unmodified and scaled linearly, with implied data rates labelled as arithmetic on GoPro's numbers rather than GoPro published rates; SMPTE ST 12-1 cited rather than quoted because it is a paid standard; the SD Association capacity overview; and the refusal list (no camera model bitrate tables, no Instagram recommended bitrate, no constant quality BRAW file size). NO claim is made in this article about traffic, rankings, citation share, click-through rates, or how any specific model chooses sources, because the site is days old and I have measured none of it. The argument about cited sources is stated as a bet and labelled as one.</p>
</section>
