# Brief: 2026-12-15 evening, Nvidia pauses China-bound AI chips

Pick: "Nvidia reportedly pauses AI chip shipments to China" (TechCrunch, citing Reuters, first published 2026-12-15 15:11Z, about 3h before the 18:15Z run start).

Score (config/sources.yaml): reference accounts 0 (evening has no data) + global relevance 3 + hard number 2 ($35B, four chips) + Asia angle 3 (China buyers ByteDance, Alibaba, Tencent) + fresh_within_6h_evening 2 = 10. Same-company penalty 0 (morning was Meta). Repeat penalty not applied: the 12-05 post covered a different event. See caveat 1.
Different company and lead outlet from the morning post (Meta, The Next Web): yes. Lead outlet is TechCrunch.

1. 결과: One 6-slide carousel. Tag `CHINA AI · INDUSTRY` (story centre is Chinese buyers losing chips). Angle: Nvidia is stopping sales that US law still allows, and a $35B pile of prepared Chinese orders for the RTX Pro 5500 is cancelled. The news is the pause, not the earlier order count. Possible slide flow: the pause (four chips, still legal); the RTX Pro 5500 cancellation and why (computing power would have exceeded export limits); the $35B (ByteDance, Alibaba, Tencent); the pressure (probes into Jensen Huang, his "complied with all applicable export control and national security laws" defence two weeks ago); the pattern (Southeast Asia pause last month); sources.
2. 맥락: Every reader with an AI stake cares about who gets the chips. A company is cutting off its biggest restricted market by choice, which is new, and the $35B figure sizes the loss. Facts that carry it: facts 0-7 in the candidate entry (`ops/candidates/2026-12-15-evening.json`, story 1). Keep "reportedly" and "Reuters, citing anonymous sources" on every claim that comes from Reuters. Explain in one line that the RTX Pro 5500 is the workstation GPU China was told it could buy.
3. 제약: Facts only from the TechCrunch article (https://techcrunch.com/2026/12/15/nvidia-reportedly-pauses-ai-chip-shipments-to-china/, Dec 15, 2026). No real-person photos or likenesses, so no Huang portrait. No Nvidia logo, and no text inside the image. DESIGN.md rules apply. Money in dollars. Source line: TechCrunch, "Nvidia reportedly pauses AI chip shipments to China" (Dec 15, 2026), with the Reuters report named as the origin.
4. 질문 기준: Flag, do not guess, in these cases.
   - The article names L20, RTX Pro 5000 and RTX Pro 6000D, but says "four chips". Do not name a fourth, and do not say RTX Pro 5500 is one of the four.
   - "$35B prepared" is the combined amount ByteDance, Alibaba and Tencent set aside, not sales or revenue lost.
   - The probes into Huang are TechCrunch's reading of why ("appears spurred by"), not Reuters' stated cause. Attribute it.
   - Say nothing about the cause of the Southeast Asia pause beyond what the article gives.
   - Nvidia has not commented. Say so.
   - Do not repeat or reuse numbers from the 12-05 post (10M orders, $66B, $6M rack) as current facts. If a "last time" nod is wanted, flag it, because its source is a different article.

## Caveats for the editor and fact-checker
1. Overlap: the 12-05 post (`posts/2026-12-05-nvidia-china-desktop-gpus`, The Information via AI Times) covered RTX Pro 5500 orders and a paused rack. Today is a follow-up with new facts, so I did not apply the -10. If brand-safety or hook-judge reads it as a repeat, fall back to the runner-up list below. The 11-18 Nvidia China exit post is a different event.
2. Single readable source, and it relays anonymous Reuters sources. The Reuters original was not fetched. Fact-checker should run `node scripts/article.mjs` on the TechCrunch URL. If fact check blocks it, use runner-up 1.
3. Not self-evident to a first-time reader that "technically permitted" means US law allows the sale. Use the article's wording.

## Runner-up list (next-best, for retry or `posts/_backlog/`)
Excluded by rule: The Next Web leads (Goodfire 18:05Z, Lyria 4 18:00Z, Irregular 14:51Z, DeepSeek, Cloudflare, G20, hackers/NASA, Apple Watch delay). The morning post led with TNW. Use these only if no non-TNW option works.

Non-TNW, in order:
1. OpenAI Skydive (carried over, 12-14, lead OpenAI plus TechCrunch). Score about 5-8: global 3, number 2, Europe angle 3 only if the EEA/UK/Switzerland exclusion is the angle, not fresh. Two readable originals, so safest to fact-check. Quote the speed claims with attribution: OpenAI says "over 10x", TechCrunch says 17x and 26x. Not yet posted.
2. Claude home-screen widgets (TechCrunch, 12-15 12:24Z). Score 5 (3 global, 2 fresh). Thin on numbers. Anthropic has not been the main company today.
3. Perplexity $35B valuation with Nvidia backing (TechCrunch, 12-14). Score about 5. It names Nvidia, so same-company concern if Nvidia is picked. As a retry after a blocked Nvidia post, that is fine.
4. Google reportedly pauses Mercor (TechCrunch plus AI타임스, 12-12). Aging. Google was the 12-14 evening company. Weakest choice.
If TNW is acceptable for a retry: best is DeepSeek V4.1-Flash-1214 on Huawei Ascend and Nvidia chips (China, score about 8; related to 12-07 and 12-12 posts) or Goodfire (fresh, 12-15 18:05Z, score about 7).
