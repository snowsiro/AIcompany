# Brief: 2026-12-27-evening-mckinsey-ai-token-bill

Evening pick. Score 7 (global relevance 3 + hard numbers 2 + fresh_within_6h_evening 2; TNW published 17:28Z, after the 12:15Z cutoff; no Asia/Europe angle, reference-account data 0). Different company and outlet than the morning post (SoftBank / SB Energy / OpenAI Ohio, Bloomberg-led). Lead outlet: The Next Web (readable English). Not a repeat: nothing on McKinsey or AI-token budgets in posts/ in the last 14 days.

- 결과: One carousel, REGION GLOBAL, CATEGORY WORK or MONEY (use the closest category DESIGN.md/post.json allows). Tag `GLOBAL AI · WORK`. Story: McKinsey's finance chief is calling the firm's heaviest AI users personally. Firm-wide AI use (tokens) is up about 30x since January while the bill is up about 6x, and the firm still says it wants use to keep rising.
- 맥락: Every company that gave staff AI tools now faces the same bill. The facts that carry it (all from TNW, "McKinsey on its AI spending: 'We want consumption to keep going up'", Dec 27, 2026, https://thenextweb.com/news/mckinsey-ai-spending-cfo-calls-top-users-ft , which reports a Financial Times story of Dec 23):
  - CFO Yuval Atsmon and technology leader Kate Smaje have been calling the top 1% of AI users (FT, Dec 23).
  - Token use rose about 30x between January and September; the bill rose about 6x. TNW says it has not verified this, so write "reportedly" / "according to the FT".
  - No hard cap. A dashboard shows each consultant's usage and cost. Very few people spend over $1,000 a month. The firm expects its token bill to double over the next year.
  - By May: about 5 trillion tokens a month; roughly 10% of users made up 65% of use.
  - One person used AI agents to cut a staff planning job from about 6 weeks to about 1.5 weeks.
  - Other firms: Accenture capped Claude spending at $29 per person per month in October; Apple cut some engineers' daily AI budgets from $300 to $200. Include only if the TNW text confirms it.
  - Smaje quote: "We want consumption to keep going up, and it will keep going up." Use only verbatim from TNW.
  - Explain in one line: a "token" is a small chunk of text an AI reads or writes, and AI bills are counted in tokens. McKinsey is a well-known consultancy, so a short descriptor (global consulting firm) is enough.
- 제약: Run `node scripts/article.mjs <TNW url>` and confirm every number before writing. The FT original was NOT read, so attribute everything to "the FT, as reported by TNW" and never state the 30x / 6x as McKinsey-confirmed. If a figure is not in the TNW text, drop it. Do not say McKinsey "is cutting back" or "capping" use: it has no cap and wants use to rise. The tension (30x use vs 6x cost, yet the firm wants more) is the story. No real-person photos, no logos or text in the cover image (abstract: a meter or bill climbing, many small token blocks). Follow DESIGN.md: cover headline at most 16 chars per line, one accent word, 3-5 hook options, last slide sources at most 3 (TNW lead; FT only if named as the original).
- 질문 기준: Flag instead of guessing if (a) 30x, 6x, 1%, 5 trillion tokens or $1,000 cannot be matched to the TNW text, (b) the post implies McKinsey set a cap or ordered cuts, (c) the hook promises a number not on the slides.

Hook ideas (must name the topic and the stake):
- "30X MORE AI, 6X THE BILL" (number; accent "30X"; body must explain tokens vs cost)
- "MCKINSEY CALLS ITS TOP AI USERS" (claim; body must show the CFO calls, and that the firm wants use to rise)
- "THE AI BILL AT MCKINSEY" (topic)
- Reader-impact: "YOUR AI BILL IS COMING" is not supported by the article; do not use.

Slide plan: 1 cover; 2 the CFO calls the top 1% of users (no cap, dashboard); 3 30x tokens vs about 6x bill, 5 trillion tokens a month by May, 10% of users = 65%; 4 the payoff example (6 weeks to 1.5) and "we want consumption to keep going up"; 5 other firms capping (Accenture $29, Apple $300 to $200) if confirmed; 6 what to watch (bill expected to double next year); 7 follow + sources.

Runner-up (next best): Asia cyber story, TechCrunch "Asia-Pacific ends 2026 on high cyber alert" (Dec 27, 17:00Z, https://techcrunch.com/2026/12/27/asia-pacific-ends-2026-on-high-cyber-alert/). Score about 10 on paper (global 3 + numbers 2 + Asia 3 + fresh 2). Passed over because it would be the third AI-cyber post in three days (12-26 Korea customs, 12-26 Microsoft), the China figure is "reportedly" from Caixin/Reuters which could not be read, and which AI tools were used is unknown. Good for _backlog; if McKinsey fails twice, use it with TechCrunch lead and "reportedly" wording. Further down: China humanoid robot shake-out (TNW, 12:14Z, just before the freshness cutoff; FT secondhand), Europa sovereign model (AI타임스 only).
