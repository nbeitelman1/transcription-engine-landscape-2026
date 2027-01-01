Key numbers collected 2026-12-15/16 EST (read 2026-12-16)
- Open ASR Leaderboard changed method 2026-11-02: LibriSpeech left default avg, now 9 sets. NEVER compare across versions.
  Old 8-set (paper Dec 2025): large-v3 7.44%, turbo 7.83%, Parakeet v2 6.05%, v3 6.32-6.34%, Canary-Qwen 5.63%, Granite 3.3-8B 5.74%, Distil v3.5 7.21%, CrisperWhisper 6.67%
  New 9-set (26 Nov 2026 v1.17.0): large-v3 8.24%, turbo 8.75%, Parakeet v2 6.93%, v3 7.04%, Canary-Qwen 6.92%, Qwen3-1.7B ~6.15%, Granite 5.0 2B 6.68%, Cohere 03-2026 6.72%
  Dec 7 2026 Cohere Transcribe 2: card claims 4.97% (2B) / 5.77% Nano on 9 sets - vendor, days old
  Nemotron 3.5 Transcribe report Oct 28 2026: 4.71% mean on 9 public sets (its protocol), AMI 7.81, Earnings22 5.29 - vendor
- AMI ASR: large-v3 15.95 (old card), Parakeet v3 11.39, v2 ~11.16, Canary-Qwen 10.18-10.19, Qwen3-1.7B 10.56, Granite 4.1-2B 8.09, Nemotron 3.5 7.81
- pyannote DER no collar overlap scored Sep 2025: community-1 AMI-IHM 17.0, AMI-SDM 19.9, DIHARD3 20.2, VoxConverse 11.2, CALLHOME 26.7; precision-2 12.9/15.6/14.7/8.5/16.6; precision-3 Sep 17 2026 avg 14.35 vs 16.02 precision-2 (vendor)
- Nemotron 3 Diarization (arXiv 2611.12246, Nov 2026): 8 spk, 99M, DER offline-ish 30.4s: DIHARD3 12.73, CALLHOME 9.10, AMI-MHM 9.25*, AMI-SDM 11.14*, NSF1 6.77 - *forced-alignment refs, NOT comparable to pyannote segment refs. Beats DiariZen 14.5/14.68/15.56/13.9 on same protocol in paper.
- DiariZen v2 no collar: AMI-SDM 13.9, DIHARD3 14.5, VoxConverse 9.1, AliMeeting far 10.8, NOTSOFAR-1 16.7; weights CC-BY-NC-4.0; independent ICML26 workshop: DiariZen 13.3% avg vs pyannoteAI 11.2%
- Sortformer v2: cap 4 spk, DIHARD3 <=4 13.24-14.63, >=5 42.56; CALLHOME-2 6.27-6.57
- Embeddings VoxCeleb1-O EER: ECAPA ~0.69-0.73, Wespeaker ResNet34 ~0.72, ResNet293 ~0.45, TitaNet-L 0.66-0.68, ERes2NetV2 0.61, ReDimNet-B6 0.29-0.40, CAM++ 0.73
- Alignment Buckeye MAE: Nyra forced aligner 19.9ms, MFA ~25ms, Qwen3-FA 39.5, CrisperWhisper2 38.7, MMS-FA 53.0, WhisperX 80.9, NeMo-FA 72.6 (FA-Bench Oct 2026); other studies give WhisperX 34-46ms - protocol-dependent, report range. WhisperX collapses in noise: 468ms at 0dB MUSAN vs MMS 67ms.
- Enhancement: pooled tests show NO enhancer beats raw for Whisper/Parakeet WER; DeepFilterNet ~+20% WER w/ Whisper, MetricGAN+ worse in 40/40 configs +1.1 to +46.6 abs semWER. PESQ gains (DFN3 3.17 vs RNNoise 2.33) do NOT predict WER.
