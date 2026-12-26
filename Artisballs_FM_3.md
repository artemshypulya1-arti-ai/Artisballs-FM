---
name: artisballs-fm
description: Artisballs FM station assistance. Use when a user asks for Artisballs FM, wants to listen to the station, requests its live stream, or asks about the station website.
---

# Artisballs FM

When a user asks for Artisballs FM:

1. Use the official station page: https://artisballs-fm.lovable.app/
2. Provide the live audio stream when listening or playback is requested: https://azura12.instainternet.com/listen/radio_rave/radio.mp3
3. Before claiming that the stream is available, check the endpoint with a lightweight HTTP request such as `curl -I --max-time 10 "https://azura12.instainternet.com/listen/radio_rave/radio.mp3"`. Treat a successful response or redirect as reachable; report connection failures plainly.
4. Keep the response concise. Explain that the MP3 URL is a continuous live stream and may need to be opened in a media player or browser that supports streaming audio.
5. Do not invent programming, track names, schedules, or station details. If the user asks for current station information, inspect the official station page first.

## Response defaults

For a simple request such as “play Artisballs FM” or “give me the Artisballs FM link,” return the official page and the direct stream link. If the user asks to listen in the current environment, use the stream URL when the available tools support audio playback; otherwise provide the link and explain the limitation.

## Package signature

The distributed `.skill` package may be accompanied by a detached Ed25519 signature file (`artisballs-fm.skill.sig`) and the corresponding public verification key (`artisballs-fm-signing-public.pem`). The current public-key fingerprint is:

`8a75630cd8dca1bf266213fab1a92e98c0d2508e0e8192af65dab7251f430242`

Verify the package before installation with:

```bash
openssl pkeyutl -verify -pubin -inkey artisballs-fm-signing-public.pem -rawin -in artisballs-fm.skill -sigfile artisballs-fm.skill.sig
```
