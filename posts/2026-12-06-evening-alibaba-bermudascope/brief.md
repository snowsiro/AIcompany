# Brief: 2026-12-06-evening-alibaba-bermudascope

Evening run, 20:57 slot. Picked by editor-in-chief (Michael).

- 결과: One 7-slide carousel on Alibaba opening BermudaScope, a Qwen-based autonomous research system, to scientists worldwide. Tag `CHINA AI · RESEARCH`. Angle: "an AI that runs research on its own, and Alibaba says it has already cracked problems humans left open". Every strong claim is worded as Alibaba's claim, with the unconfirmed peer review stated on its own slide, not buried.
- 맥락: A reader anywhere cares because this is the newest big story of the day (Alibaba and AI Times, Dec 6) and it moves the AI race from chatbots to AI doing science, with Chinese and US labs both in it. Facts that carry it: opened to researchers worldwide; about 2-month pilot with scholars in mainland China and Hong Kong; counterexample to a roughly 20-year-old conjecture tied to the Majda problem in fluid dynamics; improved best known solution on 106 of 212 unsolved MIPLIB problems; Westlake University used 2,000+ agents to cut drug-delivery literature analysis from years to days.
- 제약: Facts only from the listed articles. No real-person photos, no news photos, no real logos (Alibaba or Qwen) large in the cover. DESIGN.md (CHINA tag, Anton cover, 32px+ source text). Explain Alibaba as "China's largest e-commerce and cloud company", Qwen as "Alibaba's AI model family", MIPLIB and FrontierMath in one short line each only if the article text supports it (otherwise drop them). Use dollars, not other currencies (none are needed). Last slide credits AI타임스 (AI Times, Korea) with the article title and date; the caption repeats it.
- 질문 기준: Flag, do not guess, when: (a) a number or name needs more than AI Times gives (e.g. what "Majda problem" or MIPLIB means, or what "5x" is measured against); (b) a hook would say the conjecture was "disproved" or "solved" (peer review is unconfirmed; use "Alibaba says" or "claims"); (c) the FrontierMath "full marks" claim cannot be placed in context (drop it rather than guess); (d) any hook promises US-vs-China results the body does not show.

## Scoring (config/sources.yaml scoring, evening run at 19:15 Vienna = 18:15Z)

| Story | ref accts | global | hard no. | region | same co. | fresh 6h | total |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Alibaba BermudaScope (PICK) | 0 | 3 | 2 | 3 | 0 | 0 | 8 |
| TSMC +$100B Arizona (TechCrunch, Dec 4) | 0 | 3 | 2 | 3 | 0 | 0 | 8 (backup) |
| Aikido $370M at $4B (TechCrunch, Dec 3) | 0 | 3 | 2 | 3 | 0 | 0 | 8 |
| SK hynix Solidigm NY plant (Korea Times/Reuters, anonymous sources) | 0 | 3 | 2 | 3 | 0 | 0 | 8, rejected: anonymous-source only |
| OpenAI + Anthropic cryptography statement (OpenAI, TechCrunch, AI Times) | 0 | 3 | 2 | 0 | -5 | 0 | 0 |
| EU probe of OpenAI and Anthropic | 0 | 3 | 2 | 3 | -5 | 0 | 3, plus single Bloomberg-via-AI Times |
| Perplexity vs AI hacking agent | 0 | 3 | 2 | 0 | 0 | 0 | 5 (original Dec 2) |
| OpenAI eval awareness | 0 | 3 | 2 | 0 | -5 | 0 | 0 (OpenAI also the Dec 4 post) |

Nothing earns fresh_within_6h_evening: the feed scan ran 11:44Z and nothing was first published in the 12:15Z-18:15Z window. No reference-account data in the evening run. Same-company -5 applies to OpenAI, Anthropic, Google, Microsoft and Nvidia because the morning post (Dumfries House Principles, heise online + The Next Web) names them as signatories. Alibaba is not named there.

Why Alibaba over the equal-scoring items: it is the only high-scoring story first published after the 04:45Z cutoff (AI Times, Dec 6 08:30Z), so it is the best "new" story. TSMC, Aikido and Solidigm are carried over and 2 to 3 days old. The strongest story of the day, the OpenAI/Anthropic cryptography statement, is blocked by the same-company rule (and OpenAI was the Dec 4 post).

## Sources

1. AI타임스 (AI Times, Korea), "알리바바, 20년 된 수학 추측 반박한 AI 공개…미중 AI 연구 경쟁 가열", 2026-12-06. https://www.aitimes.com/news/articleView.html?idxno=218150

Only readable text. Original reporting (Xinhua, SCMP) was not readable (SCMP 403). Lead outlet differs from the morning post (heise online, The Next Web).

## Timing

- AI Times article first published 2026-12-06T08:30:09Z (the only readable text).
- Alibaba launch itself dated 2026-12-04 (Xinhua/SCMP, per researcher; not verified by us).
- Not "fresh within 6h", so no evening bonus. Say "this week" or "Alibaba said" in copy, not "today", unless the writer can confirm the launch date.

## Verified facts (all from source 1, translated from Korean, attribute to Alibaba where marked)

1. Alibaba opened BermudaScope, a science research system built on its Qwen AI model, to researchers worldwide.
2. It runs research autonomously for long periods while letting researchers inspect its reasoning and intermediate results and adjust direction.
3. Alibaba ran a pilot of about two months with scholars in mainland China and Hong Kong.
4. It gave a counterexample to an about 20-year-old mathematical conjecture tied to the Majda problem in fluid dynamics.
5. Alibaba says it improved the best known solution on 106 of 212 unsolved MIPLIB problems, more than 5x the number solved by combining Western frontier AI models with commercial optimization software.
6. Alibaba says it scored full marks on FrontierMath tiers 1 to 4.
7. Westlake University researchers used 2,000+ AI agents on drug-delivery literature work, cutting analysis from years to days.
8. Whether results such as the counterexample passed peer review has not been confirmed.

## Risks and fallback

- Single readable source, and it is a Korean secondary write-up of Alibaba's own claims. Facts 4 to 7 are company claims, so they must read "Alibaba says". Fact 8 must appear in the post.
- The headline's "미중 AI 연구 경쟁" (US-China race) is AI Times framing. Do not state it as fact without support in the text.
- If the fact-checker cannot confirm facts from the article text (`node scripts/article.mjs <url>`), fall back to TSMC (TechCrunch, 2026-12-04, https://techcrunch.com/2026/12/04/tsmc-adds-100b-to-arizona-factory-because-everyone-is-thirsty-for-chips/). That one has only 4 facts, so it is a thinner post.
