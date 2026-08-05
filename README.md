# Mic/Camera Voice Trigger

A repurposed camera remote turned into a physical hotkey device for hands-free voice interaction with Claude.

## What it is

An old camera remote with two physical buttons, remapped to control a voice-driven AI workflow from anywhere in the house — no keyboard or screen required to start or submit a prompt.

- **Top button** — Opens [Aqua Voice](https://withaqua.com/) and automatically starts a voice session with Claude. Works no matter what I'm doing or where I am in the house.
- **Bottom button** — Mapped to Enter, so submitting/accepting whatever Claude has transcribed is a single click.

## Why

I wanted to talk to Claude hands-free without having to be at a keyboard — walking around the house, cooking, whatever. Repurposing a remote I already had (instead of buying a dedicated device) turns two otherwise-idle buttons into a physical shortcut for the whole voice-to-AI loop: trigger → speak → submit.

## How it works

1. The remote connects like any standard Bluetooth/RF remote and its two buttons are read as ordinary key events.
2. Button 1 is bound to open Aqua Voice and immediately start listening.
3. Button 2 is bound to the Enter key, so it submits whatever's been dictated into Claude.

## Status

Working daily-driver setup. No metrics or repo history beyond this writeup yet — this is primarily a documentation of the hack.

## Possible next steps

- Add a third mapping (e.g. cancel/stop listening).
- Document the exact remapping tool/config used, for reproducibility.
- Extend to trigger other AI tools beyond Claude.
