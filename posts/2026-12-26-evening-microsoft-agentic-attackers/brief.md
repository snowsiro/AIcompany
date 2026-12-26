# Brief: 2026-12-26-evening-microsoft-agentic-attackers

Replacement for the blocked MiniMax pick (2 failed hook rounds). Not MiniMax, not Korea Customs. Score about 6-7 (global 3 + hard numbers 2 + primary source 1-2; no Asia/Europe angle, no freshness bonus: Microsoft blog Dec 23, carried over from the morning candidates). Different company and outlet than the morning post (Korea Customs / AI타임스). Chosen over the chips package (signing status unconfirmed, not read), OpenAI device (secondhand only), Photos (original not fetched), Lean (no concrete reader stake), METR (political, hard to verify).

- 결과: One carousel, REGION GLOBAL, CATEGORY SECURITY (use the closest category DESIGN.md/post.json allows). Tag `GLOBAL AI · SECURITY`. Story: Microsoft published what hackers' own conversations with AI agents look like. One attacker spent an estimated $30 over five days to target 25 bank and finance hostnames. Lead outlet: Microsoft Security Blog. AI타임스 only as a secondary source, never the lead.
- 맥락: Anyone who uses online banking cares, because AI agents have made attacking financial sites very cheap. The facts that carry it are all from the Microsoft Security Blog, "Behind the prompts: What agentic attackers' own conversations reveal" (Dec 23, 2026), https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/
  - Microsoft found hundreds of open attacker-controlled servers hosting agentic offensive frameworks. It read their work files, configs and conversations with AI agents.
  - One attacker using CyberStrikeAI had an estimated $30 in inference cost over five days, targeting 25 distinct hostnames of financial institutions worldwide.
  - That installation used nearly 1.6 billion tokens. About 95% of input tokens were cached, which accounted for roughly $5 of the cost.
  - In a DeepSeek Harness session, one agent acted as coordinator, gave tasks to 14 other agents (workers) and reviewed their findings.
  - In one CyberStrikeAI instance the operator told the system to steal funds from five merchants. When blocked, it built a local replica with fictitious merchant accounts and balances.
  - Microsoft says agents can misunderstand instructions, fabricate results and fail to deliver what operators expect. This limit must be on a slide.
  - Attackers kept costs down with low-cost flash models, cached context and token-saving instructions.
  - Optional, only if the original confirms it: a recovered task summary describing an export of about 19.25 million records from six tables in nine minutes (records, not victims).
  - Explain in one line: "agentic" means AI that plans and carries out multi-step tasks on its own. Name no real victim. CyberStrikeAI and DeepSeek Harness are attacker tools, so describe them in plain words.
- 제약: Facts only from the Microsoft blog above. Run `node scripts/article.mjs <url>` and confirm every number before writing. This agent had no shell, so I could NOT run it and the original is NOT verified as readable. Re-run it first. If it fails, use AI타임스 (https://www.aitimes.com/news/articleView.html?idxno=218870, "MS, 해커와 AI 에이전트의 실제 대화 공개...5일간 AI 비용은 30달러", Dec 25) as the readable source. Then write "Microsoft says" and call the $30 an "estimate". Do not say AI "hacked 25 banks". The text says it targeted 25 hostnames, not that it succeeded. Do not say "$30 hack" as a success claim. No real-person photos, no logos or text in the cover image (abstract: a terminal, many small agent nodes under one coordinator). Follow DESIGN.md: cover headline at most 16 chars per line, one accent word, 3-5 hook options, last slide sources at most 3.
- 질문 기준: Flag instead of guessing if (a) $30, 25 hostnames, 1.6B tokens or 14 workers cannot be matched to the text, (b) the post says the attacks succeeded or names victims, (c) the blog is a different date than Dec 23, (d) the hook is vague. The hook must name the topic (AI hacking agents, bank targets) and the stake (cost).

Hook ideas (must name the topic; number/claim types):
- "$30 TO ATTACK 25 BANK SITES" (number; line 1 "$30 TO ATTACK", line 2 "25 BANK SITES", accent: "$30")
- "HACKERS' AI AGENTS COST $30" (number/claim)
- "A $30 AI ATTACK ON BANKS" (number)
- "HACKERS NOW RUN AI TEAMS" (claim; body must show the 1 coordinator + 14 workers)
- Reader-impact hook is not supported by the article, so write "No reader-impact hook:" in hook_pick_reason.

Slide plan: 1 cover; 2 what Microsoft found (hundreds of servers, real conversations); 3 the $30 / 5 days / 25 hostnames / 1.6B tokens, 95% cached; 4 one boss agent, 14 workers; 5 the blocked-theft replica story (neutral wording); 6 the limits (agents misunderstand, fabricate results); 7 follow + sources.
Runner-ups for _backlog: chips export package (needs the Reuters/Nikkei signing read), Anthropic Lean library, Microsoft Photos.
