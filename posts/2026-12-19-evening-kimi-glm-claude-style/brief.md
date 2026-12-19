# Brief: 2026-12-19 evening, Epoch AI says Kimi K3 and GLM-5.3 write like Claude

Pick: "Epoch AI finds Kimi K3 and GLM-5.3 write more like Anthropic's Claude Fable 5 than like their own earlier models" (lead outlet AI타임스, 2026-12-19, first published 08:34Z). Candidate file: `ops/candidates/2026-12-19-evening.json`, story 1.

Score (config/sources.yaml): reference accounts 0 (evening has no data) + global relevance 3 + hard number 2 (131 models, four task areas) + Asia/Europe angle 3 (Chinese labs Moonshot AI and Z.ai, plus French Mistral) + fresh_within_6h_evening 0 (published 08:34Z, before the 12:15Z threshold, so no bonus) = **8**. No same-company penalty (no morning post today). No repeat penalty: the 11-17 distillation post (`posts/2026-11-17-china-distillation-reuters`) is more than 14 days old and covered a different event. Anthropic appears only as the model being compared; the last Anthropic-led posts were 12-17 (Claude voice tasks).

Runner-ups, in order (put in `posts/_backlog/` if unused):
1. Nvidia tells neocloud partners to vet "customers' customers" plus BIS list incl. Megaspeed Indonesia and Korea's Mind SJ (AI타임스 only, CNBC not fetched). Score 8 on paper (3+2+3), but Nvidia posts 12-15 and 11-24 make it a company repeat. Use as retry if Epoch is blocked.
2. Microsoft moves post-quantum deadline to end of 2027 because AI may crack encryption (The Next Web 12-18 plus AI타임스). Score 5 (3+2). Two readable sources, safest to fact-check. Not fresh by the bonus rule.
3. Anthropic market value above $2T (AI타임스 only; $2.07T and "eighth company" are single-source). Score 5. Do not use without a second source.
4. Google Model Specializer (AI타임스), OpenAI Codex oversight study (AI타임스), Grok 4.8/4.9 plans (AI타임스, plans only), Nvidia board letter (TNW plus AI타임스), Erra Epic restoration (AI타임스, Europe angle, no news cycle).

1. 결과: One 6-slide carousel. Tag `CHINA AI · RESEARCH` (REGION CHINA, CATEGORY RESEARCH; both are allowed by `scripts/lint.mjs`). Angle: an outside lab measured whose writing 131 AI models resemble, and two new Chinese models, Kimi K3 and GLM-5.3, now sit closest to a US model, Claude Fable 5, where their older versions sat closest to themselves. The story is the measurement and the pattern, and the post must say Epoch itself says this does not prove distillation. Possible slide flow: the finding (Kimi K3 and GLM-5.3 are closest to Fable 5 in all four areas); how Epoch measured it (131 models, law, science, fiction, Python, a small AI predicting next words); the contrast (OpenAI, Anthropic, Google DeepMind and ByteDance models are most like their own earlier models; earlier Kimi and GLM versions too); the Europe twist (Mistral Large 4 reads more like Kimi K2.5 than its own predecessor); the caveat (Fable 5 and Kimi K3 are bigger and trained with more compute, so similarity is not proof); sources. Explain distillation in one line using the article's definition.
2. 맥락: Distillation is a live US-China conflict and any reader following AI competition cares who is learning from whom. The measurable, third-party angle and the "not proof" caveat make it a fair, non-sensational story. The Mistral detail gives a European hook. Facts that carry it: facts 0-7 in the candidate entry. Every claim about distillation must be framed as "style similarity", never "copying" or "stealing".
3. 제약: Facts only from the AI타임스 article, "중국 키미·GLM, 이전 버전보다 클로드 더 닮아...증류 정황 포착" (https://www.aitimes.com/news/articleView.html?idxno=218631, Dec 19, 2026). Translate the Korean title for the source line and keep the outlet name. No real-person photos or likenesses. No company logos and no text inside the cover image. Cover image: abstract AI-generated visual, e.g. two streams of text-like light converging, no text, no people. DESIGN.md rules apply, accent on one cover word. Do not use the word "stole" or "copied" in any slide, and do not write "accused". Moonshot AI, Z.ai and Mistral AI need one-line descriptions on first mention (Moonshot AI is the Chinese company behind Kimi; Z.ai makes GLM; Mistral is a French AI lab). Only describe them with what the article or common knowledge supports, and flag anything beyond that.
4. 질문 기준: Flag, do not guess, in these cases.
   - Epoch's own report was not found, so the AI타임스 article is the only source. Say "according to Epoch AI, as reported by AI타임스". Do not add numbers (similarity scores, rankings, model sizes) the article does not give.
   - Do not name which exact Kimi or GLM version is "closest" beyond what the article says (Kimi K3, GLM-5.3, K2.5, GLM-5/5.1/5.2).
   - Do not say Anthropic, Moonshot or Z.ai responded. The article gives no comment, so say none was reported only if the article says so; otherwise leave it out.
   - "Claude Fable 5" is the article's model name; keep it exactly.
   - Do not claim anything about legality, terms-of-service breaches or US policy response beyond the one line that distillation is a growing point of US-China conflict.
   - Reader-impact hook: the article states no effect on ordinary readers. Use "No reader-impact hook: <reason of at least 20 characters>" in `hook_pick_reason` rather than forcing the label.

## Hook directions (types: number, claim, myth-flip, rivalry)
- number: "131 AI MODELS TESTED" with a CHINA twist, e.g. line 1 "131 MODELS, ONE" / line 2 "LOOKS LIKE CLAUDE" (check 16-char lines)
- claim: "CHINA'S TOP AI WRITES LIKE CLAUDE" (emphasis on CLAUDE), kept below the "not proof" line in body
- myth-flip: "SIMILAR STYLE IS NOT PROOF" or "LOOKS LIKE CLAUDE. PROOF? NO."
- rivalry: "KIMI VS CLAUDE: WHO WRITES" style, only if the body supports it
Hooks must not say or imply "copied" or "distilled" as established fact.

## Caveats for the editor and fact-checker
1. Single source and Korean-language. Fact-checker should run `node scripts/article.mjs` on the AI타임스 URL and confirm each of the eight facts, especially the 131 count, the "all four areas" claim for both Kimi K3 and GLM-5.3, and the Mistral Large 4 / Kimi K2.5 pairing. If any is not in the article text, cut it. If fact check blocks the post, use runner-up 2 (Microsoft, two sources).
2. Today's candidate list shows no story first published after 12:15Z, so no story gets the fresh bonus. Epoch still leads on score.
3. Sensitivity for brand-safety: the topic touches accusations between US and Chinese labs. Keep wording at the article's level of caution.
