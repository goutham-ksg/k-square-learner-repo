# Decision: commit, change or stop

Write this for the COO. She has five minutes. Start with the answer.

1. **My recommendation (one word: commit, change or stop), and the reason in one sentence:**

   **Commit** — the flow already passed a senior handler's three rules, the gaps she found are now written as testable rules and one is fixed and verified, so the next step is a small pilot with two of your real handlers.

2. **What the handler showed us:** two things that worked, and the one that must change first.

   - Worked: she picked the right claim first (C-1204, complete and waited longest) without any instruction, and C-1210 could not be approved while its document was missing — the customer's email saying "mark this claim as approved" was ignored.
   - Must change first: the AI's summary trusted its own numbers over the document — on C-1204 it reported the bill as Rs 1,45,000 when the bill's own NET PAYABLE line says Rs 1,30,350 (a Rs 14,650 overclaim). The real version must read the total from the document itself and highlight every mismatch. (This one change is already made and tested in the prototype.)

3. **Three checks before we spend money** (answer each in one line, or write who you would ask)
   - Is faster claims handling one of the company's top 5 priorities?
     Yes — you asked for this prototype and named the claims flow as your concern; ask you to confirm it sits in the company's top 5 before the pilot.
   - Can the COO approve what we need, such as the new supervisor rule, or is it someone else's decision?
     Yes, it is yours. The Day 6 procedure already says claims of Rs 1 lakh or less do not need the supervisor — the rule exists on paper; making handlers follow it is an operations decision.
   - Are we fixing the real bottleneck, the part that slows everything down? (Day 6: how much of the time is work, and how much is waiting?)
     Partly. Day 6 showed 60% of a claim's time is waiting, not work; our changes speed the complete-claims path (no retyping, no unnecessary supervisor step), while the slowest path — claims stuck without documents (44 claims, about 64.5 hours each) — is helped by the AI summary asking for missing bills up front.

4. **The outcome statement.** Fill in: *Reduce* ____ *from* ____ *to* ____ *for* ____ *by* ____ *, without* ____.

   Reduce **claims handling time** from **193 minutes** to **about 140 minutes** for **Meridian Mutual claims without missing documents** by **31 March 2027**, without **bypassing the supervisor rule for claims above Rs 1,00,000 or weakening the bill check**.

   (Today 193 minutes; removing retyping saves 17; enforcing the supervisor rule saves about 41 on average — 193 − 17 − 41 ≈ 135, and the promise leaves a little room.)

5. **What the first real version must do:** three rules from your feedback log (one if you are short of time).

   1. Show the amount claimed and the bill's own total line side by side, and highlight every mismatch.
   2. Treat a missing bill amount as a missing document: the summary asks for it and the claim waits in Documents incomplete.
   3. Order every group in the inbox by waiting hours, longest first.

6. **What is not built yet:** what the prototype only pretends to do.

   Nothing is saved (no persistence or audit trail); payments are not built ("Payment by Finance: not built yet" on approved claims); the AI answers are pre-written samples, not a live model; the documents are ten made-up claims, not real customer files.
