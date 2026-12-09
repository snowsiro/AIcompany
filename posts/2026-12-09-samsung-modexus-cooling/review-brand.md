# Brand review: 2026-12-09-samsung-modexus-cooling

Verdict: FAIL on one design point (safety check: PASS, see review-safety.json).

## Checked, OK
- All 7 slides viewed. Colors and fonts are limited to DESIGN.md values. Accent use is at most 2 spots per body slide.
- Cover: Anton uppercase, 2 lines (both 16 characters or fewer), one accent item ($14.5B), tag `KOREA AI · INDUSTRY`, handle at the bottom. Fallback background is used, with no image and no text in the image.
- Body slides 2-6: kicker with tag pill, accent bar, 76px title, body of 45 words or fewer, handle and progress dots. No overflow.
- Slide 7: required title, sub-line, follow box, Save/Share, and source (AI Times, title, date).
- FläktGroup is gone. The post credits AI Times, and Modexus is introduced in one line.

## Issues
1. Slide 6 (CEO quote) does not follow the quote-slide rule in DESIGN.md. It is a plain body slide. It has no large accent quote mark (Anton) above the quote and no short accent line before the speaker. The quote text also contains straight quotation marks, and the title has them too (`"essential"`), while DESIGN.md says not to put quotation marks inside the quote. Fix: render slide 6 with the quote layout, or confirm that the template has no quote layout and record that exception.

## Non-blocking
- cover.image_url is empty, so the cover uses the fallback background. List "cover image needed" under 결정할 일.
- Slide 7's source line wraps to 3 lines but fits.
