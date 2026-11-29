# Fact review (cover only): 2026-11-29-weekly

Verdict: FAIL

Checked against the lead post's `facts` (2026-11-28-tencent-nature-dual-target-peptides). No articles reopened.

## Issues

1. Cover headline "TENCENT SAYS AI / 2-TARGET DRUG" overclaims.
   - The lead facts describe an "AI drug-design platform" that designs "dual-target peptides", plus an "obesity candidate" and cancer "candidates". Results are preclinical and animal-only.
   - No fact calls the molecule a drug. The lead's own slide 6 says "Preclinical, not a drug yet".
   - "says" attributes the claim to Tencent, but the claim itself is "AI made a 2-target drug". A reader will take that to mean a drug exists, not a preclinical candidate.
   - hook_pick_reason says the headline "does not say the drug is approved or works in humans". That is true, but the bare noun "drug" still implies a finished product. The reason's own logic is that the cover cannot carry the animal-only qualifier, and the word "drug" is the same kind of problem.
   - Fix: drop "drug". Options that fit the facts:
     - "TENCENT SAYS ONE AI / MOLECULE HITS **2** TARGETS" (shorten to fit the cover)
     - "TENCENT SAYS AI / HITS **2** DRUG TARGETS" (hook_options[2] with "DRUG" moved; "drug targets" is accurate)
     - "TENCENT SAYS AI / DESIGNS **2**-TARGET PEPTIDES"
   - Update hook_pick_reason to match the new pick.

2. hook_options[1] "TENCENT'S AI HITS / 2 DRUG TARGETS" has no "says", so it states Tencent's claim as fact. The reviewer already rejected this version for the same reason. Add "SAYS" or remove the option.

3. hook_options[3] "TENCENT'S FIRST / NATURE PAPER" overstates. The fact is "the first Tencent-led study to appear in Nature itself". It is not Tencent's first Nature paper. Fix: "FIRST TENCENT-LED / NATURE STUDY", or remove the option.

4. hook_options[4] "8 OF 15 CANCER / PEPTIDES HIT 2" is acceptable as an alternate. The source says "candidates showed inhibition of both targets", and there is no preclinical caveat on the cover. hook_pick_reason already says this. Use "CANDIDATES" instead of "PEPTIDES" if it fits.

## Checked and fine
- "Tencent" and the "2 targets" count match the facts (dual-target, two therapeutic targets).
- hook_pick_reason dates: announced Nov 26, reported Nov 28. Both match the facts and sources (Tencent said Nov 26; source dated Nov 28).
- The hook_pick_reason statements about 1/10 dose, 94.2%, 8 of 15 and "effect in humans and safety unverified" match the facts.
