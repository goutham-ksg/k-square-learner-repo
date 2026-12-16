# Day 3 field report: ClaimDesk's server, built from code

## 1. Summary for Ramesh (4 to 6 lines)

Yes — your team can rebuild ClaimDesk exactly, without me. From a fresh copy of the code, one command brought back the server, the security door, the documents bucket, and a running app: the rebuild took **57 seconds** of infrastructure time (the app then self-installs in about 5 minutes, with no human involved). I know because I deleted everything and rebuilt it from a folder a stranger had never seen, and the claims list came back empty and healthy. Who can open it: exactly **one allow-listed internet address**, written in the code — and I watched Terraform catch and remove rules that had been added by hand, every time.

## 2. What I did

### Job A: a home for claim documents

- **My "Plan: ..." line:** `Plan: 1 to add, 0 to change, 0 to destroy` — with the server and door already built, adding the documents bucket to the code added exactly one new thing, and left the running server alone. (My guess before running it was 1, and the plan confirmed it.)
- **Why it matters to Meridian:** customer claim documents now live in a private storage bucket (created with the name `claimdesk-documents-…`), not on the server's own disk. That means documents survive a server rebuild, can be shared safely with multiple systems, and are private by default — nothing is reachable from the internet unless the code explicitly says so.

### Job B: somebody left the door open

- **What `terraform plan` showed me (one or two lines):** after a colleague's rule had been added by hand (opening the web door to the whole internet, `0.0.0.0/0`), the plan reported `~ aws_security_group.door will be updated in-place` with `- "0.0.0.0/0"` and `Plan: 0 to add, 1 to change, 0 to destroy`. This difference between the files and reality is called **drift**, and Terraform found it without being told where to look.
- **What I would ask before closing the door at a real client:** I would close an internet-wide rule on a claims application immediately — that is exposure of customer data, and the safe move — but I would *tell* the owner of that change right away, because at a real client someone may have opened it for a live demo or a vendor. My order: close, notify, then check the audit log together to find who added it and why. What I would never do is leave it open over a weekend.

### Job C: the handover test

- **How long the rebuild took:** `real 0m57.060s` — I deleted everything (`3 destroyed`: server, door, bucket), cloned a fresh copy of the code into a new folder, copied in one file I had made (`storage.tf`), and ran `time terraform apply`. That is one minute of typing-free work; the app then installed itself on the new server in about 5 minutes.
- **What came back, and what did not:** everything defined in code came back — the server, the door, the documents bucket, and a working application (the web page answered `HTTP 200`, and the claims API answered `[]`, an empty list, healthy). What did **not** come back was the claim data itself: the database lived on the old server's disk, so a rebuilt server starts with an empty list. Code is not a backup of data. The `storage.tf` copy was also the lesson of the test: a file that only I have is not a handover — either it goes into the shared code, or the next person cannot rebuild what I built.

## 3. One risk I see

The database runs as a container on the same server's disk. If the server is rebuilt (or fails), **every claim received so far is gone** — as my own rebuild just demonstrated with an empty list. At a client, that is a high-severity risk for customer trust and possibly a compliance problem. What I would check first: what backup or snapshot discipline exists for that data today, and whether the database can be moved off the server to a managed service or at least to a backed-up volume, so "rebuild the server" stops meaning "lose the claims".

## 4. How I used AI

- The most useful question I asked, and what I learned: *why does the AWS command line say my security group "does not exist" while Terraform plans perfectly against it?* The answer: the CLI and Terraform each carry their **own region setting**, and mine disagreed — the CLI was pointed at one region while the stack lived in another, so the CLI was looking on the wrong shelf.
- One thing the AI told me that I checked in my own terminal, and what I found: I ran `aws configure get region` and it confirmed the mismatched region. Setting the session's region with `export AWS_DEFAULT_REGION=…` fixed every CLI call immediately — the same commands that had "failed" now returned the resources. No resource had ever been missing.

## 5. One problem I hit

While proving the rebuilt app from a browser, my test device could not reach the server. The door allows exactly one address, and my test phone's internet address **rotated three times** during the session (mobile carriers hand out rotating addresses), so the door kept locking out my own test phone. I first tried widening the rule to a range of addresses — the code's validation rejected it by design (`my_ip must be 4 numbers with dots`), a deliberate guardrail I came to appreciate. My office network also blocks raw-IP pages, so the laptop path was out too. Fix: I verified from a machine with a stable, allow-listed address instead (the management VM), which returned the healthy `HTTP 200` / `[]` proof. The bonus finding: when I finally closed the door, one `terraform plan` caught **two** hand-added rules at once and the next `apply` returned the door to exactly what the code says — drift detection scales with the number of mistakes, not against it. Lesson for Ramesh's team: give field engineers a stable, allow-listed way in (VPN or fixed address); chasing rotating addresses with a one-address door is a losing race.
