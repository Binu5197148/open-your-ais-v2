---
id: "art-221"
title: "Claude Video Editing: Don't Waste Your Time"
description: "Claude will not take your MP4 in a chat. Five ways it can edit video today, what each one costs, and a free cutting script to copy, tested first."
pubDate: "2026-12-29"
toolVersion: "2026-12"
category: "AI"
tags:
  - "Claude"
  - "AI Video Editing"
  - "DaVinci Resolve"
  - "FFmpeg"
  - "Workflow"
heroImage: "https://images.unsplash.com/photo-1668631031571-f9ce5d4b5543?ixid=M3w5MzA3NTd8MHwxfHNlYXJjaHwyfHxmaWxtJTIwc3RyaXAlMjBoYW5kcyUyMGxpZ2h0fGVufDF8MHx8fDE3OTg1NDU1Njl8MA&ixlib=rb-4.1.0&auto=format&fit=crop&w=1800&q=85&sat=-100&con=10"
author: "Ulisses Balbino"
readTime: "8 min read"
---

<p>Claude video editing usually starts with a mistake: dragging an MP4 into the chat. Anthropic's <a href="https://support.claude.com/en/articles/8241126-uploading-files-to-claude" target="_blank" rel="noopener">upload guide</a> lists documents and images. There is no video format on it. If that is where you are stuck, do not waste your time trying another file size.</p>

<p>Claude can still cut your video. It does it by reading the words and giving orders to a program that does the cutting. Once you see it that way, choosing the right route takes a minute.</p>

<p>Scope first. The product facts below come from official pages and trade press, read on December 29, 2026. The connectors were not tested. The script near the end was: it ran that same day on a 24.9 second clip made for the purpose, with a computer voice and test bars. No client footage was involved.</p>

<h2>Can Claude edit videos?</h2>

<p>Yes, through another program. These are the five doors open today.</p>

<table>
<thead>
<tr><th>Route</th><th>What it does</th><th>What it costs</th></tr>
</thead>
<tbody>
<tr><td>DaVinci Resolve Studio</td><td>Claude works inside your Resolve project: highlight edits, removing clips, organizing, rendering</td><td>Resolve Studio, $295 once. The free Resolve does not have it</td></tr>
<tr><td>Descript connector</td><td>Cuts by transcript, removes retakes, filler words and long pauses, makes social clips. You finish by hand in Descript</td><td>A Descript account, plus Claude</td></tr>
<tr><td>Adobe connector</td><td>Quick cuts and resizing from the chat</td><td>Free to start. Signing in with an Adobe account raises the limits</td></tr>
<tr><td>Claude Motion</td><td>Trims and captions short clips inside an animation, up to 60 seconds from each video</td><td>Team or Enterprise plan only</td></tr>
<tr><td>Transcript plus FFmpeg</td><td>Cuts pauses and bad takes on your own computer</td><td>Free software. Works with any Claude plan</td></tr>
</tbody>
</table>

<p>The Resolve route is the strongest for an editor. Blackmagic <a href="https://www.blackmagicdesign.com/media/partial/release/20260908-03" target="_blank" rel="noopener">announced it in September</a> with version 21.1 and names Claude, Claude Code and ChatGPT Codex. CineD confirms <a href="https://www.cined.com/davinci-resolve-21-1-released-ai-assistant-integration-via-mcp-individual-hdr-trims-and-python-scripting-moves-to-studio/" target="_blank" rel="noopener">it is Studio only</a>. The 21.2.1 update from December added <a href="https://www.cined.com/davinci-resolve-21-2-1-released-ambisonic-microphone-support-2048-audio-buses-panasonic-v-log-rw2/" target="_blank" rel="noopener">transcription and silence removal</a> to what the assistant can do.</p>

<p>And Premiere? The Adobe connector runs from the chat. It does not open your Premiere timeline. Adobe showed Claude working inside Premiere at MAX in November, as a preview, with a private beta planned for early 2027. I separated what shipped from what was shown in <a href="/blog/adobe-max-2026-premiere-agents-what-you-can-use-today/">the Adobe MAX reality check</a>. Motion has its own article too: <a href="/blog/claude-motion-plans-price-export-pro-alternative/">why Pro users can't use it</a>.</p>

<h2>How do you edit videos with Claude for free?</h2>

<p>With the last door. A person talking to camera is mostly text, and Claude is good at text. You turn the speech into a transcript with times, Claude marks what should go, and a small script removes it. The footage stays on your machine. Only the transcript goes to Claude.</p>

<p>If you have Claude Code, which starts on the $20 Pro plan, it can run all the steps for you. On the free plan you paste the transcript into a chat and run the commands yourself.</p>

<p><strong>1. Install two free programs.</strong> On a Mac with Homebrew:</p>

<pre><code>brew install ffmpeg whisper-cpp
curl -L -o small.en.bin https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-small.en.bin</code></pre>

<p>The second line downloads the speech model, about 490 MB, English only.</p>

<p><strong>2. Make the transcript.</strong></p>

<pre><code>ffmpeg -i raw.mp4 -ar 16000 -ac 1 audio.wav
whisper-cli -m small.en.bin -f audio.wav -osrt -of lines</code></pre>

<p><strong>3. Give lines.srt to Claude with this request.</strong></p>

<pre><code>This is the transcript of a raw take, with times.

Find only these:
- a sentence the speaker abandoned and started again
- the same sentence said twice (keep the last complete one)
- words said to the crew, not to the audience

For each one, show me the time, the exact words and the reason.
Do not cut anything for style, length or rhythm. If you are unsure,
list it under ASK ME.

After I approve, write cuts.txt with one range per line, in seconds,
start then end, separated by a space. Nothing else in the file.</code></pre>

<p><strong>4. Save this as cut.py.</strong> It removes the ranges in cuts.txt and shortens every pause longer than 0.7 seconds, leaving a small breath on each side.</p>

```python
# usage: python3 cut.py raw.mp4 cuts.txt final.mp4
# cuts.txt: one range to remove per line, in seconds: 5.5 10.8
import re, subprocess, sys
src, cuts, out = sys.argv[1:4]
QUIET, MIN_PAUSE, BREATH = "-35dB", 0.7, 0.2

def run(*a):
    return subprocess.run(a, capture_output=True, text=True, check=True)

total = float(run("ffprobe", "-v", "error", "-show_entries",
    "format=duration", "-of", "csv=p=0", src).stdout)
log = run("ffmpeg", "-hide_banner", "-i", src, "-af",
    f"silencedetect=noise={QUIET}:d={MIN_PAUSE}", "-f", "null", "-").stderr
starts = [float(x) for x in re.findall(r"silence_start: ([\d.]+)", log)]
ends = [float(x) for x in re.findall(r"silence_end: ([\d.]+)", log)]
ends += [total] * (len(starts) - len(ends))
drop = [(s + BREATH, e - BREATH) for s, e in zip(starts, ends)]
for line in open(cuts):
    if line.strip() and not line.startswith("#"):
        drop.append(tuple(float(x) for x in line.split()[:2]))

keep, at = [], 0.0
for s, e in sorted(drop):
    if s - at > 0.35:
        keep.append((at, s))
    at = max(at, e)
if total - at > 0.35:
    keep.append((at, total))

parts = "".join(
    f"[0:v]trim={s}:{e},setpts=PTS-STARTPTS[v{i}];"
    f"[0:a]atrim={s}:{e},asetpts=PTS-STARTPTS[a{i}];"
    for i, (s, e) in enumerate(keep))
joined = "".join(f"[v{i}][a{i}]" for i in range(len(keep)))
graph = f"{parts}{joined}concat=n={len(keep)}:v=1:a=1[v][a]"
run("ffmpeg", "-y", "-i", src, "-filter_complex", graph,
    "-map", "[v]", "-map", "[a]", "-c:v", "libx264", "-crf", "18",
    "-pix_fmt", "yuv420p", "-c:a", "aac", "-b:a", "192k", out)
for s, e in keep:
    print(f"kept {s:7.2f} to {e:7.2f}")
print(f"{total:.1f}s in, {sum(e - s for s, e in keep):.1f}s out")
```

<p><strong>5. Run it.</strong></p>

<pre><code>python3 cut.py raw.mp4 cuts.txt final.mp4</code></pre>

<p>Your original file is not touched. If the speaker sounds clipped, raise BREATH to 0.3. If a noisy room hides the pauses, change QUIET to -30dB.</p>

<h2>What happened in the test?</h2>

<p>The clip had five sentences, four long pauses and one false start: "The first lamp goes, no wait, let me start again." With that one range in cuts.txt, 24.9 seconds became 12.2. The four good sentences were all there, in order, when the result was transcribed again. The false start was gone.</p>

<p>Two things went wrong on the way, and you should expect them.</p>

<ul>
<li><strong>The transcript lost a word.</strong> The last sentence was "That is the whole setup." The first transcript said "is the whole setup." The audio was fine. If you ask Claude to delete broken sentences, it can delete a good one because the transcript is broken.</li>
<li><strong>The first version of the script left a crumb.</strong> A fifth of a second of silence survived between two cuts, enough for a visible jump. The version above drops any piece shorter than 0.35 seconds.</li>
</ul>

<p>So listen to the result before you send it to anybody. A clean clip with a computer voice is also the easy case. Two people talking over each other, or music under the voice, will need more of your hand.</p>

<h2>What Claude does not see</h2>

<p>In this route Claude never watches the take. It reads it. It does not know the actor looked away, that the second version was colder, or that the silence before the answer was the best thing in the interview. The script would cut that silence in half without blinking.</p>

<p>That is why the request says not to cut for style or rhythm. Premiere is where I cut, and Claude organizes a lot of what happens before I get there. Removing false starts is assistant work. Choosing the take is not, and I explained the split in <a href="/blog/ai-video-editing-where-the-argument-gets-made/">why AI can't pick your best takes</a>.</p>

<h2>Which route should you pick?</h2>

<ul>
<li><strong>You already own Resolve Studio:</strong> update it and start there. The work stays in a real timeline.</li>
<li><strong>Podcast or webinar, and you dislike terminals:</strong> Descript.</li>
<li><strong>One clip to turn vertical:</strong> the Adobe connector.</li>
<li><strong>Talking head every week, zero budget:</strong> the script.</li>
<li><strong>Titles and charts over the footage:</strong> that is animation in code. Start with <a href="/blog/hyperframes-vs-remotion-license-price-which-to-install/">HyperFrames vs Remotion</a>.</li>
</ul>

<p>The part that wastes time is asking for "edit my video." Nobody could answer that, not even a good editor on the first day. Say what has to go and why, look at the list, and then let it cut.</p>

<section class="article-note note-sources">
<h2>Sources</h2>
<p>Read on December 29, 2026. The script and commands were run that day with FFmpeg 9.0.2, whisper.cpp and Python 3 on a Mac, on one synthetic clip. The connectors, Resolve and Claude Motion were not tested.</p>
<ul>
<li><a href="https://support.claude.com/en/articles/8241126-uploading-files-to-claude" target="_blank" rel="noopener">Anthropic Help Center: uploading files to Claude</a></li>
<li><a href="https://claude.com/pricing" target="_blank" rel="noopener">Anthropic: plans and pricing</a></li>
<li><a href="https://support.claude.com/en/articles/17454997-get-started-with-claude-motion" target="_blank" rel="noopener">Anthropic Help Center: Claude Motion</a> (video limits, captions, plans)</li>
<li><a href="https://www.blackmagicdesign.com/media/partial/release/20260908-03" target="_blank" rel="noopener">Blackmagic Design: DaVinci Resolve 21.1, September 8, 2026</a></li>
<li><a href="https://www.cined.com/davinci-resolve-21-1-released-ai-assistant-integration-via-mcp-individual-hdr-trims-and-python-scripting-moves-to-studio/" target="_blank" rel="noopener">CineD: Resolve 21.1</a> and <a href="https://www.cined.com/davinci-resolve-21-2-1-released-ambisonic-microphone-support-2048-audio-buses-panasonic-v-log-rw2/" target="_blank" rel="noopener">CineD: Resolve 21.2.1, December 2, 2026</a></li>
<li><a href="https://claude.com/connectors/descript" target="_blank" rel="noopener">Claude connectors: Descript</a></li>
<li><a href="https://claude.com/connectors/adobe-for-creativity" target="_blank" rel="noopener">Claude connectors: Adobe for creativity</a> and <a href="https://blog.adobe.com/en/publish/2026/04/28/adobe-for-creativity-connector" target="_blank" rel="noopener">Adobe's launch post, April 28, 2026</a></li>
</ul>
</section>
