# Relip

Relip 为视频配音，让口型跟随新语言的发音。[English](README.md)

**[看带声音的 15 种语言对比 ↗](https://storage.googleapis.com/mars-crm-public-media/relip-media/demo-20261221/relip-musk-wef-multilang-043c24d7.mp4)** · [API 内测，联系获取](mailto:hello@relip.ai?subject=Relip%20API%20beta)

[![英语原片与土耳其语、越南语配音的无声预览](media/wef.gif)](https://storage.googleapis.com/mars-crm-public-media/relip-media/demo-20261221/relip-musk-wef-multilang-043c24d7.mp4)

© 世界经济论坛（WEF）· [2026 年与埃隆·马斯克的对话](https://commons.wikimedia.org/wiki/File:Conversation_with_Elon_Musk_-_World_Economic_Forum_Annual_Meeting_2026.webm) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。Relip 对片段做了裁切、翻译、配音和口型修改。**译制内容由 AI 生成，非马斯克本人发言，不代表本人背书。**

## 同一段英语配音的口型表现

MarsDataAI 自有普通话演讲长 67.32 秒，共 15 句，按 10 个片段配对比较。上方多语演示单独展示。

| 系统 | C↑ | D↓ | 嘴部细节 | 边缘变化 |
| --- | ---: | ---: | ---: | ---: |
| Relip | 7.46 | 6.84 | 0.385 | 1.80 |
| LatentSync 1.6 | 7.99 | 6.37 | 0.330 | 1.63 |
| MuseTalk 1.5 | 4.99 | 8.90 | 0.312 | 1.89 |

C 和 D 分别指 LSE-C 和 LSE-D。嘴部细节比值为 1 时与原片相当，画面边缘变化按 0–255 灰度差计算，越小越好。

LatentSync 两项同步分最好，画面边缘变化也最小。Relip 的嘴部细节比值更接近 1。仅重新编码也会提高这个比值，因此不能据此断言肉眼看起来更清晰。

[方法、区间和失败片段](RESULTS.md) · [逐段数据](clips.csv) · [15 种语言侧脸测试](wef.csv)

## 已知不足

快速转头时可能出现接缝，牙齿细节容易变糊。即使同步分高，局部也可能几乎不动嘴。单人样本无法代表整种语言。API 正在内测，请发邮件至 [hello@relip.ai](mailto:hello@relip.ai?subject=Relip%20API%20beta)，注明原语言和目标语言。

Relip 基于 LatentSync 等开源模型搭建。[模型致谢与许可](RESULTS.md#credits)
