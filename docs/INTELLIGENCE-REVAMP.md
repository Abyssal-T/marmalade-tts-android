# Intelligent speech direction — Android revamp

## Goal

Make Marmalade understand the passage it is about to speak and direct a natural performance, while keeping the existing speech engines responsible for vocal synthesis.

This is an additive fork. Preserve the Android TTS service, accessibility behavior, reader, voice/alias routing, offline engine downloads, and current synthesis engines. Do not replace working functionality merely to introduce intelligence.

## Product constraints

- Android-first; primary validation device: Samsung Galaxy S23 Ultra (SM-S918U).
- Free and local-first. No required account, subscription, API key, or cloud request.
- Existing voices and engines remain selectable. Intelligence must be optional and degrade gracefully.
- One selected narrator voice remains one narrator identity. Emotion and delivery are performance controls, not speaker identities.
- Do not clone a voice or add cloud voice services as part of this work.
- Long books must be processed incrementally; never require loading an entire book or conversation into an LLM prompt.
- Preserve exact source text for highlighting and navigation. Analysis annotations must not rewrite the reader's text.

## Audit: current baseline

The current Android pipeline already has substantial deterministic preprocessing:

- `Preprocessor.prepare` normalizes text for a selected engine and voice.
- `PreprocessingRules` handles markup, numbers, dates, abbreviations, URLs, and other pronunciation cleanup.
- `EmojiProsody` recognizes a small fixed set of emotion emojis.
- `ProsodyApplier` applies fixed per-emotion audio changes after synthesis.
- `TextChunker` / engine chunk modes split speech for synthesis and streaming.

The gap is not a lack of more regex rules. The current emotion path has no real passage-level understanding: it cannot reliably infer intent, distinguish narration from dialogue or internal thought, resolve who is speaking, track emotional changes, or use preceding context. Its fixed DSP presets also alter pitch and duration together through resampling, which can sound artificial.

## Target architecture

### 1. Context window manager

Maintain a bounded rolling context per reading session:
- Current paragraph and neighboring paragraphs.
- Recent speaker and character references when confidently resolved.
- Recent scene/emotional state with confidence and provenance.
- A small book-level glossary for names, places, and pronunciation.

Context is reset on a new book/session and can be rebuilt from nearby source text after seeking. It must be bounded by tokens/characters and never grow with book length.

### 2. Speech understanding

A local model should analyze paragraph-sized windows and return structured annotations, not generated replacement prose:
- segment kind: narration, spoken dialogue, internal thought, quoted text, sound/exclamation, or uncertain;
- likely speaker / addressee when evidence supports it;
- emotion and confidence;
- delivery: calm, urgent, hesitant, restrained, excited, whisper-like, raised voice, etc.;
- emphasis spans and pause hints;
- pronunciation candidates for names and uncommon terms.

The model must be allowed to say “unknown” or “neutral”. Never invent a speaker or emotion to fill a field.

### 3. Performance planner

Convert annotations into engine-neutral speech directives. Smooth changes across adjacent segments so a narrator does not jump abruptly between settings. Keep emotion, loudness, pitch, rate, and pause controls separate. Prefer native engine controls where available; use high-quality time-stretch/pitch processing only as a fallback. Do not use crude distortion as a substitute for anger or excitement.

### 4. Synthesis adapter

Pass the original text plus supported controls to the selected engine. If an engine cannot express a directive, preserve the text and use the closest safe fallback. The same selected voice identity must persist across all segments.

### 5. Evaluation and user control

Provide a simple intelligence setting (Off / Balanced / More expressive), a way to inspect or correct pronunciation, and a per-paragraph “why this delivery?” debug view for development. Store user corrections locally. Do not expose a complex manual speaker/emotion editor as a prerequisite to one-tap reading.

## Local model strategy

Do not choose a model based on benchmark claims alone. First inventory Android-compatible runtimes already in the dependency graph and measure:
- model download size and peak resident memory;
- cold start and paragraph analysis latency;
- sustained battery/thermal behavior;
- structured-output validity;
- quality on fiction dialogue, narration, internal thoughts, sarcasm, and ambiguous attribution.

Evaluate a compact quantized instruction model that can run through an Android-supported local runtime (for example, an ONNX Runtime-compatible export where licensing and operator support permit). Keep the model optional and downloadable, not bundled into the base APK. If no model fits the device reliably, ship the deterministic fallback rather than silently sending text to a server.

## Implementation sequence

1. **Baseline and safeguards:** build the untouched fork; record current app version, dependencies, tests, engine interfaces, and CI workflow.
2. **Engine-neutral annotation types:** add immutable segment/directive/context types and unit tests. No synthesis behavior changes in this step.
3. **Deterministic fallback:** infer only high-confidence structural cues and punctuation-based pauses. Unknown stays neutral.
4. **Local model runtime spike:** benchmark candidate models on the S23 Ultra before selecting one.
5. **Context pipeline:** bounded paragraph windows, rolling context, caching, seek recovery, and incremental processing.
6. **Performance mapping:** map directives to supported engine controls; improve pitch/time processing independently.
7. **Reader integration:** retain source offsets for highlighting, add optional diagnostics, and keep analysis asynchronous.
8. **Regression and release:** JVM tests, Android build, APK artifact, and install/reader/TalkBack checks.

## Non-goals

- No mandatory cloud AI or paid APIs.
- No speaker cloning or voice identity changes.
- No forced multi-character casting.
- No rewriting or summarizing book text.
- No whole-book prompt or unbounded in-memory context.
- No removal of Marmalade's accessibility/system-TTS functionality.

## Acceptance criteria

- With intelligence disabled, current speech behavior remains unchanged.
- With intelligence enabled, analysis never blocks the UI or causes lost/duplicated text.
- Unknown speaker/emotion results remain unknown/neutral.
- Context memory stays bounded on very long books and recovers after seeking.
- The same voice identity is used throughout a passage.
- All core reading and synthesis paths continue to work offline.
- Tests cover ambiguous dialogue, nested quotes, internal thought, sarcasm cues, scene changes, and low-confidence cases.
