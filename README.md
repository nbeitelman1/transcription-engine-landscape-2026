# Transcription Engine Landscape 2026

A December 2026 survey of the open-weight speech stack — what actually beats a WhisperX + whisper-large-v3 baseline, component by component, and what only looks like it does.

> Baseline surveyed against: WhisperX with whisper-large-v3 ASR, pyannote community-1 diarization, wav2vec2 forced alignment, and SpeechBrain ECAPA-TDNN speaker embeddings, on a single 24 GB GPU. Quality floor: large-v3. The turbo variant was ruled out — a quality regression is not a speed upgrade.

## What was surveyed

Seven areas, each with a comparison table (candidate, what it improves, evidence/benchmark, cost/effort, verdict: adopt-test / watch / skip):

1. **ASR models** — NVIDIA Parakeet and Canary, Qwen3-ASR, Cohere Transcribe, IBM Granite Speech, Nemotron-3.5-Transcribe, Distil-Whisper, CrisperWhisper, Reverb, Moonshine, Kyutai, plus commercial systems as reference points only
2. **Diarization, especially overlapping speech** — pyannote community-1 and its paid precision tiers, NVIDIA Nemotron-3 Diarization, DiariZen, Sortformer, NeMo MSDD, Multitalker-Parakeet, and separation / target-speaker front-ends
3. **Speaker embeddings** — ECAPA-TDNN vs. WeSpeaker ResNet, ERes2NetV2, ReDimNet, TitaNet
4. **Alignment / word timestamps** — wav2vec2 vs. Qwen3-ForcedAligner, MMS, Montreal Forced Aligner, Nyra, NeMo Forced Aligner, stable-ts
5. **Audio preprocessing** — DeepFilterNet, MossFormer2, RNNoise, and whether enhancement helps ASR at all
6. **Packaged projects** — WhisperX, NeMo Speech, faster-whisper, whisper.cpp / transcribe.cpp, parakeet-rs, and the GUI front-ends
7. **Evaluation tooling** — jiwer, pyannote.metrics, MeetEval / cpWER, FA-Bench, and public gold corpora for a local regression set

## Axes of comparison

- **Accuracy on the target domain** — English meetings and conversational speech (AMI, Earnings-21/22, Rev16, DIHARD III, VoxConverse), not just a leaderboard average
- **Protocol honesty** — leaderboard version, scoring collar, overlap scoring, and reference type are stated wherever they change the number; numbers from different harnesses are never compared directly
- **Fit on one GPU** — model size, VRAM, streaming vs. offline, and whether it actually fits a 24 GB card
- **Licence** — including the non-commercial traps (DiariZen weights, MMS aligner) that look open until you read the card
- **Integration effort** — NeMo, Transformers, CTranslate2 / faster-whisper, ONNX, or a research repo with no package

## Headline conclusions

1. **The baseline is beaten in every component, but not by one replacement stack.** The wins are component swaps: Parakeet-TDT-0.6B-v3 / Canary-Qwen-2.5B for ASR (AMI WER 15.95% → ~11.4% / ~10.2% in published figures), Nemotron-3 Diarization for diarization, Qwen3-ForcedAligner for timestamps, ReDimNet / WeSpeaker ResNet293 for voiceprints.
2. **Overlap is a structural problem, not a diarization problem.** pyannote detects overlapped speech, but single-label word assignment collapses it to one speaker. Recovering both speakers' words requires a multi-talker ASR path (Multitalker-Parakeet, or a speaker-attributed model) — no diarizer upgrade alone fixes it.
3. **Do not put a denoiser in front of the ASR.** Every pooled 2025–26 study found enhancement worsens Whisper/Parakeet WER on average, despite large perceptual-quality gains. Enhancement is for human listening copies, gated per recording.
4. **The best headline model does not fit the hardware.** Nemotron-3.5-Transcribe reports the best open WER and native speaker-attributed overlap transcription — at ~34B parameters, it does not fit a 24 GB GPU except in heavily quantised builds with unverified quality loss. Verdict: watch, not adopt.

The report closes with a prioritized **Top 5 upgrades worth testing first**, the open questions that could not be verified, and full sources.

## Files

- [`REPORT.md`](REPORT.md) — the full survey: per-area tables, benchmarks with protocols, verdicts, Top 5, and sources
- [`KEY-NUMBERS.md`](KEY-NUMBERS.md) — the condensed benchmark sheet behind the report (leaderboard versions kept separate, on purpose)

## A note on the numbers

The Hugging Face Open ASR Leaderboard changed its method on 2 Nov 2026 (LibriSpeech left the default average; the average is now 9 sets). Figures from before and after that change are labelled separately throughout and must not be compared. Several late-2026 models are flagged vendor-reported and not yet independently reproduced — the report says which ones, every time.

## License

MIT — see [`LICENSE`](LICENSE). Survey text © 2026–2027 Nathan Beitelman. Model names, benchmarks, and licences belong to their respective projects.
