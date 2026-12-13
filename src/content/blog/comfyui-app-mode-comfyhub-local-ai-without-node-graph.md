---
id: "art-082"
title: "Build AI Apps in ComfyUI: No Experience Needed"
description: "How to use ComfyUI without wiring nodes: App Mode, ready-made apps, Comfy Agent now on Desktop, Claude via MCP, and what still works offline in December 2026."
pubDate: "2026-03-15"
updatedDate: "2026-12-13"
toolVersion: "2026-12"
category: "AI"
tags:
  - "Workflow"
  - "ComfyUI"
  - "App Mode"
  - "ComfyHub"
  - "Local AI"
  - "NVIDIA"
  - "LTX-2"
  - "Video Generation"
heroImage: "https://images.unsplash.com/photo-1763311159952-3afa0ee330c2?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwxMXx8YmxhY2slMjBhbmQlMjB3aGl0ZSUyMHBvcnRyYWl0JTIwYXJ0aXN0aWN8ZW58MXwwfHx8MTc3NjcyNDI3Nnww&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "9 min read"
---

<p><strong>Update, December 13, 2026:</strong> one thing in the November note below is out of date. Comfy Agent is no longer Cloud only. The <a href="https://docs.comfy.org/agent-tools/in-app-agent" target="_blank" rel="noopener">Comfy Agent docs</a>, read today, list it in Comfy Desktop on Windows and Apple Silicon Macs, working with your own GPU, models and custom nodes, and the <a href="https://docs.comfy.org/changelog" target="_blank" rel="noopener">ComfyUI changelog</a> entry for v0.48.0, dated December 9, describes the local agent update: you choose the agent's model, keep one chat per workflow tab, and it can write a custom node after you approve its plan. The chat itself spends Comfy Credits, and local ComfyUI has no free agent credits. The latest release today is v0.48.2, dated December 10. The step by step and the list below are corrected, and a new section answers what people ask most about running it at home: whether ComfyUI works offline.</p>

<p><strong>Update, November 30, 2026:</strong> read again today in the <a href="https://docs.comfy.org" target="_blank" rel="noopener">Comfy documentation</a>. Comfy Agent is still generally available on Comfy Cloud only, with Comfy Desktop listed as coming soon. Its use is charged in Comfy Credits from the same pool as generations; the docs say you need a positive credit balance, not necessarily a subscription. The Comfy MCP docs now list a tool that turns a saved workflow into an App Mode app, and say runs over the local connection are free on your own hardware, except partner models, which spend credits. The Comfy Desktop docs also list ready-made apps that need no workflow at all. The latest ComfyUI release in the changelog is v0.46.4, dated November 28. The answer to the question in the title is in the new section below.</p>

<p><strong>Update, October 29, 2026:</strong> App Mode, App Builder and ComfyHub are still the current way to run a ComfyUI workflow without the graph; no replacement has been announced. Two things arrived after this piece was written. Comfy MCP, announced June 30, lets an agent such as Claude Code, Cursor or Codex drive ComfyUI on Comfy Cloud or on your own machine. Comfy Agent, a chat assistant inside ComfyUI that builds, edits and runs workflows, is now listed as generally available on Comfy Cloud, with Comfy Desktop support marked as coming soon. On models, LTX-2.3 below is the March state; the current Lightricks model is <a href="/blog/ltx-2-5-multi-shot-the-model-is-making-your-cut/">LTX 2.5</a>. The new step by step section answers the question most people type: how to use ComfyUI at all.</p>

<h2>The Node Graph Was the Wall</h2>
<p>ComfyUI has been the most powerful local AI generation tool available for the past two years. It runs on your own machine, uses open-source models, costs nothing beyond electricity and hardware, and gives you granular control over every aspect of generation: model selection, sampling parameters, conditioning, chaining, custom logic. If you knew how to build a node graph, you had capabilities that cloud tools couldn't match at any subscription price.</p>
<p>The problem: almost nobody outside technical communities knew how to build a node graph. The interface looked like a circuit diagram. Adding a new capability meant dragging nodes, connecting ports, understanding data types, and debugging silent failures. For a director or a motion designer, that was a lot to learn before the first frame.</p>
<p>On March 10, 2026, ComfyUI launched App Mode. The node graph is now optional.</p>

<h2>What App Mode, App Builder and ComfyHub Do</h2>
<p><strong>App Mode</strong> transforms any existing ComfyUI workflow into a clean, purpose-built interface with a single click. When you activate it, the node graph disappears. What remains is a simple interface showing only the inputs and outputs relevant to the task: typically a prompt field, a few sliders for the parameters that matter, and a generate button. The underlying workflow still runs exactly as built. The complexity is hidden rather than removed.</p>
<p>The practical implication: a technical user builds a workflow once. Configures the models, the sampling logic, the resolution settings, the upscaling chain. Activates App Mode. Anyone else (a director, an editor, a client, an intern) can use that workflow without understanding anything about how it works. They see a clean interface. They type a prompt. They get output.</p>
<p><strong>App Builder</strong> gives the workflow creator control over what that interface looks like. You choose which parameters are exposed, how they're labeled, what range the sliders allow, what the layout looks like. You design the application layer on top of your workflow.</p>
<p><strong>ComfyHub</strong> is the distribution layer. Once built, a workflow-as-app is shareable via a single URL. Anyone with the link opens it in a browser and runs it. No ComfyUI installation. No node graph. No configuration. Just the interface the builder designed.</p>
<p>This is a fundamentally different model for how local AI gets distributed and used in production environments.</p>

<h2>The NVIDIA Partnership Makes Local Viable at Pro Resolution</h2>
<p>App Mode would be interesting but limited if the underlying local generation were slow or low-resolution. The NVIDIA integration announced alongside these features addresses that directly.</p>
<p>RTX GPUs running the new NVFP4 model variants deliver up to 2.5x performance gains and 60% lower VRAM requirements compared to standard FP16 models. That matters operationally: a setup that previously required a high-end GPU to run at all now runs on mid-range hardware. A setup that was already fast becomes significantly faster.</p>
<p>RTX Video Super Resolution is now available as a ComfyUI node, a real-time 4K upscaler that uses the Tensor Cores of RTX GPUs directly. It processes 30 times faster than popular local upscaling tools and uses minimal display memory. The practical result: you generate at a lower resolution (faster, cheaper), then upscale to 4K in seconds rather than minutes.</p>
<p>LTX-2.3, the open-source video model available locally through ComfyUI, delivers up to 20 seconds of 4K video with NVFP4 support coming shortly. Twenty seconds of 4K generated locally, on your machine, without cloud costs or data leaving your environment. For production work involving client footage or unreleased material where privacy matters, local generation is not just a cost consideration. It's a compliance one.</p>

<h2>What This Means for Production Teams</h2>
<p>The use case I'm most interested in: a small production company builds a handful of optimized ComfyUI workflows for the tasks they do repeatedly. Style transfer for social content. Upscaling archival footage. Generating B-roll reference for pre-production. Each workflow gets wrapped in App Mode with a clean interface. The team uses it. Clients can access specific tools via shared URL without any technical onboarding.</p>
<p>That's a real production workflow, not an experiment. It's achievable now with consumer RTX hardware: no specialized infrastructure, no cloud subscription, no data leaving your facility.</p>
<p>The traditional argument for cloud AI tools over local ones was simplicity. You opened a browser, logged in, used a clean interface. Local tools required technical expertise that most production professionals don't have and shouldn't need to have. App Mode eliminates that argument. The interface simplicity is now equivalent. The advantages of local (cost, privacy, no rate limits, no internet dependency) remain.</p>

<h2>Where Do You Start If Nodes Beat You Before?</h2>
<p>Download it from <a href="https://www.comfy.org" target="_blank" rel="noopener">comfy.org</a>, and read the App Mode section of <a href="https://docs.comfy.org" target="_blank" rel="noopener">the official documentation</a> before you open the graph. That order matters, because the graph is what stopped most people the first time.</p>
<p>Do not build a workflow from scratch on day one. Take an existing workflow that already does one job you need, switch it to App Mode, and use it as an app for a week without touching a node. You find out whether the output is worth anything to you before you spend any time learning the wiring. If it is, the wiring is worth learning. If it is not, you lost an afternoon instead of a month.</p>
<p>One caveat worth stating plainly, since this piece argues hard for running locally: I now run ComfyUI on Comfy Cloud rather than on my own machine. The argument above about privacy and cost still holds for anyone with the hardware, and it is why local remains the right call for client footage that cannot leave the building. It stopped being my default for the ordinary reason that I would rather not maintain a workstation.</p>

<h2>How to use ComfyUI in 2026 without building a node graph</h2>
<p>This is the shortest honest path for a beginner, in the order that wastes the least time. None of these steps asks you to wire a node.</p>
<ol>
<li><strong>Decide where it runs.</strong> If you do not have a recent NVIDIA GPU, or you do not want to maintain a workstation, start on <a href="https://docs.comfy.org/get_started/cloud" target="_blank" rel="noopener">Comfy Cloud</a>, which has a free tier and paid plans. If the footage cannot leave the building, install locally from <a href="https://www.comfy.org" target="_blank" rel="noopener">comfy.org</a>.</li>
<li><strong>Open a template, not a blank canvas.</strong> Pick a workflow that already does one job you need, image to video or an upscale, and run it once as it ships.</li>
<li><strong>Switch it to App Mode.</strong> The graph disappears and only the inputs you need stay on screen. Use it like that for a week.</li>
<li><strong>When you need a change, ask instead of wiring.</strong> <a href="https://docs.comfy.org/agent-tools/in-app-agent" target="_blank" rel="noopener">Comfy Agent</a> explains the selected workflow and edits it from a plain request, like "add an upscale at the end". Since December it runs in Comfy Cloud and in Comfy Desktop on Windows and Apple Silicon Macs. Either way the chat spends Comfy Credits.</li>
<li><strong>If you already work in an agent, connect it.</strong> <a href="https://docs.comfy.org/agent-tools/mcp" target="_blank" rel="noopener">Comfy MCP</a> documents a cloud connection at cloud.comfy.org/mcp and a local one. In Claude Code the cloud connection is one command:</li>
</ol>
<pre><code>claude mcp add --transport http comfy-cloud https://cloud.comfy.org/mcp</code></pre>
<p>That command only registers the server. To finish, run <code>/mcp</code> inside Claude Code, select comfy-cloud, choose Authenticate and sign in on the browser page that opens. You need a Comfy account for that, and searching templates, models and nodes stays free. Running generations needs an active Comfy Cloud subscription, per the docs, though new users get five free runs. The local connection drives the ComfyUI you installed yourself, with your own models and custom nodes.</p>
<p>The order matters for the same reason it did in March. You learn whether the output is worth anything to you before you invest in how it works. The graph is still there when you want it, and by then you will know which three nodes you actually care about.</p>

<h2>Is App Mode the easiest way to use ComfyUI?</h2>

<p>For your own workflow, yes. For a single common job, there is now something simpler, and it depends on what you came to do.</p>

<ul>
<li><strong>One job, no workflow at all: a Desktop app.</strong> The <a href="https://docs.comfy.org/installation/desktop/usage/apps" target="_blank" rel="noopener">Comfy Desktop apps page</a> lists ready-made tools built by Comfy: Remove Background, SDR to HDR, Product Ads, Extend Picture, Character Swap and Product Swap. You add an image, a video or a prompt, choose Comfy Cloud or This computer, and press the button. Some are marked beta. A run on Comfy Cloud spends credits, and so does an app that uses partner models, wherever it runs.</li>
<li><strong>A workflow someone built: App Mode.</strong> This is the path this piece is about. The graph hides and the inputs stay. It is the right level once the job is yours and not a generic one.</li>
<li><strong>A change you cannot wire: Comfy Agent.</strong> In Comfy Cloud or Comfy Desktop, describe the change in plain words and the agent edits the workflow. On Desktop it can also write a custom node, after you approve its plan. The chat costs credits; the generation it starts on your own GPU does not, unless it uses partner models.</li>
<li><strong>Everything from your agent: Comfy MCP.</strong> If you already work in Claude Code, the connection in the step by step above lets the agent search templates, run workflows and turn a saved workflow into an app.</li>
</ul>

<p>The order I would follow as a beginner is the one in that list. Start with the app that does your job, if one exists. Move to App Mode when you need your own settings. Learn the graph only when App Mode stops being enough, and by then you will know what you want the wiring to do.</p>

<h2>Does ComfyUI work offline?</h2>

<p>The generation does, the conveniences around it do not. That is the short answer to "is ComfyUI fully local", and it decides which of the paths above you can use on a set with no internet or on a machine that must stay off the network. Here is what the official docs say needs what, read today:</p>

<ul>
<li><strong>Runs on your hardware, free:</strong> a workflow built on open models that you have already downloaded, on a local build. The <a href="https://docs.comfy.org/installation/desktop/usage/apps" target="_blank" rel="noopener">Desktop apps page</a> says an app built on open models is free to run on your own GPU, and the changelog says running workflows on your computer uses no credits unless they use partner models or Comfy Cloud nodes.</li>
<li><strong>Needs a connection:</strong> the Desktop app catalog (its own troubleshooting tells you to check your internet connection when apps do not load), downloading models and custom nodes, any partner node such as Flux or Grok, and Comfy Agent, whose requests the docs say use Comfy services over the network even when it edits your local workflow.</li>
<li><strong>Needs a connection and a Comfy account:</strong> Comfy Cloud and the cloud MCP connection.</li>
</ul>

<p>So the offline routine is a preparation routine. Do this while you are still online, then disconnect:</p>

<pre><code>Before going offline
  1. Download every model the workflow loads (checkpoint, VAE, LoRA, upscaler)
  2. Install every custom node it uses, then restart ComfyUI once
  3. Open the workflow and run it once end to end while online
  4. Check that no node in it is a partner node (they need credits and a connection)
  5. Save it, and switch it to App Mode if someone else will run it

Offline
  6. Disconnect, run it again, and compare with the online output
  7. Anything that fails now was reaching the network: note the node</code></pre>

<p>I have not run this test myself; I run ComfyUI on Comfy Cloud, as I said above. Treat step 6 as the check, not the list. A workflow that ran once online and runs again with the cable out is the only proof that it is local.</p>

<h2>The Shift in Where Power Lives</h2>
<p>There's a broader implication worth naming. When AI workflows are distributable as shareable apps, the value shifts from access to configuration. The person who builds the optimized workflow (who understands the models, the parameters, the quality/speed tradeoffs) creates something deployable. The person who just needs good output uses the app.</p>
<p>That is a different skill set than general-purpose AI platform use. It rewards deep technical knowledge of specific workflows. For production professionals willing to invest in understanding the tools at a workflow level rather than just a user level, the leverage is significant.</p>
<p>The barriers to local AI just dropped. The question is who builds the workflows worth sharing.</p>
<p><em>Sources (re-read October 29, 2026; Comfy Agent, Desktop apps and changelog re-read December 13, 2026): <a href="https://docs.comfy.org/agent-tools/in-app-agent" target="_blank" rel="noopener">Comfy docs: Comfy Agent</a> | <a href="https://docs.comfy.org/changelog" target="_blank" rel="noopener">ComfyUI Changelog, v0.48.0 to v0.48.2</a> | <a href="https://docs.comfy.org/installation/desktop/usage/apps" target="_blank" rel="noopener">Comfy Desktop Apps</a> | <a href="https://docs.comfy.org/agent-tools/index" target="_blank" rel="noopener">Comfy docs: Agent Tools, MCP, CLI and Comfy Agent</a> | <a href="https://comfyui-wiki.com/en/news/2026-06-30-comfy-mcp-agent-integration" target="_blank" rel="noopener">ComfyUI Wiki: Comfy MCP announcement, June 30, 2026</a> | <a href="https://www.globenewswire.com/news-release/2026/03/10/3253141/0/en/comfyui-launches-app-mode-app-builder-and-comfyhub-enabling-anyone-to-run-ai-workflows-without-touching-a-node-graph.html" target="_blank" rel="noopener">GlobeNewswire: ComfyUI Launches App Mode, App Builder, and ComfyHub</a> | <a href="https://blogs.nvidia.com/blog/rtx-ai-garage-flux-ltx-video-comfyui-gdc/" target="_blank" rel="noopener">NVIDIA Blog: NVIDIA and ComfyUI at GDC 2026</a> | <a href="https://blockchain.news/news/nvidia-rtx-video-tools-gdc-2026-comfyui-upgrade" target="_blank" rel="noopener">Blockchain.news: NVIDIA RTX Video Tools Major Upgrade at GDC 2026</a></em></p>
