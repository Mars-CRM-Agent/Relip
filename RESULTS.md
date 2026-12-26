# Lip-sync evaluation · 26 December 2026

[English](README.md) · [简体中文](README.zh-CN.md) · [30 observations](clips.csv)

## Mandarin → English

We compared the same 15 translated sentences from the OpenSkydive for Windows talk (© 2026 MarsDataAI, evaluation footage). Each system used the same source timeline and English speech. We scored 10 matched windows per system. Two adjacent windows (c01 and c02) split one longer LatentSync render. Relip used the same underlying render. MuseTalk processed the windows separately. This retrospective comparison measures the stored outputs, including encoding differences.

| Metric | Relip | LatentSync | MuseTalk |
| --- | --- | --- | --- |
| LSE-C ↑ | 7.46 [6.77, 8.67] | 7.99 [7.46, 9.19] | 4.99 [4.37, 5.74] |
| LSE-D ↓ | 6.84 [6.14, 6.99] | 6.37 [5.72, 6.51] | 8.90 [8.36, 9.61] |
| Mouth detail ratio | 0.385 [0.340, 0.416] | 0.330 [0.300, 0.388] | 0.312 [0.272, 0.330] |
| Off-face edge error ↓ | 1.80 [1.78, 1.91] | 1.63 [1.61, 1.74] | 1.89 [1.82, 1.97] |
| First QA pass | 90% [60, 98] | 0% [0, 28] | 0% [0, 28] |

- **Sync.** We used SyncNet on matching face tracks and the target speech. LSE-D is the smallest mean audio–video feature distance over temporal shifts. LSE-C is the median distance minus that minimum. A strong match can occur at a nonzero offset.
- **Detail.** We compare grayscale Laplacian variance in corresponding mouth crops, then take the median output/source ratio over usable frames. One means similar high-frequency energy. Noise and encoding can raise this score. In a separate control on the same ten clips, re-encoding the LatentSync output alone changed its median from 0.330 to 0.411. Keep this in mind when interpreting the difference.
- **Preservation.** Mean absolute grayscale difference from source (0–255) in the outer 64 pixels on each side of the 768-pixel frame. This samples background and clothing, not the whole non-face region. We matched frame indices up to the shortest output, covering 1,683 source frames.
- **Uncertainty.** Continuous values are unweighted clip medians with distribution-free intervals (second through ninth sorted values, nominal 97.85% coverage under independence). Proportions use 95% Wilson intervals in percent. Adjacent windows share a speaker and can be correlated. These are descriptive within-talk intervals.
- **First QA pass.** We counted only an explicit pass on the first recorded check of each stored output. Original generation attempts are unknown. Relip's own checker measures sync, motion and appearance and informs selection. It is not an independent judge.

### What failed

All 30 outputs existed. Relip c07 was uncertain during silence. LatentSync failed c01–c06 on mouth color and was uncertain on c00 and c07–c09. MuseTalk failed c00–c09 with local brightness and color changes. Failed and uncertain clips remain in every median.

### Blind review

One AI judge (OpenAI Codex) compared lip contours and tooth detail in four silent grayscale crops per clip at the midpoints of four equal time bins. We hid names, shuffled rows independently per clip and recorded preferences before decoding. The judge had seen aggregate evaluation data. Shared visual traits may reveal related systems.

Relip and LatentSync tied for first on nine clips. MuseTalk alone led on c05. Including ties, top shares were 9/10, 9/10 and 1/10 (95% Wilson intervals 60–98%, 60–98%, 2–40%). This round measures appearance only. There were no human votes.

## English → 15 languages

[Per-language data](wef.csv) cover one difficult head turn per language in the [WEF excerpt](README.md), from 18.20 to 24.24 seconds. Language codes are ISO 639-1. This diagnostic uses two archived Relip versions of the same shot, separate from the montage. The initial clips (samples) all failed on the turn. In the revised clips (fix), Spanish, Japanese and Portuguese failed and the other twelve were uncertain. Each cell has one observation, so we report no language-level interval or cross-model ranking.

## Processing time · 27 December 2026

One NVIDIA GeForce RTX 5090, the same 7.64 s clip (c00) and English audio, one cold run and one warm run per system. Times are **seconds per video minute**, normalized from this short clip. Cold includes process and model start-up. Warm repeats the input in the same model process. We exclude waiting time, translation, speech synthesis, transfers and quality review.

| System | Cold | Warm | Observed seconds (cold / warm) |
| --- | ---: | ---: | ---: |
| Relip | 853 | 544 | 108.63 / 69.30 |
| LatentSync 1.6 | 754 | 427 | 96.05 / 54.43 |
| MuseTalk 1.5 | 1179 | 218 | 150.15 / 27.82 |

Relip times sum the shared LatentSync render and separately timed finishing work on the same machine. The finishing step starts fresh for each clip and uses a platform-specific encoder. API latency includes additional work. MuseTalk had the shortest warm time and the longest cold time. One sample per condition gives no timing interval. A continuous minute may take a different amount of time. Timed renders do not replace any quality samples.

## Credits

| System | Source and version | Defaults | License reference |
| --- | --- | --- | --- |
| Relip | MarsDataAI product sample, 2026-12-26, based on LatentSync 1.6 | Product processing | Proprietary service |
| LatentSync | [ByteDance 1.6](https://github.com/bytedance/LatentSync/tree/a229c3948406bc2cf6eaf4873e662e70c6a04746) | Official inference example, archived run | Apache-2.0 code · [OpenRAIL++ weights](https://huggingface.co/ByteDance/LatentSync-1.6) |
| MuseTalk | [Tencent Music 1.5](https://github.com/TMElyralab/MuseTalk) | Quality archive unverified against defaults. Timing uses the official normal mode. | MIT code · [model card](https://huggingface.co/TMElyralab/MuseTalk) |
| MiniMax H3 | [MiniMax H3](https://huggingface.co/MiniMaxAI/MiniMax-H3) | Separate guided test | MiniMax H3 Community License |

MiniMax H3 produced a video in a separate five-second test. It failed quality review for timing, jaw drift and color. It generated motion from a still, so the test is unpaired and unscored.

Thanks to J. S. Chung and A. Zisserman for [SyncNet, *Out of time: automated lip sync in the wild*](https://www.robots.ox.ac.uk/~vgg/software/lipsync/), [InsightFace](https://github.com/deepinsight/insightface) for face analysis, [IndexTTS-2.5](https://huggingface.co/IndexTeam/IndexTTS-2.5), [Gemini TTS](https://ai.google.dev/gemini-api/docs/speech-generation) and [Seed-VC](https://github.com/Plachtaa/seed-vc) for speech tools. Each project retains its own terms. [WEF attribution and modifications](README.md).
