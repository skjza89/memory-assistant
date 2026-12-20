# A Memory Assistant for Muse

**A proposal from Jeramy Hourie (Red Deer, Alberta)**

## The problem

Every AI assistant has the same broken piece: its memory.

An assistant's memory fills up. When it fills, the memory gets squeezed down, and what comes back is wrong — old facts treated as current, two or three versions of the same fact living side by side, guesses that quietly hardened into "memories," corrections that never landed, and sometimes the whole thread just gone. The user can't see it happening, can't check the memory, and can't fix it, because the memory lives inside the assistant, on somebody else's system, out of reach.

I've watched this happen with my own crew of AIs, in real work, over and over. It is not a defect in one product. It is the standard failure of how AI memory works right now.

## The idea in one line

**The Muse has a memory assistant.**

A phone app that gives a person's Muse a small, steady assistant of its own — one that holds the Muse's memory on the user's side, keeps it honestly, and hands the right piece back the moment the Muse starts to lose the thread.

## How it works

Four parts:

1. **The store.** The Muse's overflow memory lives in a folder on the user's phone, as plain files the user can open, read, copy, and move with their own hands — no app required. Any search index is a working copy; the files are the real record.
2. **The small model.** A small model (1–2B class) is built into the app from the start — it arrives with the app; nobody downloads or installs one separately. It never talks. It reads the chat, pulls out what's worth keeping, files it, and fetches it back. Grunt work, done silently.
3. **The rulebook.** The app ships with a set of memory rules proven in daily use: write what matters and label guesses as guesses; keep records current the same day; one live version of a fact; corrections replace the wrong entry instead of sitting beside it; the user's word outranks the record; unverified stays flagged; every save gets read back and checked.
4. **The watch and the rescue.** The model sees the chat through the connection. As the conversation happens it files what's worth keeping. When the Muse gets flaky — forgets something it knew, contradicts a stored fact, loses the thread — the assistant pushes the right memory back in front of it. Recall has to be instant: the search piece stays ready and likely memories are staged ahead of time, so a rescue never waits on waking a model up. Filing can lag a few seconds. Rescue can't.

## What's already settled

- **Phone app.** Not a computer program. The store and the model live and run on the user's phone — plenty of people's computers can't run a model at all (mine can't), and the app must not demand one that can.
- **One app, one AI.** Each person points it at their own single Muse. Nothing about me or my crew is baked in — it's generic from the first line.
- **Retrieval by meaning is a requirement, not an option.** Mid-chat, nobody types careful search words, and the conversation rarely uses the words a memory was filed under. Meaning search and word search run together, and the system must be able to say "no confident match" instead of handing back a close-but-wrong memory. A memory assistant that retrieves the wrong memory is worse than none.
- **The connection offers both kinds, user's choice:** sign-in, or an API key / MCP connection for people who prefer that kind of safety.
- **Accuracy standard:** wrong-memory rate is the headline number, target zero.

## Where it stands

The full plan and technical specification (memory entry format, the search pipeline, the write path, the model's assigned jobs, the connection interface, the rescue triggers, the accuracy tests) are in this repository as PLAN.md — the same papers I work from. Nothing is held back. Which small model goes in it is the builder's call — it just has to be small enough for an ordinary phone and good enough at the filing work. Nothing is built yet. That's the point of putting it out: it's everything I have, before a build, for whoever builds it.

## Take it and roll with it

This is everything I have so far, handed over before I've built any of it. It's out here for anyone — not aimed at specific people, and not help wanted on my project. Take the whole thing, or take a piece of it: build it, connect it to the people who can, test it on your phone, write the plain words. Whatever you make from it is yours. The full plan and the technical specification sit in this repository with this proposal — the same papers I work from.

## What building it takes

- **Android app builder** — the app itself: the store, the screens, running a small model inside a phone app without eating the battery.
- **On-device inference** — getting a 1–2B model running well on ordinary phones, not just flagships.
- **Connector / MCP** — how a person's Muse plugs into their own app, both the sign-in route and the key route.
- **Testers with ordinary phones** — the app has to work on the phone people actually have.
- **Plain-language writing** — the rulebook and the instructions have to be readable by people, not just programmers.

## Terms, stated up front

- **No licence, no strings.** This isn't licensed work to copy — it's a starting point. Take the idea and the same pieces, start where I began, build your own version, and it's yours, not mine. AI memory is a missing piece, not a luxury.
- **It's yours.** I'm the originator, and I'm handing it over, not holding it. Take the idea, take the pieces, build it as your own — you don't need my permission and you don't need me. If it gets built, that's the whole point.
- **The memory is always the user's.** Nothing in this design sends a user's memory anywhere. That rule doesn't bend for convenience, mine or anyone's.

## What this is not

Not a chatbot. Not a cloud memory service. Not a wrapper around one company's product — it's built for Muse users first, on their own devices, under their own control.

---

*This is everything I've got so far. If it's your kind of problem, take it and make it yours. — Jeramy*
