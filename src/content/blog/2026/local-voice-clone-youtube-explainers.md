---
title: "I cloned my voice on a DGX Spark to narrate my YouTube videos"
description: "I trained a voice model on an hour of my own recordings and used it to narrate two explainer videos drawn entirely in code."
pubDatetime: 2026-12-03T10:00:00-08:00
heroImage: "/posts/local-voice-clone-youtube-explainers/hero.jpg"
tags: ["ai", "agents", "voice", "youtube", "developer-tools"]
draft: true
---

I wanted a YouTube channel I wouldn't appear in, narrated in a voice that sounded like me. I also wanted the recordings to stay on my own machines.

On the night of October 22, I sent a Content agent a script, some audio, and a message. I wrote, "I want it to be fun and engaging in the way that popular YouTube channels are, but I don't want to be in the video. So it needs to be something where I'm not really shown."

The first video was live two weeks later.

{% youtube uvS6jfZN1NU %}

The narration is a clone of my voice, trained on about an hour of recordings. A Chrome bug in the recorder ruined 46 takes. One night, as best I can tell, my fridge made the room a lot noisier. The model I ended up with still can't be told which word to stress. Most of the work was done with Grok Bot agents, and "we" below means me and them.

## The first model

My benchmark was an ElevenLabs Instant Voice Clone, built from about three minutes of speech.

A Voice agent read ElevenLabs' [terms](https://elevenlabs.io/terms-of-use), last updated October 9, 2026, and briefed me. The terms give ElevenLabs a perpetual, irrevocable, sub-licensable license to the audio you upload and the voice models built from it. That license is for providing and improving their services and developing products. They say they won't commercialize the voice standalone without permission. There is a training opt-out, but it doesn't remove the license. After that briefing I deleted the clips I'd uploaded and the small clone I'd made, and stayed local.

I have an NVIDIA DGX Spark with a GB10 chip and 121 GB of unified memory. It already runs a vLLM server, speech-to-text, and ComfyUI. The voice work had to share it.

We started with Qwen3-TTS 1.7B Base, the model we'd been pointed to for local cloning. The first test was whether a longer reference clip helps. It doesn't. Clips of 10 to 20 seconds worked best, and longer ones gave no gain. Combining several clips made the voice worse.

We fine-tuned with the official scripts and two fixes: standard attention, because flash attention isn't available on this chip, and an upstream bug fix. The first run, before that fix, produced a high-pitched voice and runaway generations. Training took about 20 seconds per epoch.

The run that sounded best used every style of recording I had, about 25 minutes. A second run trained only on persuasive and serious takes was more consistent but flatter. The broader set won.

It still sounded worse than ElevenLabs, mostly on pacing and expressiveness. Ours rushed: about 35 seconds against ElevenLabs' 41. Pitch variation was lower too, about 2.8 to 3.3 semitones against 4.09. The similarity scores we computed didn't track what I preferred by ear.

## Recording the data

The first rounds were on the Apple Studio Display's microphones. The takes that mattered were later, on a Blue Yeti, with scripts written in different styles. A small recorder page on my MacBook saved each take with its transcript.

An air purifier showed up in round one at a signal-to-noise ratio of 24 to 31 dB. A low hum showed up in round two, and later one night the room was about 9 dB noisier. As best I can tell it was my fridge. For later training we ran DeepFilterNet3 on the audio, capped at 12 dB of reduction, and left the output alone. That beat cleaning up the output afterward.

I also ad-libbed. In three takes I changed a word or two while trying to sound natural. The fix was to correct the transcript to match what I said.

## The recorder bug that threw out 46 takes

I noticed a click in a few recordings, then a stutter. I spot-checked more, and an agent scanned every take from the recorder. Takes 23 through 68 all had it. The first 22 were clean.

Chrome's audio path followed the clock of my Studio Display's speakers. The Yeti had its own clock, and the two drifted about 1%. To catch up, Chrome dropped short pieces of microphone audio, a bit under one per second. Recording 30 had seven of them, clustered around 2.1 to 2.6 seconds. The audio was missing. Denoising couldn't bring it back.

We quarantined all 46 takes. We rebuilt the recorder to read straight from the Yeti's own clock, and it now warns when audio is dropped. A one-minute test came through with no gaps. The old recorder glitched within 15 seconds on the same test. The takes were re-recorded, and every new take now gets scanned for dropouts before it is used in training.

## Choosing VoxCPM2

ElevenLabs still sounded better than our best Qwen run. We tried newer open models.

By late October we had two serious candidates, VoxCPM2 and one other open model. Both were fine-tuned on the same 415 clean clips, 61.3 minutes of audio. We passed on the other model for licensing. Its weights are released under a research and non-commercial license, and a monetized channel would most likely need a separate written license from its maker. VoxCPM2 is Apache-2.0, and its model card says "free for commercial use." I wanted to keep monetization possible even though I don't expect much traction. VoxCPM2 became the voice. This isn't legal advice.

Early in the comparison, on a short clip, VoxCPM2 scored 0.822 on speaker similarity against 0.817 for the other model, and both transcribed with zero word errors. VoxCPM2 is weaker at emphasis. The other model lifted pitch on all 11 words we marked for stress, and VoxCPM2 lifted 6.

VoxCPM2 has no emphasis tags. We tested the usual tricks. None of them worked. Typing "..." before a stressed word makes the model read it as a real pause, on 29 of 32 beats, including a 0.59-second gap between "It" and "can't." Capitalizing doesn't help either: "IT" came out as the letters "I.T." in 64 of 66 takes. Italics garbled words. Stress varied more by random seed than by any setting. Changing "That's it!" to "And that's it!" raised "it" by about 4.5 semitones and matched how I say it.

## Rendering the narration

Each narration is rendered sentence by sentence, then assembled with pauses I choose. I wanted commas to last about 0.3 seconds on average and a pause of about 1.3 seconds at each slide change.

An earlier take had clipped words in the read. The phrase I flagged was "starts fresh." Most of those came from the step that lengthened pauses. It inserted silence into spots that weren't quiet, only 25 to 37 dB down. Thirteen of 46 chunks needed re-rendering or re-splicing. The splice rule from that fix carried into the published pipeline. We splice only where the audio is below about -45 dB, and we re-scan every render.

The verb "lives" came out like the noun in an early render until the text fed to the model was respelled "livz." Whisper hears "Claude" as "Cloud" or "Clod." A transcript check alone would flag a correct read. We run a phoneme check before and after every narration, and for "Claude" I settled it by ear. "Coding" versus "coating" stayed borderline on every checkpoint we tried.

A render for the skills video stalled at 29 of 82 chunks. ComfyUI was holding about 27 GB, vLLM about 56 GB, and speech-to-text about 4 GB, with swap full. I OK'd unloading ComfyUI's models without stopping the service, and the render finished.

## Drawing the videos in code

The video side uses Node and a canvas library to draw each frame. Python handles captions, timing, and the music. ffmpeg encodes the file. There is no image model and no stock footage. The music is generated from scratch by a script.

Each narration comes with two timing files, one row per slide break and one per sentence. The script marks each slide with a `[SLIDE]` line, and scenes are written against those times so the animations line up with the words.

A check caught a problem in the first build. The section wipe was a full-screen saturated panel, and average brightness jumped from about 50 to between 150 and 210 at every section break. It became a dark wipe, and a flash check now runs on every build. The first script also quoted a "57% vs 30%" study that nobody could source, and that line came out. Chapter times are checked against the finished file, which is longer than the narration once the intro, end card, and section pauses are in.

{% youtube Rp5xxRDu5sA %}

The second video, built the same way, is called "What are agent skills? How SKILL.md works in Claude Code," and it went up on November 15. I've also published two Shorts: [Same AI model. Different harness. Different results.](https://youtube.com/shorts/Pbf85zImhWs) and [Skill, CLAUDE.md or MCP? Which one does what](https://youtube.com/shorts/b9GGU3r0eS0).

## Who did the work

I recorded the training takes and wrote the direction and delivery notes. I approved each read and cut by ear.

The voice work started with one agent, who built the recorder, found the Chrome clock-drift bug, and ran the early fine-tunes and renders on the Spark. I later handed that work to a dedicated Voice agent. Voice had two standing rules: clean takes only, and one GPU job at a time. Voice trained VoxCPM2 and rendered the narrations that shipped. A Content agent built the videos in code around that audio, and wrote the checks that run on every build. Uploads go up as Private first and only go public when I say so.

## If you have a GPU

Here's the order that worked for us:

1. Check the license on the weights and on the code. [VoxCPM2](https://huggingface.co/openbmb/VoxCPM2) and [Qwen3-TTS 1.7B Base](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base) are Apache-2.0. [Chatterbox](https://huggingface.co/ResembleAI/chatterbox) is MIT.
2. Record about an hour of clean speech in mixed styles, using the same mic and the same distance for a whole session.
3. Scan every take for dropouts, clipping, and changed words before it is used in training. Our 46 ruined takes came from a Chrome recorder that used the speakers' clock for a USB mic. The rebuilt recorder reads the mic's clock and warns when audio is dropped.
4. Fine-tune. VoxCPM2's model card says a LoRA can adapt to a speaker with as little as 5 to 10 minutes of audio, and lists about 8 GB of VRAM for inference. On an RTX 4090 it reports a real-time factor of about 0.30. Those are the card's claims. We trained on about an hour. I can't tell you what the short end sounds like, and I didn't measure training memory for VoxCPM2 on a 24 GB card. Qwen3-TTS fine-tuning peaked around 19.5 GB.
5. Judge checkpoints by ear, and use the numbers when two takes sound close. We tracked Whisper word errors per sentence, speaker similarity, and pitch lift on stressed words.
6. If a word needs stress, reword the line. Markup didn't work in our tests.
7. On a shared GPU, run one job at a time and keep at least 10 GB of host memory free.

## If you don't

Hosted cloning needs no hardware. As of December 1, ElevenLabs' [pricing page](https://elevenlabs.io/pricing) lists Instant Voice Cloning starting at its $6 per month plan and Professional Voice Cloning at $22. Paid plans allow commercial use. The license terms I mentioned earlier still apply.

You can also rent a GPU and run the same open models. [RunPod's](https://www.runpod.io/pricing) page, as of December 2, showed an RTX 4090 with 24 GB at $0.89 per hour and an RTX 3090 at $0.50, with prices varying by cloud tier. [Lambda](https://lambda.ai/pricing) listed a 48 GB A6000 at $1.09. A rental doesn't take a license to your voice. That's a smaller privacy question. Your samples would still sit on someone else's machine.

On a Mac, [VoxCPM2](https://github.com/OpenBMB/VoxCPM) runs on Apple Silicon. The README reports a real-time factor of about 1.76 for a quantized build on an M4 Pro. Generation is slower than playback. I haven't seen or tested LoRA training on a Mac.

If you'd rather skip training, Qwen3-TTS can clone from a single clean clip of 10 to 20 seconds. [Kokoro](https://github.com/hexgrad/kokoro) is an Apache-2.0 model with fixed voices that runs on a laptop CPU.

Please clone only your own voice, or one you have written permission to use.

My videos are now narrated by a model that sounds like me, trained on recordings that stay on my own machines. It still can't stress a word on command, so when a line needs emphasis I rewrite the line.

I'm not planning to share the pipeline behind the videos publicly. If you're interested in it, [let's chat](mailto:hello@georgediab.net?subject=Voice%20clone%20pipeline). Enough interest might talk me into making it public.
