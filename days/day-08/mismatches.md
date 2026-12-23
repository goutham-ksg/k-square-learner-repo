# Where the IT guide and the systems do not match

The IT guide has three mistakes. We found the first one together in class. Find the other two this afternoon.

For each one, write what the guide says, what you saw (with the command you ran), and what would go wrong if we trusted the guide.

## Mismatch 1: the finance amount (found in class)

- **The guide says:** the Finance file's `amount` column is the premium received in rupees (for example 14800).
- **What I saw (and the command):** `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv` gives `MM-POL-23310,2026-27,1845000,10/06/2026,FP-88103`. The real premium is Rs 18,450: the program prints it only after dividing by 100 (`int(r['amount']) // 100`). The file stores amounts in paise, not rupees.
- **What would go wrong if we trusted the guide:** every premium would look 100 times too big. The "CHECK THIS" alarm (premium bigger than the sum insured) would fire for every policy — Rs 18,45,000 against a Rs 5,00,000 cover — and handlers would stop trusting the premium check entirely.

## Mismatch 2: the policy start date in CustomerHub

- **System:** CustomerHub (the CRM) — the `policy_start` copy inside the customer's policy record.
- **The guide says:** the date is "a copy taken from PolicyMaster, and IT keeps it up to date, so the two systems always show the same start date. You can read it from either one."
- **What I saw (and the command):** `python3 pull_claim.py C-1208` shows CustomerHub: `Policy start: 2021-10-01` and PolicyMaster: `Policy start: 01/10/2026`. The copy claims the policy started in 2021; the real policy started on 1 October 2026 — the same day its premium was paid (receipt FP-88107). Only the date format agreed, not the date.
- **What would go wrong if we trusted the guide:** C-1208's knee surgery (20 November 2026) sits inside the policy's 2-year joint-replacement waiting period — the policy was seven weeks old at the time, so the claim is not covered. A handler trusting CustomerHub's 2021 date would believe the waiting period ended in 2023 and approve the claim. Meridian would pay Rs 3,40,000 for treatment the policy never covered. PolicyMaster is the guide's trusted source for policies; CustomerHub is only a CRM copy.

## Mismatch 3: the PolicyMaster call limit

- **System:** PolicyMaster — how often a program may call it.
- **The guide says:** "Call limit: 60 calls per minute for all users together. Please do not go over it: PolicyMaster also serves the branch offices."
- **What I saw (and the command):** `python3 check_limit.py` calls PolicyMaster 15 times in a row. I ran it twice, one minute apart, and both runs agreed: calls 1–10 answered, calls 11–15 refused with `(429): TOO MANY CALLS. TRY LATER.` — 10 answered, 5 refused in under a minute. The real limit is about 10 calls per minute for everyone together, one sixth of what the guide says.
- **What would go wrong if we trusted the guide:** our program calls PolicyMaster once per claim. On a busy Monday morning, 25 handlers would use up 10 calls within seconds — everyone after that gets refused and the policy check dies mid-run, so handlers fall back to the 14-minute manual check. A program built on the guide's number would neither slow down nor retry politely, and it would also squeeze out the branch offices sharing the same limit.
