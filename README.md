# Dictate Keyboard — Issue #488 Evidence and Root-Cause Analysis

Engineering evidence repository for **[DevEmperor/DictateKeyboard issue #488](https://github.com/DevEmperor/DictateKeyboard/issues/488)** — *"gemini-3.5-transcribe-live: dictations with pauses repeat earlier text since 2026-11-18 (cumulative duplicates, every app)"*.

This repository holds the two on-device captures referenced in the report and the analysis that led to the accepted fix. It is an **evidence and analysis** contribution, not the application source. The application is authored and maintained by [DevEmperor](https://github.com/DevEmperor).

---

## 1. Summary

On the Gemini live real-time model `gemini-3.5-transcribe-live`, a dictation that runs longer than a few seconds **and contains natural pauses** returned earlier text repeated:

```
...first passage...                              (x4)
...first passage + second passage...             (x3)
...first passage + second passage + third...     (x2)
...everything once...                            (x1)
```

Each repetition is *longer* than the one before it, which is the signature of a stream that re-sends accumulated text — not of a fixed block being inserted twice. Short, single-sentence dictations stayed clean.

## 2. Environment

| Field | Value |
| --- | --- |
| App | Dictate 6.4.0 (142), self-built from `main` @ `7f0dd8b` |
| Device | HONOR phone (MagicOS), Samsung Keyboard, floating button |
| Provider / real-time model | Google Gemini / `gemini-3.5-transcribe-live` |
| Real-time transcription | "Show the text while I speak" |
| Long-form mode | Off |
| Rewording | Groq `openai/gpt-oss-120b` (not used in these captures) |

## 3. Evidence

Both captures are **one dictation, stopped once**, into Google Keep, with identical settings.

**06:47 — the passage repeats three times, each longer than the previous:**

![06:47, three repetitions](keep-0647-three-repeats.jpg)

**07:36 — after a phone restart, first passage four times, then three, then two, then once:**

![07:36, four repetitions of the first passage](keep-0736-four-repeats.jpg)

The growth pattern rules out a duplicate insertion by the target field: one insert produces one equal block, whereas here every later segment contains all earlier segments.

## 4. Root cause

The application appended each `inputTranscription` chunk to its buffer. That was correct when each turn carried only that turn's words (measured 2026-09-14, issue #372). On **17 November 2026** Google enabled voice editing for `gemini-3.5-transcribe-live`; in `SMART` mode every `inputTranscription` now carries the **whole cleaned-up transcript of the session so far**, because a later turn may rewrite or delete earlier wording. Appending that cumulative text produces exactly `A`, `A + B`, `A + B + C`.

A prefix guard is not safe as a fix: earlier words can come back *edited*, so the correct behaviour is to **replace** the held transcript with each settled chunk (and clear it when a chunk carries no text, which is what "delete everything" sends).

## 5. Resolution

Maintainer confirmed the analysis and fixed it upstream in commit `d09a6739` on `main` — each settled transcription now replaces the held text. Rebuilt dictations with pauses now come out once, with the live preview both shown and hidden.

## 6. Contribution

- **Role:** independent bug analysis, reproduction, and evidence capture.
- **Scope:** screenshots, environment matrix, ruled-out hypotheses, and the stream-vs-app argument that identified the cumulative-chunk behaviour.
- **Not claimed:** the Dictate application itself was not written by this contributor.

## 7. References

- Issue: <https://github.com/DevEmperor/DictateKeyboard/issues/488>
- Upstream fix: `d09a6739` on `DevEmperor/DictateKeyboard` `main`
- Related prior measurements: issues #357, #372, #460
