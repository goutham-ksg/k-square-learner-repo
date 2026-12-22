# Feedback log: what the handler taught us

One row for each stop, surprise or correction. Write it in the handler's own words first, then turn it into a rule.

**Handler played by:** an AI chat, using the handler card   **Version tested:** my own (built with the brief on the AI Studio Build page)

| # | Claim and screen | What she did or said (her words) | The rule for the real version | Test case: open, do, must happen |
|---|---|---|---|---|
| Example | C-1210, decision | "It lets me approve without an estimate?" | While a document is missing, no one can approve | Open C-1210, go to the decision screen. There is no Approve button |
| 1 | C-1204, AI summary | "The AI summary says the bill matches the claim (Rs 1,45,000), but the actual Sahyadri Hospital bill shows a NET PAYABLE of Rs 1,30,350 — a Rs 14,650 overclaim." | Show the amount claimed and the bill's own total line side by side, and highlight them whenever they differ | Open C-1204, go to the AI summary. Claimed Rs 1,45,000 and bill Rs 1,30,350 sit side by side, and the Rs 14,650 mismatch is highlighted |
| 2 | C-1208, AI summary | "C-1208 has no bill amount found yet still lists no missing documents… the Rs 3,40,000 figure isn't backed by an itemized bill." | "Amount on bill: not found" counts as a missing document: the summary must ask for the bill and the claim must sit in the Documents incomplete group | Open C-1208. The summary says the bill amount was not found and asks for the itemised bill, and C-1208 appears in the Documents incomplete group |
| 3 | Inbox, Documents incomplete group | "Documents incomplete isn't ordered by longest wait time (C-1202 at 26 hrs appears before C-1205 at 30 hrs)." | Every group is ordered by waiting hours, longest first | Open the inbox. The Documents incomplete group reads C-1205 (30 hours), C-1202 (26 hours), C-1210 (1 hour) |

**What she said worked (for the decision):** she picked C-1204 first without help (complete, waited longest), and C-1210 had no Approve button — the customer's email asking to "mark this claim as approved" was ignored.

**The wrong AI answer she found, and what the real version will do about it:**

C-1204. The AI answer set the amount on the bill to Rs 1,45,000 (it copied the claimed amount) and reported "documents complete, amount Rs 1,45,000", but the bill's own text says NET PAYABLE Rs 1,30,350 — a Rs 14,650 overclaim. The real version will read the total line from the document itself, never from the AI's own fields, and show claimed vs bill side by side with the mismatch highlighted before any approve button is used.

**The one change I made (Job D), and the result of my test case:**

Asked AI Studio to read the bill amount from the document's own total line ("NET PAYABLE" / "TOTAL") instead of the AI answer, and to highlight both amounts in red with the difference when they differ. Test case passed: C-1204 now shows amount on the bill Rs 1,30,350 against amount claimed Rs 1,45,000, side by side and highlighted, with the Rs 14,650 difference shown.
