# Fact review (cover only): 2026-11-29-weekly

Verdict: FAIL

Checked against the lead facts (2026-11-23-nasdaq-bear-market). Articles were not reopened, as instructed.

## Numbers and claims: OK
- Headline "NASDAQ -10.4% IN ONE WEEK": matches fact 1 (Nasdaq 100 lost 10.4% over the week).
- hook_pick_reason: the bear-market label is attributed to Bloomberg/FT with the 20% drop from the October high (fact 6). The Nvidia -14% day is tied to a reported regulator probe (fact 4). The claim that the lead articles state no effect on ordinary readers is consistent with the facts. All of these are supported.
- Alternate hooks (Nvidia -14% in one day, bear market, Taiex 17.5%) match facts 4, 6 and 5.

## Time framing: problem
- Per fact 2, the week in question ended Friday 20 Nov 2026 (so Mon 16 to Fri 20 Nov). The source article is dated 22 Nov.
- The cover publishes Sunday 29 Nov, which is 9 days after that week ended. It sits on a cover tagged "GLOBAL AI · WEEKLY" in a "This week in AI" roundup covering 23 to 28 Nov.
- "IN ONE WEEK" is literally true as a duration. But with the WEEKLY tag and no date, readers will take it as the week just ended, and that week is not the one in the facts. The facts say nothing about how the market moved on 23 to 28 Nov.
- hook_pick_reason calls this "the most broadly relevant story of the week" and says it has "the week framing a roundup needs". That overstates it, because the drop happened the week before the roundup week.
- The caption opener "This week in AI: The Nasdaq 100 lost 10.4% in one week" has the same problem. That is outside this cover-only check, but it should be fixed with the cover.

## Fix (any one)
1. Date the cover, e.g. "NASDAQ -10.4% IN ONE WEEK" with a small "WEEK OF NOV 16" or "NOV 16-20" line. Change hook_pick_reason to match.
2. Rewrite the hook with an explicit past reference, e.g. "NASDAQ FELL 10.4% / IN ONE WEEK (NOV 16-20)", and make sure the slide 1 and caption wording does not imply it happened this week.
3. Choose a lead story from the 23 to 28 Nov window, and use that story's facts for the cover.
