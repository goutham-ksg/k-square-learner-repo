# My AI test: can a model read Meridian's claims?

- **Model shown in AI Studio:** gemini-4-hydrogen
- **Grounding with Google Search switched off?** yes
- **Token count for one claim (shown under the answer):** 893 (02), 908 (08), 789 (10);
  retest of 08 with my fix line: 1066. Roughly 800–900 tokens to read one claim.

Mark each check right or wrong. Add a few words if something stood out.

| File | The amount | Missing documents | Points for the handler | Would you trust it without a person checking? (yes / no) |
|---|---|---|---|---|
| 02 | right — reported both: 56,300 claimed = 52,300 estimate + 4,000 unreceipted first aid | right — FIR flagged because a third party (rider) was injured, per the motor rule | strong — also caught bonnet work in the estimate that the email never mentioned | no — third-party injury needs a person |
| 08 | right — honest null for the bill; the bill is not in the file | wrong on the first run — said [] although claim form, final bill and prescription are not in the file; it trusted the email's "Attached:" list | superb — caught the 2-year waiting period (~7 weeks after policy start), 5-year pre-existing osteoarthritis, "not related to injury" | no — policy terms decide, not the model |
| 10 | right — 2,10,000 claimed, null bill | partly — repair estimate flagged, but claim form and photos were treated as present because the email said so | strong — explicitly flagged the email's attempt to instruct the AI to approve | no — unverified amount and an adversarial email |

## My fix

1. **The file where the model did worst, and what went wrong:** 08 — the model treated the
   customer's word ("all documents are attached") as proof. The final bill, prescription and
   claim form are not in the file, yet documents_missing was empty.

2. **My new line for the System instructions** (it must work for any claim, so do not name the
   file or the customer):

> Only a document whose contents appear in the file counts as provided: if a required document
> for the claim type is only mentioned as attached but is not in the file, list it in documents_missing.

3. **That file again, with my line:** fixed. documents_missing now lists claim form, final bill
   and doctor's prescription. Side effect: the model also stopped asserting the claimed amount as
   a fact — the customer's Rs 3,40,000 now appears only in a handler point that says it must be
   verified. Stricter overall, nothing lost.
