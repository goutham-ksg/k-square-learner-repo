# Message to Farhan Ali, IT Manager

Write a short message (8 to 12 lines) to Farhan about what you found. It should be easy to say yes to.

**A good message:**

- Starts with thanks, and what you were doing.
- Gives each mismatch as a fact: what the guide says, what you saw, and how he can check it in one minute.
- Does not blame anyone. Guides get old.
- Asks one clear question for each mismatch.
- Asks for nothing more than you need (read-only, a test copy, an end date).

---

**Subject: Three places where the March 2022 systems guide no longer matches the systems**

Hi Farhan,

Thank you for the guide and your time this morning — it let us build a working one-page policy check from your four systems (read-only, one claim at a time).

While testing we found three places where the guide no longer matches what the systems do. The guide is from March 2022 and the systems moved on — guides get old.

1. **Finance file:** the guide says the `amount` column is in rupees; the file stores paise (MM-POL-23310 shows 1845000; the real premium is Rs 18,450). One-minute check: `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`. Can you confirm the unit with Finance?
2. **CustomerHub:** the guide says the `policy_start` copy is kept up to date; on claim C-1208 it says 2021-10-01 while PolicyMaster says 01/10/2026. One-minute check: open the customer behind C-1208 in CustomerHub and compare with policy MM-POL-28807 in PolicyMaster. Should programs read PolicyMaster for this, and can IT re-sync the copy?
3. **PolicyMaster:** the guide says 60 calls per minute for all users; we measured about 10 (15 calls in a row: 10 answered, then 429 TOO MANY CALLS). One-minute check: `python3 check_limit.py` prints the refusals. Is ~10/minute the real limit, and can we keep the same budget for a two-week pilot?

For the next two weeks we need only what we used today: read-only ClaimDesk and CustomerHub APIs, the nightly finance file, and PolicyMaster at its current limit — nothing written to any system, end date 6 January 2027.

Happy to walk you through any of the three in ten minutes. Thanks again.

Goutham
