---
title: "I cloned my voice on a DGX Spark to narrate my YouTube videos"
description: "I trained a voice model on an hour of my own recordings and used it to narrate two explainer videos drawn entirely in code."
pubDatetime: 2026-12-09T12:00:00-08:00
heroImage: "/posts/local-voice-clone-youtube-explainers/hero.jpg"
tags: ["ai", "agents", "voice", "youtube", "developer-tools"]
draft: false
agentSummary: "George trained an Apache-2.0 voice model, VoxCPM2, on about an hour of his own recordings on a DGX Spark and uses it to narrate faceless explainer videos drawn in code. He kept the recordings local after his agent read ElevenLabs' terms, which take a perpetual license to uploaded audio, and a Chrome clock-drift bug in his recorder cost him 46 takes. The model still can't be told which word to stress, so he rewords lines instead."
agentPrompts:
  - "How much clean audio do I need to fine-tune a local voice clone, and how should I record it?"
  - "Which open text-to-speech models have licenses that allow a monetized YouTube channel?"
  - "How do I check voice-clone recordings for dropouts before they go into training?"
  - "Can I clone my voice without a GPU, and what are the privacy tradeoffs of hosted cloning or a rented GPU?"
---

I wanted a YouTube channel I wouldn't appear in, narrated in a voice that sounded like me. I also wanted the recordings to stay on my own machines.

On the night of October 22, I sent a Content agent a script, some audio, and a message. I wrote, "I want it to be fun and engaging in the way that popular YouTube channels are, but I don't want to be in the video. So it needs to be something where I'm not really shown."

The first video was live two weeks later.

{% youtube uvS6jfZN1NU %}

The narration is a clone of my voice, trained on about an hour of recordings. Along the way a Chrome bug ruined 46 takes, and the model I ended up with still can't be told which word to stress. Most of the work was done with Grok Bot agents, and "we" below means me and them.

## The first model

My benchmark was an ElevenLabs Instant Voice Clone, built from about three minutes of speech. A Voice agent read ElevenLabs' [terms](https://elevenlabs.io/terms-of-use), last updated October 9, 2026, and briefed me on them. They give ElevenLabs a perpetual, irrevocable, sub-licensable license to the audio you upload and the voice models built from it, for providing and improving their services and developing products. ElevenLabs says it won't commercialize a voice standalone without permission, and the training opt-out doesn't remove the license. I deleted the clips I'd uploaded and the small clone I'd made, and stayed local.

I have an NVIDIA DGX Spark with a GB10 chip and 121 GB of unified memory, and the voice work had to share it with a vLLM server, speech-to-text, and ComfyUI.

We started with Qwen3-TTS 1.7B Base, the model we'd been pointed to for local cloning. Longer reference clips gave no gain. Clips of 10 to 20 seconds worked best, and combining several made the voice worse.

Fine-tuning with the official scripts took two fixes on the Spark: standard attention, because flash attention isn't available on this chip, and an upstream bug fix, without which the first run produced a high-pitched voice and runaway generations. The run that sounded best used every style of recording I had, about 25 minutes. A second run trained only on persuasive and serious takes came out more consistent but flatter.

It still sounded worse than ElevenLabs, mostly on pacing. Ours rushed through the test paragraph in about 35 seconds, where ElevenLabs took 41. The similarity scores we computed didn't track what I preferred by ear.

## Recording the data

I recorded the first rounds on the Apple Studio Display's microphones, and the takes that mattered later on a Blue Yeti, reading scripts written in different styles. A small recorder page on my MacBook saved each take with its transcript.

Noise kept getting in. An air purifier showed up in round one and a low hum in round two, and one night the room was about 9 dB noisier. As best I can tell it was my fridge. For later training we ran DeepFilterNet3 on the audio, capped at 12 dB of reduction, which worked better than cleaning up the model's output afterward.

I also ad-libbed a word or two in three takes while trying to sound natural, and we corrected those transcripts to match what I said.

## The recorder bug that threw out 46 takes

I heard a click in a few recordings, then a stutter. After I spot-checked more, an agent scanned every take from the recorder and found it in takes 23 through 68. The first 22 were clean.

Chrome's audio path followed the clock of my Studio Display's speakers instead of the Yeti's, and the two drifted about 1%. To catch up, Chrome dropped short pieces of microphone audio, a bit under one per second, and no amount of denoising brings back audio that was never saved.

We quarantined all 46 takes and rebuilt the recorder to read straight from the Yeti's clock and warn when audio drops out. On the same one-minute test, the old recorder glitched within 15 seconds and the new one came through clean. I re-recorded the takes, and every new take now gets scanned for dropouts before it goes into training.

## Choosing VoxCPM2

Our best Qwen run still sounded worse than ElevenLabs, so we tried newer open models. By late October it was down to VoxCPM2 and one other open model, both fine-tuned on the same 415 clean clips, about 61 minutes of audio.

The other model's weights carry a research and non-commercial license, and a monetized channel would most likely need a separate written license from its maker. VoxCPM2 is Apache-2.0, and its model card says "free for commercial use." I wanted to keep monetization possible even though I don't expect much traction, and that license difference made VoxCPM2 the voice. This isn't legal advice.

On voice match the two were close, and both read a short test clip with zero word errors. VoxCPM2 is weaker at emphasis, and it lifted pitch on only 6 of 11 words we marked for stress.

VoxCPM2 has no emphasis tags, and markup didn't help. Typing "..." before a stressed word made the model read it as a real pause. Capitalizing was worse, because "IT" came out as the letters "I.T." in 64 of 66 takes, and italics garbled words. Rewording worked where markup didn't. Changing "That's it!" to "And that's it!" raised "it" by about 4.5 semitones and matched how I say it.

## Rendering the narration

Each narration is rendered sentence by sentence and assembled with pauses I choose, about 0.3 seconds at commas and 1.3 seconds at each slide change.

In an earlier take I heard clipped words, including in "starts fresh." The step that lengthened pauses had inserted silence into spots that weren't quiet, and 13 of 46 chunks had to be re-rendered or re-spliced. Since then we splice only where the audio is below about -45 dB and re-scan every render, and both published videos went through that check.

The verb "lives" came out like the noun until we respelled it "livz" in the text sent to the model. Whisper hears "Claude" as "Cloud" or "Clod," so a plain transcript check would mark a correct read as wrong. We run a phoneme check before and after every narration, and I settled "Claude" by ear.

Sharing the Spark had a cost too. A render for the skills video stalled at 29 of 82 chunks with swap full, and it finished after I OK'd unloading ComfyUI's models without stopping the service.

## Drawing the videos in code

The video side draws each frame with Node and a canvas library and encodes with ffmpeg. Python handles captions and timing, and a script generates the music from scratch. There's no image model or stock footage.

Each narration comes with two timing files, one row per slide break and one per sentence, and scenes are written against those times so the animations line up with the words.

In the first build, a check caught a full-screen saturated wipe that flashed bright at every section break. It became a dark wipe, and a flash check now runs on every build. The first script also quoted a "57% vs 30%" study that nobody could source, and that line came out. Chapter times are checked against the finished video, which runs longer than the narration.

{% youtube Rp5xxRDu5sA %}

The second video, built the same way, is called "What are agent skills? How SKILL.md works in Claude Code," and it went up on November 15. I've also published two Shorts: [Same AI model. Different harness. Different results.](https://youtube.com/shorts/Pbf85zImhWs) and [Skill, CLAUDE.md or MCP? Which one does what](https://youtube.com/shorts/b9GGU3r0eS0).

## Who did the work

I recorded the training takes and wrote the direction, and I approved each read and cut by ear. An earlier agent built the recorder and found the Chrome bug, and a Voice agent trained VoxCPM2 and rendered the narration. A Content agent built the videos in code.

## If you have a GPU

Here's the order that worked for us:

1. Check the license on the weights and on the code. [VoxCPM2](https://huggingface.co/openbmb/VoxCPM2) and [Qwen3-TTS 1.7B Base](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base) are Apache-2.0. [Chatterbox](https://huggingface.co/ResembleAI/chatterbox) is MIT.
2. Record about an hour of clean speech in mixed styles, using the same mic and the same distance for a whole session.
3. Scan every take for dropouts, clipping, and changed words before training. The recorder section above shows why.
4. Fine-tune. VoxCPM2's model card says a LoRA can adapt to a speaker with 5 to 10 minutes of audio and lists about 8 GB of VRAM for inference. We trained on about an hour, so I can't tell you what the short end sounds like, and I didn't measure VoxCPM2 training memory on a 24 GB card. Qwen3-TTS fine-tuning peaked around 19.5 GB.
5. Judge checkpoints by ear, and use Whisper word errors and speaker similarity when two takes sound close.
6. If a word needs stress, reword the line.
7. On a shared GPU, run one job at a time and keep at least 10 GB of host memory free.

## If you don't

Hosted cloning needs no hardware. As of December 1, ElevenLabs' [pricing page](https://elevenlabs.io/pricing) lists Instant Voice Cloning starting at its $6 per month plan and Professional Voice Cloning at $22, and paid plans allow commercial use. The license terms above still apply.

You can also rent a GPU and run the same open models. As of December 2, [RunPod's](https://www.runpod.io/pricing) page showed an RTX 4090 with 24 GB at $0.89 per hour and an RTX 3090 at $0.50, with prices varying by cloud tier. [Lambda](https://lambda.ai/pricing) listed a 48 GB A6000 at $1.09. A rental doesn't take a license to your voice, though your samples would still sit on someone else's machine.

On a Mac, [VoxCPM2](https://github.com/OpenBMB/VoxCPM) runs on Apple Silicon, but the README reports a quantized build on an M4 Pro generating slower than playback, at a real-time factor of about 1.76. I haven't seen or tested LoRA training on a Mac.

If you'd rather skip training, Qwen3-TTS can clone from a single clean clip of 10 to 20 seconds. [Kokoro](https://github.com/hexgrad/kokoro) is an Apache-2.0 model with fixed voices that runs on a laptop CPU.

Please clone only your own voice, or one you have written permission to use.

My videos are now narrated by a local model of my voice, and the recordings it learned from have stayed on my own machines.

I'm not planning to share the pipeline behind the videos publicly. If you're interested in it, [let's chat](mailto:hello@georgediab.net?subject=Voice%20clone%20pipeline). Enough interest might talk me into making it public.
