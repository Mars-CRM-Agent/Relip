# Relip

Relip dubs speech and adapts lip movements to the new language. [简体中文](README.zh-CN.md)

**[Watch 15 languages with sound ↗](https://storage.googleapis.com/mars-crm-public-media/relip-media/demo-20261221/relip-musk-wef-multilang-043c24d7.mp4)** · [API private beta · Request access](mailto:hello@relip.ai?subject=Relip%20API%20beta)

[![English vs. Turkish and Vietnamese in a silent preview](media/wef.gif)](https://storage.googleapis.com/mars-crm-public-media/relip-media/demo-20261221/relip-musk-wef-multilang-043c24d7.mp4)

© World Economic Forum · [Conversation with Elon Musk, 2026](https://commons.wikimedia.org/wiki/File:Conversation_with_Elon_Musk_-_World_Economic_Forum_Annual_Meeting_2026.webm) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Relip cropped, translated, dubbed and lip-synced this excerpt. **AI-generated translations. These are not Musk’s own words. No endorsement implied.**

## Lip sync on the same English dub

One 67.32 s Mandarin talk from MarsDataAI, 15 sentences, 10 paired clips. The video above is a separate showcase.

| System | C↑ | D↓ | Lip detail | Edge Δ |
| --- | ---: | ---: | ---: | ---: |
| Relip | 7.46 | 6.84 | 0.385 | 1.80 |
| LatentSync 1.6 | 7.99 | 6.37 | 0.330 | 1.63 |
| MuseTalk 1.5 | 4.99 | 8.90 | 0.312 | 1.89 |

C and D are LSE-C and LSE-D. Lip detail is relative to the original (1). Edge Δ is grayscale change (0–255, lower is better).

LatentSync led on both sync metrics and changed the picture least at the edges. Relip’s lip detail ratio was closer to 1. Re-encoding alone raised this ratio, so it cannot tell us which result looks sharper.

[Methods, intervals and failures](RESULTS.md) · [Clip data](clips.csv) · [15-language stress test](wef.csv)

## Where it struggles

Fast head turns can leave an obvious seam. Teeth can look soft, and a good sync score can hide a nearly still mouth. One speaker cannot represent a language. For private beta access, email [hello@relip.ai](mailto:hello@relip.ai?subject=Relip%20API%20beta) with your source and target languages.

Relip builds on open-source models, including LatentSync. [Model credits and licenses](RESULTS.md#credits)
