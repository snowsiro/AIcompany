# Fact review: 2026-12-12-kakao-kanana-omni

**PASS**

Source opened with `node scripts/article.mjs` (AI타임스, idxno=218324, published 2026-12-11). Every claim was checked against the article text.

- Source entry: title matches the published title. title_en is faithful. Date Dec 11, 2026 is correct.
- Cover: "1.3B" and "sees and hears" (images and speech) are supported.
- Slide 1: open-source release, name Kanana-2-o-1.3b, text/image/speech, runs on smartphones and similar devices. All supported.
- Slide 2: the article says processing happens on the device with no photos or voice sent to an external server. The school-trip notice demo with rain and the meeting time and rainy-day venue matches. The "Kakao says" attribution is acceptable.
- Slide 3: the 4-bit quantized model cuts memory to about a third. The inference-acceleration helper model and Hugging Face are supported.
- Slide 4: 52 items, 6 areas, 74.1 and 65.6 on Korean image and Korean audio, highest among the compared models. All supported.
- Slide 5: Naver HyperCLOVA X SEED Omni 8B is behind by 13.1 points on Korean image. Krafton Raon Speech 9B is behind by 0.3 points on Korean audio. Both match. The descriptions of Naver and Krafton are plain background and are allowed.
- Slide 6: the Kanana Open License allows commercial use under conditions. The article does not list the conditions, and the slide says so.
- Caption and threads_caption: all figures match. Nothing is overstated.

Minor, not a fail: the article does not say who ran the benchmark. It is a Kakao announcement, so "Kakao's own benchmark/evaluation" is a reasonable reading. The caution is useful to readers, so it can stay.

issues: none
