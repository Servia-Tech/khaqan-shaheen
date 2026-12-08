---
title: "An AI voice agent on your own phone system: latency, handover and fallback"
description: How I design an AI agent that answers inbound calls on the company's own telephony: a latency budget, barge-in, a handover that never traps the caller, and a fallback that restores the old routing in one step.
date: 2026-12-09
type: tutorial
tags: [voice-agent, telephony, ai-agent, python, voip]
---

# An AI voice agent on your own phone system: latency, handover and fallback

An inbound call reaches the phone platform, which streams the caller's audio to a service you control. That service transcribes it, asks a language model for the next reply, speaks the reply back, and hands the call to a person whenever it cannot help. The model is the easy part. Latency, handover and the off switch decide whether callers experience help or a broken phone.

I built one for a manufacturing group in the UAE, on telephony that sits inside my own IT function rather than with an outside supplier. What follows is the shape of that design in generic Python, not production code, and it applies to any platform that can route a call to a service you run.

## Step 1: decide why the agent exists

Start with the calls that are pure loss. For a manufacturer selling across several time zones, that is the call that rings out after hours. The caller does not leave a voicemail. They call the next supplier, and nobody ever records that the call happened, so the loss is invisible.

Introduce the agent where an unanswered call is already the worst outcome. If it is only slightly better than a ring tone there, you have lost nothing. If it were placed in front of your best customers' direct lines first, a bad day would cost real relationships.

## Step 2: run it on your own platform if you can

Most teams buy a hosted voice service and point their numbers at someone else's cloud. That means a cost per minute, caller audio leaving your estate, and a dependency on a supplier's roadmap. If you administer the phone system yourself, you can build the agent onto it instead: numbers, extensions and routing carry on working as they did, and the agent is one more destination in the dial plan.

This is the reason telephony belongs with IT. Whoever owns the dial plan can put the agent in, take it out, and send calls back to the old routing without raising a ticket with anyone.

## Step 3: set a latency budget before writing code

On chat, a one second pause is invisible. On a call it is a silence, and the caller decides the line is dead. So write the budget down first and measure against it from the first prototype.

Break one turn into stages: detecting that the caller has finished speaking, transcription, the model's first words, and the first audio of the reply. Each stage gets a share of the budget. The practical rules that came out of this:

- Stream everything. Do not wait for the full transcript, the full model answer or the full audio file.
- Start speaking on the first complete sentence from the model, not the last.
- Keep replies short. A caller will tolerate a short answer. They will not tolerate a paragraph read aloud.
- Use a spoken acknowledgement for anything slow, such as a lookup in the ERP, so the line is never silent.

```python
import asyncio
import time

TURN_BUDGET_S = 1.2  # first audio out, measured from end of caller speech

async def handle_turn(call, audio_in):
    t0 = time.monotonic()
    text = await transcribe(audio_in)              # streaming speech to text
    first_chunk = True
    async for sentence in stream_reply(call.history, text):   # model, sentence by sentence
        await call.speak(sentence)                 # text to speech, played as soon as it exists
        if first_chunk:
            call.metrics.record("first_audio_s", time.monotonic() - t0)
            first_chunk = False
    call.history.append((text, call.last_reply))
```

Log `first_audio_s` for every turn. A latency problem you do not measure only turns up as callers hanging up.

## Step 4: handle barge-in

People interrupt. If the agent keeps talking over a caller who says "no, the other order", the call is over. While the agent is speaking, keep listening, and when the caller speaks, stop playback at once and treat the new speech as the next turn. Test this on a poor line, because background noise and echo trigger false interruptions, and an agent that stops at every cough is as bad as one that never stops.

## Step 5: design the handover first

An agent that traps a caller in a loop is worse than the ring tone it replaced. Hand over when any of these is true:

- The caller asks for a person, in any wording, in any of the languages you serve.
- The agent has failed to understand the caller twice in a row.
- The topic is one the agent must not decide: price commitments, complaints, anything with a legal or financial consequence.
- A tool call fails, or the model service does not answer inside the budget.

```python
MAX_MISUNDERSTOOD = 2

def should_hand_over(call, intent):
    return (
        intent in {"wants_person", "complaint", "price_commitment"}
        or call.misunderstood >= MAX_MISUNDERSTOOD
        or call.degraded            # a dependency timed out
    )
```

Hand over to a person who can pick up, or to a clear next step: a callback request recorded with the number and the reason. Never to a menu that sends the caller back to the agent.

Callers to a business in this region speak many languages and accents, often on poor connections. Build the handover test around the worst call you can imagine, not the best.

## Step 6: write the fallback before the first live number

Decide what happens when the agent is down, slow or misbehaving, and test that path before any real call touches the agent. In my design the fallback is the routing the numbers had before the agent existed, and one person can restore it in a minute, without a developer.

Add a watchdog as well. A health check that places a test call at intervals and alerts when the first audio is late or missing catches the failure that logs do not: the system is up and silent. Silence from an agent looks, from outside, exactly like a business that does not answer.

## Step 7: log the calls, not the callers

You need to review what the agent did, and you need to keep callers' privacy. Record structured outcomes: time, duration, intent, whether it was handed over, first-audio latency per turn, and which fallback fired. Keep the platform's own call records as the source of truth for how many calls were handled. Do not use recordings or transcripts in demonstrations or write-ups, and decide a retention period before you store any audio at all.

## Step 8: what goes wrong

- Latency drifts. A model provider slows down at peak time and your turn budget quietly doubles. Alert on the median and the slowest turns, not only on errors.
- Accents and poor lines. Accuracy on a clean test call tells you very little. Review real handovers weekly and look for the pattern.
- Echo and noise. The agent hears its own voice or a workshop in the background and interrupts itself.
- Dependencies. The ERP lookup fails mid-call. Say so plainly, take a callback, and hand over.
- Overreach. The agent answers a question it should have escalated because nobody wrote that case down. Keep a written boundary, and change it whenever a real call shows it was wrong.

## Common questions

### Should the agent pretend to be a person?

No. Say at the start that it is an automated assistant and that a person is available. Callers forgive a machine that is honest about being a machine. They do not forgive one that wastes their time pretending.

### Is a hosted voice service ever the right choice?

Yes, when you do not administer your own phone platform or have nobody to run the service. The design here is the same either way. What changes is who owns the dial plan, where the audio travels and how the cost grows with call volume.

### How do you know it is working?

By the handover rate, the first-audio latency and a weekly read of the real handovers, not by how good the demo sounded. If the handover rate is falling because callers are being resolved, that is progress. If it is falling because callers are giving up, the latency numbers will show it.
