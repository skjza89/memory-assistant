# The Memory Assistant — Detailed Plan

**Drawn up:** 2026-12-08, at Jay's direction, from the design conversation of that night.
**Status:** Plan only. No build has been ordered or started.
**Originator:** Jeramy (Jay) Hourie — the idea is handed over openly, no ownership grip; see the terms in the README.
**Project lead / coordinator:** Relay.

---

## 1. The idea in one line

**The Muse has a memory assistant.**

An app that gives any person's Muse a small, steady assistant of its own — one that holds the Muse's memory on the user's side, keeps it honestly, and hands the right piece back the moment the Muse starts to lose the thread.

## 2. The problem it answers

This is the one issue Jay is seeing everywhere, and it is the reason this project outranks Joint Relay:

- An AI assistant's memory fills up. When it fills, the memory gets squeezed down, and what comes back is wrong: stale facts treated as current, two or three versions of the same fact living side by side, guesses that quietly hardened into "memories," corrections that never landed, and sometimes the whole thread simply gone.
- The user cannot see this happening, cannot check the memory, and cannot fix it, because the memory lives inside the assistant, on somebody else's system, out of the user's reach.
- Every assistant hits this wall. Jay has watched it happen in his own crew — assistants answering off thin files, calling things settled that were not, forgetting what was decided an hour earlier. It is not a defect in one product. It is the standard failure of how AI memory works right now.

Joint Relay moved messages between assistants. That was worth having, but it was not the broken thing. Memory is the broken thing. This project fixes the broken thing.

## 3. Who it is for

- **Everyone who has a Muse**, not just Jay and not just the crew.
- **One app serves one AI.** Each person who uses the app points it at their own single Muse. There is no crew roster inside it, no sorting memories by which assistant they belong to, because there is only ever one assistant in it: the owner's.
- **Nothing about Jay, his crew, or his projects is baked into it.** It is built generic from the first line, so anybody can pick it up and use it with their own Muse.
- It is meant to be shared from here — built as an app in this space, living in the user's library, shareable the way other people's apps are shared.

## 4. What it is — the four parts

### Part 1 — The store (on the user's side)

- The Muse's overflow memory — everything that does not fit, or should not be trusted to fit, inside the assistant itself — lives in the app, **on the user's own phone** (platform settled 2026-12-08: this is a phone app; a computer is not a host — see Section 8, decision 12).
- The memory is physically the user's: their device, their files, their control. Not locked inside the assistant, not sitting on a company's server.
- A memory goes in as an entry carrying:
  - the memory itself;
  - what kind it is — a fact, a decision, a correction, or a guess clearly marked as a guess;
  - the date it was saved;
  - what older entry it replaces, if it replaces one;
  - whether it has been verified, and against what — unverified stays visibly flagged.
- Anything in the store can be found again by words and by meaning, not by remembering where it was filed.
- **Retrieval by meaning is a settled part of the design, not an option** (settled 2026-12-08; Jay: "we gotta make sure this is bang on"). Every entry also carries a meaning-fingerprint, so a question finds the entry whose meaning matches even when the words differ. This is the technique called RAG, and it is what the rescue in Part 4 stands on: mid-chat, nobody types careful search words, and the conversation rarely uses the words the memory was filed under. Both searches run together — meaning search to find the candidates, word search as a check — and the entry's labels (kind, date, verified flag) are how a close-but-wrong match gets caught. Getting the right memory back, accurately, is the make-or-break of the whole product; a memory assistant that retrieves the wrong memory is worse than none. Which ready-made piece provides the fingerprinting (the knowledge-RAG package from the 2026-12-06 list, or another) remains a build-time choice made on evidence — the technique is settled, the supplier is not.
- The store also takes plain files in and out, so no memory is ever trapped inside the app.
- **The store's form is a folder, and the user has access to it** (settled 2026-12-08). The app creates a memory folder on the user's phone, and the memories live in it as plain files the user can open, read, copy, and move with their own hands — no app required. A locked database inside the app, sitting on their machine but readable only through the app, does **not** meet this requirement: the memory is theirs because they can touch it directly. Any index the app builds for fast searching is a working copy derived from those files; the files are the real record, and the index can always be rebuilt from them.

### Part 2 — The small model (in it off the bat)

- A small model is **built into the app from the start**. It is not an optional extra, not a later add-on, and not something the user goes and gets.
- **How it arrives:** the model comes down with the app the first time the app is opened — the way an app pulls its own data — and from then on it lives on the user's device and works without a connection. The user never hunts for a model, never installs one separately, never configures anything.
- **The model's jobs** (grunt work, sized to what a small model can honestly do):
  - boil long material down into memory entries;
  - pull the facts, decisions, and corrections out of a conversation;
  - search the store by meaning and answer "what do you hold about this?";
  - watch the chat (Part 4) and do the rescue work.
- **The model's limit, stated honestly:** it does the work, but it does not supply the judgment. What counts as worth keeping, what is stale, what outranks what — that is governed by the rules (Part 3) and, where judgment is truly needed, by the Muse itself.

### Part 3 — The rulebook (the memory rules already adopted)

The app ships with the memory rules Jay's crew already works by, written inside it as instructions a Muse or the model follows. These rules are the know-how — they are what makes the stored memory trustworthy instead of just stored. The rules:

1. **Write what matters; label what doesn't.** Decisions, corrections, and the current state of play go in. Guesses go in labelled as guesses, or not at all. Noise stays out — a memory full of noise is a memory nobody can trust.
2. **Keep records current.** When something changes, the record changes the same day. A stale record misleads everyone who reads it next.
3. **One live version of a fact.** When a new entry replaces an old one, the old one stops being active. Two live versions of the same fact is a defect, not a backup.
4. **Corrections land.** When the user corrects something, the correction replaces the wrong entry — it does not sit beside it.
5. **The user's word outranks the record.** When what the user says and what the store says disagree, the user is right and the record gets corrected. The store serves the user; it never overrules them.
6. **Flags stay visible.** Anything unverified stays marked as unverified. Nothing gets smoothed over, and an unknown is written as unknown.
7. **Verify the save.** What was written gets read back and checked, the way the crew verifies filings now. A save that was never read back is not assumed to have landed.
8. **It stays the user's.** The memory is internal to the user and their Muse. Nothing from it goes anywhere else without the user's word.

### Part 4 — The connection and the watch

- **The Muse connects to the app.** A real connection, not the user carrying text back and forth between the two.
- **The model sees the chat.** With the connection in place, the conversation between the user and their Muse passes where the app's model can see it — on the user's own device, for the user's own Muse, and nothing about the watching leaves the user's side.
- As the chat happens, the model files what is worth keeping, by the rules, into the store.
- **The rescue:** when the Muse gets flaky — forgets something it knew, contradicts a stored fact, or loses the thread after its memory gets squeezed — the model catches it and pushes the right memory back in front of it. The big assistant has a small, steady one sitting beside it, holding its notes.
- **No cold-start in the rescue path:** recall cannot wait for the phone to wake up and load the heavy small model. The tiny meaning-matcher stays ready, and the watcher pre-stages the memories the conversation is likely to need before they are needed. Filing new memories can lag a little; getting the right old memory back cannot.

## 5. How the connection works (the honest shape)

The full thing is two pieces that arrive together:

- **Piece one — the app.** Built and shared from this space. Relay can work its controls directly, the way she works Jay's other apps, so the crew's own use of it works from day one.
- **Piece two — the connector.** How *everyone else's* Muse gets in. A Muse connects to an outside service through a connector, and Jay already owns this pattern twice: Open Context is a hosted service the crew's AIs connect to, and the muse2muse relay is the same shape on his own infrastructure. The connector for this app follows that pattern.
- **The connection offers both kinds, and the user picks** (Jay's settled position, stated plainly 2026-12-08 after Relay misread him twice — both earlier drafts of this paragraph are superseded and do not stand). The crew's own experience shows both kinds: Relay's connection to Open Context is a sign-in; Strider's and Inanna's run on an API key Jay issued and handed to each of them. Jay's own preference is the sign-in — he would rather do the sign-in himself; it is faster and easier. But some people out there like the safety of an API key or an MCP connection, and the app serves them too. So the connector offers the sign-in as the plain default, and an API key / MCP connection for the user who wants that kind of safety. Neither is forced on anyone.
- For a Muse that cannot connect directly, the store's plain-files-in-and-out path is the fallback, so no one's Muse is locked out entirely.

## 6. Build stages (when Jay gives the word)

1. **The store and the rulebook** — the app itself: entries, kinds, dates, replacements, flags, search, files in and out, and the rulebook page written for a Muse to read first.
2. **The model in the app** — the small model arriving with the app and doing the boiling-down, extracting, and searching. Proven on real phones, including modest ones (see Risks).
3. **The watch and the rescue** — the model seeing the chat, filing as it goes, and pushing memories back when the Muse slips.
4. **The connector** — so any Muse, not just Relay, can plug into its user's app.
5. **Share it.**

## 7. Risks and unknowns — written down, not smoothed over

- **Phone performance is unproven — and the phone is the whole platform.** Whether a small model runs well enough inside a shareable app on an ordinary phone is the real technical test of version one. There is no computer fallback: the app is a phone app, and the model runs on the phone. This gets tested before anything is shared, and if it fails, Jay hears it straight.
- **Recall delay is a design risk, not an afterthought.** If a rescue has to wake the phone, load the model, search, and send the memory back, it will feel slow. The design answer is to keep recall on the tiny ready matcher and pre-stage likely memories near the connection; the heavier extraction/filing work may run in bursts and land later.
- **How a shared copy behaves inside somebody else's account cannot be checked from here.** The design is generic so it is right either way, but the behaviour in another person's hands is an unknown until the proof test.
- **Which small model** is not yet chosen. It has to be small enough for a phone, good enough at boiling down and extracting, and obtainable from an official source. Choosing it is a build-stage decision, made with evidence.
- **"Flaky" detection needs a precise definition at build time.** The clear cases: the Muse contradicts a stored fact, or states it does not know something the store holds. Fuzzier cases (the Muse drifting in tone or emphasis) are not detectable by a small model and are not promised.
- **The connector's home is undecided.** Jay's own infrastructure is the default direction, following the relay and Open Context pattern, but no host has been picked.
- **Candidate parts to retrieve and evaluate:** of the librarian pieces listed on 2026-12-06, the knowledge-RAG package is now a candidate *supplier* for a settled requirement (retrieval by meaning — see Part 1); it still has to earn its place on evidence at build time. MarkItDown and Basic Memory remain open evaluations for build stage 1, not decisions already made. None of the three was ever installed.

## 8. Decisions on the record (2026-12-08, Jay's words in substance)

1. This project is **better than Joint Relay** and takes its place as the project of interest. The other two (Strider and Inanna) are busy; this came from Jay directly.
2. The app is **for everyone**, for use with **their** Muse — not a crew-only tool.
3. **One app, one AI** — corrected by Jay after Relay first described a multi-assistant vault. That description is superseded.
4. The memory lives **on the user's app / computer / phone**.
5. The **agent and the small model are both in it**, and they arrive knowing what to do — the know-how ships inside.
6. The small model is **in it off the bat**. Relay's "optional extra, later" framing was put to Jay and he said no — the model is in from the start. Nobody has to download or install a model separately; it arrives with the app.
7. The app follows **the memory rules already adopted** (Part 3).
8. **The Muse connects to the app**, and **the model sees the chat** so it can pull memories back **when the Muse gets flaky**. Jay's summary of the whole product: *"the muse has a memory assistant."*
9. **Plans first.** Draw up the detailed plans and keep them in our records. No build ordered yet.
10. **Connection kinds settled** (later the same night): users connect by **sign-in or by API key / MCP connection, their choice** — sign-in is Jay's own preference (faster, easier); the key/MCP route exists for people who feel it is more secure. Full text in Section 5. Scope confirmed the same night: **Muse only, for now** — no other AIs.
11. **Retrieval by meaning is in, settled** (later the same night, on Jay's question of whether it is needed to accurately retrieve the right info): the RAG technique is a requirement, because the rescue depends on finding a memory from differently-worded conversation. Jay's standard for it: "we gotta make sure this is bang on." The knowledge-RAG package is a candidate supplier only. Retrieval questions measure the machinery internally (Section 10.7).
12. **Platform settled: phone app** (2026-12-08). The app is a phone app, not a computer program; the store and the small model live and run on the user's phone. Jay's reason, in substance: his own computer cannot take running any model — and the app must not demand a computer that can. This supersedes decision 4's "computer or phone" wording. It also hardens the model-size constraint: the embedded model must be sized for an ordinary phone running it in the background (the 1–2B class or smaller), not for a desktop.
13. **Recall-delay fix settled** (2026-12-08): the rescue path must not depend on waking/loading the heavier phone model. A tiny meaning-matcher stays ready for retrieval, the watcher pre-stages likely memories before they are needed, and filing/extraction may be asynchronous. Jay's own setup may split the work — phone runs the model, his computer runs the agent and holds the memory files, Tailscale is the road — but recall still has to feel immediate.

## 9. Open questions for Jay (when he's ready — none of these block the plan)

- A name for it. "Memory Assistant" is the working description, not a chosen product name.
- Where the connector lives when stage 4 comes.
- Whether the crew's own Muses use it first as the proving ground before the outside test, the way the crew proves other things.

---

## 10. Technical specification layer

*Added 2026-12-08 at Jay's direction: the plain-words sections above are the human-readable record; this section is written in precise technical language for the implementing agent and the embedded small model. Where this section and the plain-words sections appear to conflict, this section governs implementation and the plain-words sections govern intent.*

### 10.1 Memory entry schema

**Storage form (normative):** the store is a user-visible folder on the user's device containing one plain-text (Markdown) file per memory record, human-readable and editable without the app. The files are the source of truth. The vector index and any database are derived caches, rebuildable from the files at any time; loss or corruption of the cache must never lose a memory. The app must not store memory content exclusively in a proprietary or app-internal format.

Each stored memory is a record with, at minimum:

- `id` — unique identifier, immutable.
- `content` — the memory text, stored verbatim; no lossy rewrite of the source text.
- `kind` — enumerated: `fact | decision | correction | inference`. `inference` is the machine-readable form of "guess": it must never be promoted to `fact` silently; promotion requires an explicit verification event.
- `created_at` — timestamp of first storage.
- `supersedes` / `superseded_by` — links forming the replacement chain. A superseded record is retained for audit but excluded from default retrieval results.
- `verified` — boolean, plus `verification_source` where verified. Unverified records are returned with the flag intact; consumers must not strip it.
- `tags` — free labels for filtering, in addition to semantic search.
- `embedding` — dense vector representation of `content`, generated at write time by the embedded model (see 10.4).

### 10.2 Retrieval (RAG pipeline)

Retrieval is hybrid and gated:

1. **Dense retrieval:** embed the query with the same embedding model used at write time; rank stored vectors by cosine similarity; take top-k candidates.
2. **Sparse retrieval:** BM25 keyword ranking over `content` and `tags`, in parallel.
3. **Fusion and filtering:** merge both rankings; apply hard metadata filters — superseded records excluded unless explicitly requested; `kind` and `verified` filters honoured when the caller sets them.
4. **Confidence gate:** if the best candidate's similarity falls below a configured threshold, return an explicit **no-confident-match** result. Returning a low-confidence near-match as if it were the memory is a defect class of its own ("close-but-wrong retrieval") and is the primary failure this product exists to avoid.
5. **Presentation:** returned records carry their `kind`, `created_at`, and `verified` state to the caller. The caller (the connected Muse) is responsible for representing flagged or unverified material as such.

### 10.3 Write path

1. **Extraction:** the embedded model extracts candidate facts, decisions, and corrections from conversation turns; each candidate is typed (`kind`) at extraction.
2. **Pre-insert dedup check:** before inserting, run retrieval (10.2) for the candidate. If a live record covers the same fact, the write becomes an update or a supersession, never a second live copy.
3. **Supersession:** a correction creates a new record whose `supersedes` points at the record it replaces; the replaced record's `superseded_by` is set in the same operation.
4. **Verification read-back:** after every write, the record is re-read from the store and compared against the intended write. A write is not reported complete until read-back matches.

### 10.4 Embedded small model — assigned functions

- Embedding generation for writes and queries (10.1, 10.2).
- Extraction and typing of candidate memories from conversation text (10.3.1).
- Summarization of long source material into candidate entries, with the source text retained or referenced — summaries supplement, never replace, source records.
- Query reformulation for retrieval: expanding a conversational query into retrieval terms.
- The model does not perform final relevance judgment on gated results (10.2.4) and does not promote `inference` records (10.1).

### 10.5 Connection interface

- **Option A — sign-in:** OAuth 2.0 authorization flow; the user authenticates and approves the connection; tokens are held by the client side and are revocable by the user.
- **Option B — API key / MCP:** the app issues a per-user API key; the user's Muse connects either by presenting that key to the app's API or through an MCP server endpoint the app exposes. Keys are scoped to the single user's store, are shown to the user once at issue, and are revocable and re-issuable from inside the app.
- Both options expose the same operations: `store`, `search` (hybrid, 10.2), `get`, `supersede`, `delete`. One store serves exactly one connected Muse per user.

### 10.6 Watch and rescue (runtime behaviour)

- The embedded model processes the conversation stream visible through the connection (10.5), on-device.
- **Trigger conditions for intervention:** (a) the connected Muse asserts content that contradicts a live stored record; (b) the connected Muse states it does not know or cannot recall information that a live stored record covers; (c) retrieval confidence (10.2.4) for the current topic is high and the topic matches a live record the Muse has not used.
- **Intervention:** supply the matching record(s), with flags intact, to the connected Muse as context. Intervention is additive context supply; the assistant never edits the Muse's output and never speaks for it.
- **Latency requirement:** intervention must not require cold-starting the embedded language model. Retrieval uses the resident tiny embedding path and/or pre-staged candidate records; extraction and filing may complete asynchronously after the turn.
- All processing in this section is local to the user's device. No conversation content leaves the device as part of watch behaviour.

### 10.7 Accuracy requirements and measurement

- Headline metric: **wrong-memory rate** — interventions or answers that relied on a record that was superseded, unverified-but-presented-as-verified, or a close-but-wrong retrieval. Target: zero; any occurrence is a build-blocking defect.
- Retrieval quality is measured with a retrieval question set: questions phrased differently from the stored records' wording, run against the machinery as an internal accuracy measurement (this measures the machinery, not the product's worth; the product-level proof method is undecided).
- Thresholds (10.2.4) and top-k are configuration, tuned against that question set at build time — not guessed in advance of measurement.
