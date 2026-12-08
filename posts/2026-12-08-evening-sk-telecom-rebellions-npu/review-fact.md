PASS

Checked against AI Times (https://www.aitimes.com/news/articleView.html?idxno=218206), opened with scripts/article.mjs. The script prints a truncated title, so WebFetch confirmed the full headline, which matches `title`. `title_en` translates it faithfully.

Confirmed: 40 RebelServers on Rebel100 (Rebellions' 2nd-gen NPU), announced Dec 8; 8 RebelCards per server, LLM and multimodal inference; about 8x token throughput and about 4.5x power efficiency versus ATOM-Max, which the article attributes to SKT; K-Perf from TTA, using real service scenarios such as chatbots and document search; uses (part of 모두의 AI, tax and accounting agents, AI security); A.X K1 at 519B parameters run on RebelServer in July.

Minor, not blocking:
- Slide 5 and the caption call "AI for All" "a Korean AI service". The article does not explain it, but this is plain background and not a number or date.
- "Not a comparison with Nvidia" is accurate because the article never mentions Nvidia. It is a framing note and not an article claim.
- The article's "max compute 8x" is a spec figure and is separate from the measured 8x token throughput. The post uses only the measured figure, correctly attributed to SKT.
