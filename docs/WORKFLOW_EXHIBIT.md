# Workflow exhibit

Use this page to learn the tool and to teach it. If the tool and this page ever disagree, fix one of them before the next run.

## Terms

| Term | Meaning |
|---|---|
| Packet | The one set of files and instructions that every reviewer gets. |
| Reviewer | One AI doing a review. Version 1 has two: Claude and ChatGPT. |
| Blind round | Round 1. Neither reviewer is told the other's findings. |
| Exchange round | Round 2. Each reviewer answers the other's findings by ID. |
| Anchor | A known error that the Engineer confirmed without AI. It tests the reviewers. |
| Run | One packet taken through the steps below. It has its own folder. |

## Diagram

```mermaid
flowchart TD
    A[1. State the assignment] --> B[2. Build the packet]
    B --> C{3. Data check clean?}
    C -- No --> B
    C -- Yes --> D{4. Engineer approves the plan?}
    D -- No --> A
    D -- Yes --> E[5. Sample review on one part]
    E --> F{6. Sample useful?}
    F -- No --> A
    F -- Yes --> G[7. Round 1: blind reviews]
    G --> H{8. Any findings?}
    H -- No --> K
    H -- Yes --> I[9. Round 2: exchange]
    I --> J[10. Sort the disagreements]
    J --> K{11. Does the work do its job?}
    K -- No --> A
    K -- Yes --> L[12. Decide each finding]
    L --> M[13. Update register and HANDOFF.md]
```

## Steps

1. **State the assignment.** The Engineer writes three lines: what was asked for, who will use it, and what makes it acceptable.
2. **Build the packet.** The Engineer lists the files by name. The tool copies only those files and records a hash (a fingerprint that changes if the file changes).
3. **Check the data.**
   - IF a blocked word, key or work path is found, THEN stop and name the file and line. Go back to step 2.
   - ELSE continue.
4. **Approve the plan.** The tool shows the files, the reviewers, the call limit and the size estimate. Nothing has been sent yet.
   - IF the Engineer types yes, THEN continue.
   - IF any file changes after the yes, THEN the yes is void. Ask again.
   - ELSE stop.
5. **Review a sample.** Both reviewers get one representative part, not the whole job.
6. **Judge the sample.**
   - IF the comments are off target, THEN fix the assignment or the packet. Go back to step 1.
   - ELSE continue.
7. **Run round 1, blind.** Each reviewer gets the same packet and works alone. The tool saves both reviews before it shows either one.
   - IF a call fails, THEN retry once. IF it fails again, THEN switch that reviewer to paste mode.
   - IF the call limit is reached, THEN stop and keep what is done.
8. **Check for findings.**
   - IF neither reviewer found anything, THEN skip to step 11. No findings is not proof that the work is right.
   - ELSE continue.
9. **Run round 2, exchange.** Each reviewer answers every finding from the other: Agree, Dispute, Refine or Cannot tell. Each answer needs its own evidence.
   - IF the answer is Agree with no new evidence, THEN count it as Cannot tell.
10. **Sort the disagreements.** The tool sorts by rule, not by asking another AI. Order: disputed, found by one only, agreed after seeing it, found by both blind.
    - IF the Engineer wants a third round, THEN that needs a new yes for named findings only.
    - ELSE stop at two rounds.
11. **Ask the acceptance question.** Does the work do what step 1 asked, for the person who will use it? The Engineer answers before the AI grades are shown.
    - IF no, THEN go back to step 1. Good grades do not change that.
    - ELSE continue.
12. **Decide each finding.** The Engineer marks it Approved, Deferred or Rejected, with a date, a reason and a scope.
    - IF a finding rests on a number or a citation that nobody checked, THEN keep it UNVERIFIED and OPEN.
13. **Update the records.** The tool drafts the register rows and the HANDOFF.md entry. The Engineer places them.

## Equations

| Quantity | Equation | Units | Source |
|---|---|---|---|
| Calls | N = r × (n + s) | calls | Definition. r = reviewers, n = rounds, s = 1 if a sample is run, else 0 |
| Tokens | T = B / 4 | tokens | Rule of thumb for English text, UNVERIFIED for this packet. B = bytes |
| API cost | C = (T_in × P_in + T_out × P_out) / 1,000,000 | $ | Definition. P = price per million tokens |

A token is the unit AI vendors use to measure text. The cost equation applies only if the calls use an API key. Calls made on a plan sign-in use up plan limits instead.

## Hand-check case

This is the packet proposed for the pilot: SCOUR-COMPLETE at commit `4aaab25`, 20 files, 105,255 bytes, measured with `wc -c`. The license, `.gitignore` and HY-8 example files are left out.

1. Calls: N = 2 × (2 + 1) = 6 calls.
2. Packet size: T = 105,255 / 4 = 26,314 tokens.
3. A past review of this repo was 50,349 bytes, so one full review is about 50,349 / 4 = 12,587 tokens.
4. Assume 1,000 tokens of instructions per call and 6,000 tokens of round 2 answers.
5. Round 1 input per reviewer: 26,314 + 1,000 = 27,314 tokens.
6. Round 2 input per reviewer: 26,314 + 1,000 + 2 × 12,587 = 52,488 tokens.
7. Totals per reviewer: 79,802 tokens in and 18,587 tokens out.
8. At example prices of $4 in and $20 out per million tokens: C = 0.319 + 0.372 = $0.69 per reviewer.

The sample call is left out of the cost. So are the model's reasoning tokens, which can be billed as output. Treat $0.69 as a floor and check current prices before using it.
