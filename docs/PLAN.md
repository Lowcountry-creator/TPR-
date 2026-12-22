# Plan: AI Handoff Runner

Rev A, December 22, 2026. Status: draft for the Engineer's review. Nothing is built.

## 1. Bottom line

Build it in small steps, and prove the method on paper before writing code.

The copying and pasting is easy to automate. That is not the main value. The value is in three rules that a manual loop does not enforce: the first reviews are blind, the disagreements stay visible, and nothing is accepted until the Engineer says the work does its job.

**Best Recommended Solution:** a local Python script that runs both reviewers from one packet, with paste mode as the fallback. Build it only if the paper pilot in Section 8 passes.

**Quick Fix Solution:** use the templates and the two-round rule by hand, with no tool. This gets most of the quality benefit. It does not save the pasting.

## 2. The problem

The request, in the Engineer's words: "Maybe we should build one tailored for me."

Today the Engineer carries each review between Claude and ChatGPT by hand. Two past loops show what works and what does not:

- **Calibrator plan review.** It took two rounds, 19 findings and one register. The second reviewer was told to form its own view first, but it already had the first review. Independence rested on trust.
- **SCOUR-COMPLETE review.** The first review listed 35 findings. A second read added 6, including a High bug that the first review missed. Many citations stayed UNVERIFIED after both.

The standing lesson from an earlier Claude and ChatGPT project: two models agreed, gave high grades and still missed the purpose. A faster loop can repeat that mistake faster.

## 3. Goals and non-goals

**Goals**

1. The Engineer stops being the messenger. One packet goes in and one decision sheet comes out.
2. Round 1 is blind by design, not by instruction.
3. Every finding shows its evidence type: ran it, read the source, or reasoning only.
4. The outputs fit the review register and HANDOFF.md files already in use.
5. The Engineer can explain every step from the [workflow exhibit](WORKFLOW_EXHIBIT.md).

**Non-goals for version 1**

- No AI edits to the work under review. Reviewers read and report.
- No engineering approval, compliance finding or final grade by AI.
- No third AI that merges the reviews. It could smooth over the dissent.
- No window app, no automatic writing to Google Drive, no scheduled runs.
- No work or client data. See Section 7.

## 4. Reaching each AI

Checked against vendor pages and command help on December 22, 2026. None of these commands has been run as part of this plan.

| Reviewer | Route | What the sources say | Still open |
|---|---|---|---|
| Claude | Claude Code command line, `claude -p` | Takes piped text and returns JSON that follows a schema. With a plan sign-in, it draws on the plan's limits [1][2]. | Exact flag combination is UNVERIFIED until tested |
| ChatGPT | Codex command line, `codex exec` | Included with ChatGPT Plus and Pro. Reuses the ChatGPT sign-in. Has an output schema option [3][4]. Runs natively on Windows [5]. | Which ChatGPT plan the Engineer has |
| Either | Paste mode | The tool writes one prompt file. The Engineer pastes it and saves the answer to a named file. | None. This always works. |
| Gemini | Not in version 1 | Gemini CLI stopped serving free, Pro and Ultra personal accounts on June 18, 2026. API keys still work [6]. | Revisit only if a third reviewer earns its place |

Two facts drive the design:

1. **Claude loads extra context by default.** `claude -p` picks up personal memory, CLAUDE.md files, hooks and MCP servers unless told not to [1]. That would break the blind round, because it could bring in past reviews. Version 1 should start Claude with customizations and tools off (`--safe-mode`, `--tools ""`) and put the whole packet in the prompt. Piped input is capped at 10 MB [1].
2. **Codex "read-only" limits writing, not reading.** In the Codex source code, the read-only setting grants read access to the whole file system [7]. On a computer that also holds project files, that is too broad. A custom permission profile can narrow it [8]. Passing `--sandbox` turns that profile off [8].

**Rule:** ChatGPT stays in paste mode until Codex fails a read test. For the test, put a file with a known phrase outside the packet folder and ask Codex to read it. IF Codex returns the phrase, THEN keep using paste mode.

## 5. Review protocol

The full sequence and if/then branches are in the [workflow exhibit](WORKFLOW_EXHIBIT.md). These are the rules behind it.

| Rule | Reason |
|---|---|
| The assignment, the audience and the acceptance test are written first. | Every finding is judged against them. |
| Nothing is sent before the Engineer types yes. The yes covers one packet. | A changed file needs a new yes. |
| A sample part goes first. | A wrong approach shows up before the full effort. |
| Round 1 is blind. Same packet, same instructions, saved before either is shown. | Agreement means more when neither saw the other. |
| Each review must answer first: is this the right approach, and what simpler approach would work? | Reviewers tend to polish the execution and skip the premise. |
| Round 2 replies need new evidence. "Agree" alone counts as "Cannot tell". | It blocks polite agreement. |
| Two rounds, then stop. | In the calibrator loop, the round 2 memo said more rounds were unlikely to change the outcome. |
| Python sorts the disagreements by rule. | The dissent cannot be summarized away. |
| The Engineer answers the acceptance question before seeing the AI grades. | The user's judgment outranks the grades. |

**Disagreement sheet.** This is the main output. It is one page, in this order:

1. Disputed: the reviewers give conflicting evidence.
2. Found by one only: the other could not confirm it.
3. Agreed after seeing it: weak support.
4. Found by both blind: stronger support, still not proof.

Each row has the finding, both positions, the evidence type and the one check that would settle it.

## 6. Fit with the current records

**Review register.** Keep the existing rules:

- One memo per reviewer per round, titled `YYYY-MM-DDTHHMMZ | Reviewer | Round | Topic`. Windows does not allow `|` or `:` in file names, so local files use an underscore and the Drive title keeps the bar.
- Stable IDs such as `R01-GPT-01` and `R01-CLAUDE-01`.
- Findings start OPEN. The Engineer records Approved, Deferred or Rejected, then Verified or Superseded.
- The tool writes `register_rows.md` in the register's three-column layout, ready to paste.

**HANDOFF.md.** The tool drafts one dated entry: status, commit reviewed, files changed, tests actually run, unresolved risks and exact next steps. Older entries are never edited.

**Repo reviews.** The merged review goes to `docs/QC_REVIEW_R0n.md` on a `qc-review-r0n` branch, as in SCOUR-COMPLETE.

**One conflict to settle.** The register puts the reviewer in the ID (`R01-GPT-01`). SCOUR-COMPLETE puts the severity in the ID (`H-01`). Recommendation: use the register style and keep severity in its own column. Severity can change after review. An ID should not.

**Run folder**, kept outside any repo:

```text
runs/2026-12-22T0500Z_topic/
  assignment.md        three lines from the Engineer
  packet/              copies of the listed files
  manifest.json        file names, hashes, limits, approval time, tool and model versions
  r1_claude.json       blind reviews
  r1_gpt.json
  r2_claude.json       exchange replies
  r2_gpt.json
  disagreements.md     the decision sheet
  register_rows.md
  handoff_entry.md
```

## 7. Data and secrets

"Local-first" means the files, the records and the control stay on the Engineer's computer. **The packet itself still goes to Anthropic and OpenAI.** The tool adds no third service in between.

| Topic | Rule |
|---|---|
| Allowed data | Personal tools, public repos and made-up examples only. |
| Work data | Blocked until the employer approves this use in writing. |
| File choice | Files are listed by name. No "send the whole folder" option. |
| Blocked words | Client names, project numbers and work paths go in a local list. The list itself stays out of the repo. |
| Sign-ins | Use each vendor's own sign-in. The tool never reads, copies or stores a password, a token or `auth.json`. |
| API keys | Not needed for version 1. If added later, use an environment variable, never a file in the repo. |
| Text in the packet | It is material to review, never instructions to follow. Reviewers get no tools that write, send or browse. |

**Vendor settings to check before the first run**

- Claude: personal plans train on data only when that setting is on. Retention is 5 years with it on and 30 days with it off. Claude Code also keeps plain text transcripts on the computer for 30 days by default [9].
- ChatGPT: OpenAI may train on personal content unless the user opts out [10]. Whether that opt-out also covers the Codex command line is UNVERIFIED. The page does not say.

## 8. Build phases

Each phase has a gate. IF the gate fails, THEN stop or fix it before going on.

### Phase 0: paper pilot, no code

Rerun a past review where the errors are already known: SCOUR-COMPLETE at commit `4aaab25`, before any review was added. Use paste mode in new chats with memory and web search off, because the repo and its reviews are public.

Five anchors were rerun on that commit on December 22, 2026, and all five reproduce:

| Anchor | Known error |
|---|---|
| C-02 | Fr of 3 or more still returns a riprap basin |
| C-03 | Missing jet velocities return a 60 ft length with no warning. The full input gives 108 ft. |
| N-01 | Option 2 names one riprap class and prints the pool for another |
| N-02 | Missing tailwater defaults to 0 and changes the design branch |
| N-03 | One NaN input (not a number) blocks the whole batch from exporting as valid JSON |

AI reviews found these five, so they are not fully independent. **The Engineer also plants two new errors in a copy and tells no AI.** Good choices are a wrong unit conversion and a wrong coefficient.

First-pass limits, set by judgment. Change them before the run, not after:

- At least 5 of the 7 known errors are found by the two reviewers together.
- At least 1 of the 2 planted errors is found.
- No more than 1 in 4 findings is a false alarm.
- **The second reviewer adds at least one real finding that the first missed.** IF it adds none, THEN one reviewer is enough. Do not build the tool.
- The Engineer reads the disagreement sheet and says it helped the decision.

### Phase 1: packet builder and paste mode

Build the packet, data check, approval step, run folder and prompt files. The tool calls no AI.
**Gate:** a planted blocked word stops the run. A file changed after approval voids the yes.

### Phase 2: automatic calls

Add Claude first, then ChatGPT after the read test in Section 4. Add the call limit, the time limit and one retry.
**Gate:** the Phase 0 packet runs end to end. The blind files are saved before either is shown. A forced failure falls back to paste mode.

### Phase 3: records

Add the disagreement sheet, register rows, HANDOFF.md entry and repo review file.
**Gate:** one new, real review goes through. The Engineer accepts the records without rewriting them, then explains the workflow to someone else from the exhibit alone.

**Later, only if needed:** a small window, direct Drive updates or a third reviewer.

## 9. Usage and cost limits

- Default limit: 6 calls per run (2 reviewers, one sample and two rounds). Hard stop at 8, which leaves room for two retries.
- On plan sign-ins there is no per-call bill, but every call uses plan limits. Codex shows what is left with `/status` [4].
- The pilot packet is about 26,300 tokens per call. At example API prices of $4 in and $20 out per million tokens, one reviewer costs about $0.69. The [workflow exhibit](WORKFLOW_EXHIBIT.md) shows the arithmetic and what it leaves out. OpenAI API prices were not checked.
- The tool never buys credits and never switches to paid API calls by itself.

## 10. Risks

| Risk | Control |
|---|---|
| Two AIs agree and both are wrong | Anchors, evidence types and the acceptance question |
| The process looks good and the product fails | Assignment first, sample first, acceptance before grades |
| Work data leaks into a packet | Files listed by name, blocked words, personal data only |
| Codex reads outside the packet | Paste mode until the read test passes |
| Past reviews leak into round 1 | Memory and customizations off, new session every call |
| Vendor commands change | One small adapter per vendor, a version recorded per run, paste mode as fallback |
| The tool takes more care than it saves | Phase 0 can end the project |

## 11. Alternatives considered

| Option | Verdict |
|---|---|
| Local script with paste fallback | **Best Recommended Solution** |
| Templates and rules only, by hand | **Quick Fix Solution** |
| Let Claude Code run Codex and report back | Not advised. One reviewer would control what the other sees and how it is reported. |
| Direct API calls for both | Workable. It adds keys and a separate bill. Consider it if the Codex read test fails. |
| Helperpass | Not advised for now. No public code was found, and its write-up does not say where the data goes. |

## 12. Open decisions for the Engineer

| # | Decision | Recommendation |
|---|---|---|
| 1 | Keep this repo public or make it private | Private, because it describes the review method |
| 2 | Run Phase 0 on SCOUR-COMPLETE? | Yes |
| 3 | Which two errors to plant | The Engineer's choice. Tell no AI. |
| 4 | Finding ID style | Register style, `R01-GPT-01` |
| 5 | Which ChatGPT plan is active | Plus or Pro is needed for the Codex command line |
| 6 | Pass limits in Phase 0 | Use Section 8 as written, or change them before the run |

Decisions 1 to 3 are needed before Phase 0. The rest can wait for Phase 1.

## Sources

Vendor pages were read on December 22, 2026, some from stored copies. The Gemini copy was seven weeks old and source 10 showed no date. Recheck them before Phase 2.

1. Anthropic, [Run Claude Code programmatically](https://code.claude.com/docs/en/headless). Flags also checked in `claude --help`, version 2.1.354.
2. Anthropic, [Use the Claude Agent SDK with your Claude plan](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan).
3. OpenAI, [Codex non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode).
4. OpenAI, [Codex pricing](https://learn.chatgpt.com/docs/pricing).
5. OpenAI, [Codex on Windows](https://learn.chatgpt.com/docs/windows/windows-sandbox).
6. Google, [Gemini CLI update for individual accounts](https://github.com/google-gemini/gemini-cli/discussions/28017).
7. OpenAI, [Codex source, permissions.rs](https://github.com/openai/codex/blob/main/codex-rs/protocol/src/permissions.rs), read as an excerpt through a documentation service.
8. OpenAI, [Codex permissions](https://learn.chatgpt.com/docs/permissions).
9. Anthropic, [Claude Code data usage](https://code.claude.com/docs/en/data-usage).
10. OpenAI, [How your data is used to improve model performance](https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance).
