# FlightChaos / River Air — Proof Packet

**Status:** PROVEN — Loom recording exists (2:59), script file hash, proof-07 query result (0 rows), 7 images match their captions, evidence only · NOT PROVEN — that the gate blocked a write · HOLD — everything else (see HOLDs below)

3-minute recorded walkthrough. The narration describes what the gate is meant to do. This packet contains no gate code, gate log, HOLD record, or blocked INSERT. The script says "the gate blocked it" (evidence/teleprompter-script.md line 51); this packet does not prove the gate blocked a write.

Evidence packet only: no pipeline code, setup, or data in this repo. It cannot be re-run from this repo.

## Entry

FlightChaos / River Air — described in earlier versions of this README as a Confluent streaming disruption-recovery pipeline on Confluent Cloud default.cluster_0. HOLD: the images show SQL statements and one agent call, not a pipeline or the cluster name.

Founder-stated, not repo-proven: FlightChaos was the founder's Confluent Builders Day entry.

Data: HOLD, unresolved. Earlier versions of this README said "synthetic airline data, fictional carrier"; evidence/teleprompter-script.md line 28 says "This is a real person". This packet does not settle which is right. Data shown: flight and passenger-ID records, with no passenger names or contacts in the packet.

Proof only. Not pipeline code.

## Placement

- Video: [Watch it — Three-Minute Proof: Gatekeeper Prevents Bad Commits (2:59)](https://www.loom.com/share/604a2fb8ddbe49f6b0732578454280b0) (the link text is the video title, not a proven result)
- Duration: 2:59. One take and word-for-word: HOLD, stated in this packet only
- Published: 2026-12-13 19:46, as logged in proof/teleprompter-run.log. HOLD: no time zone recorded
- Audio: logged as PASS in proof/teleprompter-run.log. HOLD: not independently checked

## What's offline

Original video lives on Loom, not in this repo.

## Watch it / Read it

- Watch it: [Watch it — Three-Minute Proof: Gatekeeper Prevents Bad Commits (2:59)](https://www.loom.com/share/604a2fb8ddbe49f6b0732578454280b0)
- Read it: Teleprompter script + Section 5 caption
- Run it: not possible from this repo. Evidence only, no pipeline code, setup, or data

## Section 5 caption (exact)

Stopped, 11:43 AM, 0 rows, LIKE P-%-417-% covers P-1210-417-001

What evidence/images/proof-07.jpg shows: one SELECT on passenger_recommendations, Stopped, 11:43 AM, 0 rows. That is true for that query only. An empty result fits a blocked write and also a write that was never tried.

## Script hash

SHA-256 of the committed evidence/teleprompter-script.md (run in Git Bash):

```
git cat-file blob HEAD:evidence/teleprompter-script.md | sha256sum
09409eff16e99125830598c4b93cb050ebe42cb8a8e3813f6fa6c4b46730891a
```

A Windows checkout with CRLF line endings hashes to d883722a0ecef01954054540e4acec8cfee5b5b42e284aeb0350aab98edb0f15. Hash the committed blob, not the checked-out file. The hash identifies the script file; it does not prove the narration matches it.

## Rules

- Use old runs, transcripts, or read-only queries only. If not proven in screenshot / page / receipt, mark HOLD / MISSING.
- Brain calling, not tool calling. Gate decides done. (Design intent, not proven by this packet.)

## IDs

HOLD / MISSING — Ron is Keeper of IDs; the Master IDs file is truth over any AI copy.

The Master IDs file is not in this repo. The one passenger ID shown in this packet (script, deck sections 3 and 5, log, images):

- P-1210-417-001

## Mantra (slogan, not a test result)

Prove it. Crack it. You cannot hide it.

An agent you can prove. A gate you can try to crack. A trace you cannot hide.

## HOLDs

- One take, word-for-word, audio
- Publish time zone
- Synthetic data and fictional carrier, against "a real person" in the script
- Pipeline and cluster name
- Evidence deck link, and IDs other than P-1210-417-001
- Tests: none. No test command exists in this repo
- index.html: still carries the earlier claim wording

## Files

- LICENSE
- README.md
- evidence/evidence-deck-link.md
- evidence/images/proof-01.jpg — Sec 1
- evidence/images/proof-02.jpg — Sec 2
- evidence/images/proof-03.jpg — Sec 3
- evidence/images/proof-04.jpg — Sec 4A
- evidence/images/proof-05.jpg — Sec 4B
- evidence/images/proof-06.jpg — Sec 4C
- evidence/images/proof-07.jpg — Sec 5
- evidence/teleprompter-script.md
- index.html — web page version of an earlier README; not updated with this README
- proof/teleprompter-run.log

Sec 6 is text only, no image.
