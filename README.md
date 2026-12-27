---
pretty_name: Speech to text, Pa-Auk Sayadaw (Burmese)
license: mit
language:
- my
tags:
- buddhism
- benchmark
- speech
size_categories:
- n<1K
configs:
- config_name: default
  data_files:
  - split: test
    path: data/v1/test.jsonl
---

# Speech to text, Pa-Auk Sayadaw (Burmese) benchmark

**Version:** 0.1.0 · **Maturity:** Example · **Task:** speech-to-text · **Scorer:** `scorer/score.py` 0.2.0

This benchmark measures how well a model writes down the Burmese speech of one teacher, Pa-Auk Sayadaw.
It is **not ready to use**: 150 candidate clips are cut, but nobody has listened to them and nothing is transcribed.

## Data

- `review/sources.jsonl`: 20 candidate videos (19.5 hours), 1 with human-made Burmese subtitles.
- `review/clips.jsonl`: 150 candidate clips of 16 to 24 seconds (50 minutes) from 19 videos.
- `data/v1/test.jsonl`: one item per checked clip. Empty for now.
- `audio/`: the clips, 16 kHz mono FLAC. `python3 scripts/get_audio.py` can rebuild a missing clip from YouTube.

## Coverage target

About 150 kept clips of 16 to 24 seconds (50 minutes), from at least 12 videos.
Include formal teachings and questions and answers, older and newer recordings, and good and poor audio.

## How the clips are picked

By script, from the first 20 minutes of each video: cut at pauses, skipping the first minute, and kept only where Whisper detects Burmese and the voice matches the one heard in the most videos of this set.
The script can be wrong. Check that every kept clip really is Pa-Auk Sayadaw, speaking Burmese.

## Sources

Found by searching YouTube on 23 December 2026 and filtering titles and channel names by script.
Nobody has watched them yet, so some may contain another speaker, chanting, a translation or another language.
The videos belong to their publishers and do not state an open license. See [License and credit](#license-and-credit) before you reuse the audio.

| Video | Channel | Title | Minutes | Subtitles |
|---|---|---|---|---|
| [b-3MdefYNpA](https://www.youtube.com/watch?v=b-3MdefYNpA) | Dhamma Talk | ဖားအောက်တောရဆရာတော် အမေးအဖြေ / Pa Auk Sayadaw / Dharma Talk / Dhamma Talk / Tayar Taw Myan | 12 |  |
| [IrTmB-bRwVc](https://www.youtube.com/watch?v=IrTmB-bRwVc) | Noble Path | သီလ သမာဓိ ပညာဆိုင်ရာ အမေးအဖြေများ (၁ ) ဖားအောက်တောရဆရာတော် Questions & Answers Q&A   Pa Au | 116 |  |
| [bTnoNBxpJJY](https://www.youtube.com/watch?v=bTnoNBxpJJY) | Noble Path | ဖားအောက်ဆရာတော်ကြီး Pa Auk Sayadaw ၁၀-၀၄-၂၀၁၄ ခုနှစ် မဟာဂန္ဓာရုံ အမေးအဖြေ အပိုင်း   ၄ | 27 |  |
| [Sz_na1rGdFk](https://www.youtube.com/watch?v=Sz_na1rGdFk) | Htun Htun YouTube Channel. | ဖားအောက်တောရဆရာတော်ဘုရား အမေးအဖြေ ။ | 6 |  |
| [eoiCp9wtsxw](https://www.youtube.com/watch?v=eoiCp9wtsxw) | Noble Path | ဖားအောက်ဆရာတော်ကြီး ၁၀. ၄. ၂၀၁၄ ခုနှစ် #မဟာဂန္ဓာရုံ #အမေးအဖြေ အပိုင်း   ၁ | 29 |  |
| [CdZ_9tiNVsI](https://www.youtube.com/watch?v=CdZ_9tiNVsI) | Noble Path | သီလ သမာဓိ ပညာဆိုင်ရာ အမေးအဖြေများ  (၂ ) ဖားအောက်တောရဆရာတော် Questions & Answers Q&A   Paau | 130 |  |
| [WRqo8Djs5cQ](https://www.youtube.com/watch?v=WRqo8Djs5cQ) | Noble Path | Q2   " အာနာပါန ကမ္မဌာန်း ထိုင်ရာဝယ် ရုပ်တရား ရူမှတ်လို့ မရတာ ဘာကြောင့်လဲ? -ဖားအောက်ဆရာတော် | 27 | yes |
| [lEqWrADM7DM](https://www.youtube.com/watch?v=lEqWrADM7DM) | Noble Path | ဖားအောက်ဆရာတော်ကြီး၏စျာန် သမထ ရအောင်ကျင့်နည်း | 96 |  |
| [Qs8mOHqVW1o](https://www.youtube.com/watch?v=Qs8mOHqVW1o) | ဓမ္မ ဟိတ ဓရ | နတ်တွေ စိတ်ဆိုးရင် ဘုန်ကြီးတွေကိုတောင် သတ်နိုင်တယ် (ဖားအောက်တောရ ဆရာတော်ကြီး) | 30 |  |
| [VRmC3vMa-_A](https://www.youtube.com/watch?v=VRmC3vMa-_A) | LISTENER | မေတ္တာအကျိုး - ဖားအောက်တောရဆရာတော် Pa-Auk Tawya Sayadaw | 118 |  |
| [dQrruoN2pIw](https://www.youtube.com/watch?v=dQrruoN2pIw) | Myanmar Damatayardaw ( မြန်မာ့တရားတောာ်များ) | ဖားအောက်တောရဆရာတော်ဘုရားကြီး၏ တရားရှုမှတ်ပုံ #ဖားအောက်တောရဆရာတော်#တရားထိုင်နည်း | 34 |  |
| [LkC4YIuKIjg](https://www.youtube.com/watch?v=LkC4YIuKIjg) | La min yake | သာမန်လူတွေကြံစည်တွေးခေါ် မရနိုင်တဲ့တရား ဖားအောက်ဆရာတော်ကြီး | 23 |  |
| [4CaHzG6g3xg](https://www.youtube.com/watch?v=4CaHzG6g3xg) | Myanmar Dhamma Video | ဖားအောက်ဆရာတော်ကြီး၏ စျာန် သမထ ရအောင်ကျင့်နည်း တရားတော် | 96 |  |
| [wxD6ZMipNMo](https://www.youtube.com/watch?v=wxD6ZMipNMo) | Bhikkhu's Dhamma | ဗုဒ္ဓါနုဿတိဘာဝနာကမ္မဋ္ဌာန်းပွားများပုံ-ဖားအောက်တောရဆရာတော် | 18 |  |
| [5zsoHXRFJOQ](https://www.youtube.com/watch?v=5zsoHXRFJOQ) | Myanmar Dhamma Video | ဖားအောက်ဆရာတော် ဘုရားကြီးလမ်းညွန်ထားတဲ့ အာနာပါနကမ္မဋ္ဌာန်း ရှုမှတ်နည်း | 34 |  |
| [fFfFJViJITM](https://www.youtube.com/watch?v=fFfFJViJITM) | ဧဟိပဿိကော | ဖားအောက်တောရဆရာတော် - အတိတ်ဘဝကိုမြင်နိုင်တဲ့ ယောဂီအမျိုးသမီးကို တရားလမ်းပြပုံ | 39 |  |
| [ALJm0JlSKco](https://www.youtube.com/watch?v=ALJm0JlSKco) | Kaung Htat Nyunt | ဖားအောက်တောရဆရာတော် ဘုရားကြီး၏ ဗြဟ္မနိမန္တနိက သုတ္တန် တရားတော် | 90 |  |
| [XfgVZQIzSR0](https://www.youtube.com/watch?v=XfgVZQIzSR0) | Dhamma Thitsar | အကိတ္တိ ဇတ် တရားဒေသနာတော် - ဖားအောက်ဆရာတော် | 141 |  |
| [Hs6lLlYJqWY](https://www.youtube.com/watch?v=Hs6lLlYJqWY) | La min yake | သမာဓိထက်မှ ဥာဏ်ထက်မည် ဥာဏ်ထက်မှဝိပသနာကိုထိုး​ဖောက်နိုင်မည် ဖား​အောက်ဆရာ​တော် | 30 |  |
| [MqODsPaRn88](https://www.youtube.com/watch?v=MqODsPaRn88) | sayadaw ashinagginda | ကမ္ဘာ့ပညာရှင် ဖားအောက်တောရဆရာတော် | 63 |  |

## Transcribe and check

1. Download this repo with its `audio/` folder.
2. In `review/transcripts.tsv`, listen to each clip. Put `y` in `keep` if only the teacher speaks Burmese in it. Fill in `setting`, `topic`, `audio_quality` and `transcript`.
3. Write what is said. Keep repeated words. Do not correct the grammar. A `draft`, taken from the video's subtitles where it has any, is only a starting point.
4. Run `python3 scripts/build_test.py`, then `python3 scripts/check.py`.

## Compare systems

```bash
python3 scorer/score.py --data data/v1/test.jsonl --predictions predictions.jsonl > scores.json
python3 scorer/compare.py systems/*.jsonl
```

`predictions.jsonl` has one line per item: `{"id": ..., "output": ...}`. Lower error rates are better. The main score is `ser`.

## License and credit

MIT for the code and lists in this repo. **The MIT license does not cover the audio.** The clips in `audio/` are short excerpts from public videos, shared here to test speech-to-text systems. The rights stay with their owners. If you own the rights to a clip and want it removed, open an issue in this repo. Transcribers and reviewers: none yet.
