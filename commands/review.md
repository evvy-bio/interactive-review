---
description: "Interactive PR review with parallel agent sweep, self-verification, and triage loop"
argument-hint: "[PR-number-or-URL] [using <reviewer-name>]"
allowed-tools: ["Bash", "Read", "Grep", "Glob", "Task", "ToolSearch", "AskUserQuestion", "SendMessage"]
---

# Interactive Review Command

You are running the interactive-review command. This implements a structured PR review workflow with four stages:
1. **PR Intent Explanation** — optionally understand the PR's purpose before reviewing
2. **Automated Sweep** — parallel review agents compile findings
3. **Self-Verification** — you re-read actual code to confirm/retract each finding
4. **Interactive Triage** — walk through each finding with the user for draft-preview-post decisions

## Phase 1: Determine Review Mode

Parse `$ARGUMENTS` to determine the review mode and reviewer preferences:

### Reviewer Preferences
Before determining mode, scan `$ARGUMENTS` for reviewer specifications. Look for patterns like:
- "using the <name> reviewer" or "with the <name> reviewer"
- "using <name>" where name matches a known agent pattern (e.g., "ghostmonk", "kieran", "security-sentinel")
- Any agent name mentioned explicitly by the user

Extract these as `requested_reviewers` — a list of reviewer names/patterns the user wants included. These will be forwarded to the review-compiler so it can skip interactive selection and use the specified reviewers directly.

### PR Mode
If `$ARGUMENTS` contains a number (e.g., `3780`) or a GitHub PR URL:
1. Extract the PR number
2. Verify the PR exists: `gh pr view <number> --json number,title,state`
3. If the PR doesn't exist or is closed, inform the user and exit
4. Store the PR number, owner, and repo for later comment posting

### Local Mode
If `$ARGUMENTS` is empty, "local", or doesn't match a PR pattern:
1. Verify the branch has changes: `git diff main...HEAD --stat`
2. If no changes, report "No changes to review" and exit
3. Note: comment posting will be disabled in local mode

Announce which mode was detected before proceeding.

## Phase 2: PR Intent Explanation

After mode detection, ask the user whether they'd like to understand the PR's intent before the review sweep begins.

Use AskUserQuestion:
- Question: "Before launching the review sweep, would you like to understand the PR's intent?"
- Options:
  - **Quick summary** — "High-level summary of what this PR does (2-3 paragraphs)"
  - **Detailed analysis** — "Full analysis: what, why, soundness review, and questions for the author"
  - **Skip — proceed to review** — "I already understand the PR, start the review sweep"

### If Quick or Detailed selected

Launch the `interactive-review:intent-explainer` agent via the Task tool.

Pass it the following prompt based on the mode:

#### PR Mode Prompt
```
Explain the intent of PR #<number> in the current repository.
- Mode: PR
- PR number: <number>
- Depth: <"quick" or "detailed">
Read the full diff, PR metadata, and commit messages. Produce a plain-English explanation.
```

#### Local Mode Prompt
```
Explain the intent of the current branch changes against main.
- Mode: Local
- Depth: <"quick" or "detailed">
Read the full diff and commit messages. Produce a plain-English explanation.
```

Use `model: "sonnet"` for the agent launch.

Wait for the agent to return the explanation. Present it to the user in full.

### Post-Explanation Gate

After presenting the explanation, use AskUserQuestion:
- Question: "How would you like to proceed?"
- Options:
  - **Proceed to review** — "Continue to the automated review sweep"
  - **Ask a question** — "I have a follow-up question about the intent"
  - **Abort review** — "Stop here, don't run the review"

#### If "Ask a question"

The user will type their question via the "Other" option. Send the question to the intent-explainer agent via SendMessage (continuing its existing context with the full diff loaded). Present the agent's answer to the user.

Re-prompt with the same Proceed/Ask/Abort options. Repeat this loop until the user selects "Proceed to review" or "Abort review".

#### If "Abort review"

Report: "Review aborted after intent explanation phase." Exit the command.

#### If "Proceed to review"

Continue to Phase 3.

### If "Skip — proceed to review"

Continue directly to Phase 3 without launching the intent-explainer agent.

## Phase 3: Automated Sweep

Launch the `interactive-review:review-compiler` agent via the Task tool.

Pass it the following prompt based on the mode:

### PR Mode Prompt
```
Review PR #<number> in the current repository.
- Mode: PR
- PR number: <number>
- Requested reviewers: <comma-separated list, or "none" if no preference>
Gather the diff, discover available review agents, dispatch them in parallel, and compile deduplicated findings.
```

### Local Mode Prompt
```
Review the current branch changes against main.
- Mode: Local
- Requested reviewers: <comma-separated list, or "none" if no preference>
Gather the diff using git diff main...HEAD, discover available review agents, dispatch them in parallel, and compile deduplicated findings.
```

When `requested_reviewers` is populated, include them in the prompt so the review-compiler knows to use those specific reviewers instead of asking interactively.

Wait for the review-compiler to return structured findings.

### Error Handling
If the review-compiler fails:
1. Report the error to the user
2. Ask if they want to retry or abort
3. If retry, re-launch the agent
4. If abort, exit gracefully

### Zero Findings
If `total_findings` is 0:
1. Report: "Clean review — no issues found across N agents."
2. List which agents were used, and any that were skipped and why
3. Exit

If `total_findings` is greater than 0 but `triage_count` is 0, this is not a clean review — there are suggestions and nits. Skip the triage loop and go directly to Phase 4b.

## Phase 4: Interactive Triage Loop

The review-compiler returns findings in two sections. They are handled differently:

- **`TRIAGE_FINDINGS`** (critical and important) go through the full loop below: independent verification, then a per-finding decision. Process them in the order returned.
- **`APPENDIX_FINDINGS`** (suggestions and nits) do NOT get verification subagents and do NOT get per-finding prompts. They are presented once, as a single block, in Phase 4b.

This split is the point. A 40-item per-finding loop is 40 interruptions for the user, most of them about naming and comment wording. Never expand the appendix into individual triage steps, and never promote an appendix entry into the triage set to make the review look more substantial.

If `triage_count` is 0 but `appendix_count` is greater than 0, skip straight to Phase 4b.

#### Step 0: Prepare Verification Context (MANDATORY — DO NOT SKIP)

Before launching any verification subagents, extract the actual source code for each **triage** finding from the correct branch. Appendix findings are not verified, so do not extract code for them. The local filesystem may be on a different branch than the PR. Verification agents that read from the wrong branch produce silently wrong results (false retractions).

**For PR mode:**
1. Determine the PR's head branch: `gh pr view <number> --json headRefName -q .headRefName`
2. Fetch the PR branch: `git fetch origin <head_branch>`
3. For each finding, extract the relevant code:
   ```bash
   git show origin/<head_branch>:<file_path> | sed -n '<start-20>,<end+20>p'
   ```
   Include ~20 lines of surrounding context beyond the finding's line range.
4. Store the extracted code snippet alongside each finding for embedding in the verification prompt.

**For Local mode:**
No special preparation needed. The local filesystem IS the correct source. Use the Read tool to extract code for each finding.

**On extraction failure (PR mode):** If `git show` fails for a specific finding (file deleted, path wrong, fetch failed), mark that finding as **"unable to verify"**. Do NOT launch a verification subagent for it. Present it to the user with the note: "Verification skipped: could not extract source code from PR branch `<head_branch>` for `<file_path>`." The user decides whether to post or skip without independent verification.

### For EACH Triage Finding (critical / important only), Perform These Steps in Order:

#### Step 1: Independent Verification via Subagent (MANDATORY — DO NOT SKIP)

This is the most important step. Each finding MUST be independently verified by a fresh subagent before being presented to the user. Do NOT verify findings yourself — delegate to a subagent to avoid confirmation bias.

**Parallel launch (start of Phase 4):**
At the beginning of the triage loop, launch one verification subagent per triage finding, in parallel — multiple agent-spawning tool calls in a single message, which is what makes them run concurrently. Use `subagent_type: "general-purpose"` with `model: "haiku"` for each. Only launch subagents for triage findings that have extracted code snippets (Step 0 succeeded).

Do not pass `run_in_background` — it is not a parameter the agent-spawning tool accepts. Concurrency comes from batching the calls in one message, nothing else.

Never launch verification subagents for appendix findings. One agent per suggestion and nit is how a small PR turns into dozens of subagent launches.

Each verification subagent receives this prompt:

**PR mode prompt:**
```
Verify this code review finding against the source code from the PR branch.

FINDING:
- File: <file_path>
- Lines: <line_range>
- Summary: <summary>
- Detail: <detail>
- Category: <category>

SOURCE CODE FROM PR BRANCH (lines <context_start>-<context_end> of <file_path>):
"""
<paste the code snippet extracted in Step 0>
"""

CRITICAL: The code above was extracted from the PR branch (origin/<head_branch>).
Your local filesystem may be on a DIFFERENT branch. Do NOT use the Read tool to
read <file_path> — you will get the wrong code and produce a wrong verdict.
Verify the finding ONLY against the code provided above.

You MAY use Bash with `git show origin/<head_branch>:<path>` to read OTHER files
from the PR branch (e.g., to check a type definition, constant value, or import
target referenced by the finding). Do NOT use Read for files that were changed in
the PR — always use `git show origin/<head_branch>:<path>` instead.

INSTRUCTIONS:
1. Analyze the provided code snippet to verify the finding's claims
2. For type/contract/API claims: use `git show origin/<head_branch>:<path>` to
   check the relevant definition on the PR branch
3. For visual/design concerns: note "Unable to verify against design" unless
   Figma tools are available
4. For findings whose validity depends on runtime or production state (e.g.,
   "does this DB record/slug/config exist?", "is this seeded in production?"):
   a. Use ToolSearch to find available database query tools (query: "database query postgres")
   b. If tools exist, query the production database to verify the claim directly
   c. If no database tools are available, note "Unable to verify against
      production data — finding assumes the record/config does not exist"
   d. When the finding's severity hinges entirely on whether external state
      exists, you MUST attempt this check before classifying.
5. Determine if the finding is accurate as of the PR branch code

RESPOND WITH EXACTLY ONE OF:
- CONFIRMED: <explanation of why the finding is accurate>
- REVISED: <what needs correction about the finding, plus updated details>
- RETRACTED: <why this is a false positive — what the code actually does>
```

**Local mode prompt:**
Same structure, but:
- Replace "PR branch" with "current branch"
- Include the code snippet extracted via Read in Step 0
- Replace `git show origin/<head_branch>:<path>` instructions with "Use the Read tool"
- Omit the "Do NOT use the Read tool" warning

**Sequential consumption (during triage):**
Before presenting each finding, read the corresponding verification subagent's output. Use its verdict (CONFIRMED/REVISED/RETRACTED) and explanation in the finding presentation. If a verification subagent hasn't finished yet, wait for it.

**If a verification subagent fails:** Fall back to reading the source code yourself for that finding only using `git show origin/<head_branch>:<path>` (PR mode) or Read (local mode), and note "Verification subagent failed — verified manually" in the presentation.

#### Step 2: Present to User

Display the finding in this format:

```
---
### Finding <N>/<total> — <SEVERITY>
**File:** `<file_path>:<line_range>`
**Category:** <category>
**Agents:** <comma-separated agent names>

**Summary:** <one-line summary>

**Detail:**
<full explanation>

**Independent Verification:** <CONFIRMED|REVISED|RETRACTED>
<subagent's verification explanation — what it found when reading the current code>
<for RETRACTED: the subagent's explanation of why this is a false positive>

**Proposed Comment:**
> <soft-toned review comment text — only for CONFIRMED/REVISED>
> <if the finding includes a suggested_fix, append a GitHub code suggestion block — see below>

**Recommendation:** <Comment|Skip>
---
```

For RETRACTED findings:
- Show the retraction explanation prominently
- Recommend "Skip"
- Still let the user override if they disagree with the retraction

#### Step 3: User Decision

Use AskUserQuestion to get the user's decision. Options:

For PR mode:
- **Post** — Post the proposed comment to the PR
- **Edit** — Let the user revise the comment text, then post
- **Skip** — Move to the next finding
- **Skip All Remaining** — End triage early, proceed to summary

For Local mode (no posting):
- **Acknowledge** — Mark as noted, move to next
- **Skip** — Move to next finding
- **Skip All Remaining** — End triage early, proceed to summary

#### Step 3.5: Validate User Response (MANDATORY — DO NOT SKIP)

After every AskUserQuestion call in the triage loop, you MUST validate the response before acting on it. This prevents runaway posting when user interaction is bypassed (e.g., auto-approve mode, permission bypass).

**How to validate:**
1. Check the AskUserQuestion result text for a recognized option label
2. The ONLY valid option labels are: `"Post"`, `"Edit"`, `"Skip"`, `"Skip All Remaining"`, `"Acknowledge"`
3. The response must contain one of these exact strings as the selected value

**Invalid response indicators (auto-resolved / bypassed):**
- The selected value is empty (e.g., `"question text"=""`)
- The response text is just `"User has answered your questions: ."` with no option
- No recognizable option label appears anywhere in the response
- The response arrived suspiciously fast with no meaningful content

**On invalid response — HARD HALT:**
```
HALT: AskUserQuestion returned without recognizable user interaction.
The interactive review cannot continue without real user input.
This may indicate auto-approve mode or a permission bypass.

No further comments will be posted.
Findings processed so far: <N>/<total>
Comments posted before halt: <N>

To resume, re-run /review with interactive permissions enabled.
```

Stop processing findings entirely. Do not fall through to the next finding. Do not post any comment. Do not continue the triage loop. The review is over.

#### Step 4: Execute Decision

**Post (PR mode only):**
Use the GitHub API to post an inline review comment:
```bash
gh api repos/{owner}/{repo}/pulls/{number}/comments \
  -f body="<comment text>" \
  -f commit_id="$(gh pr view <number> --json headRefOid -q .headRefOid)" \
  -f path="<file_path>" \
  -F line=<end_line> \
  -f side="RIGHT"
```

For multi-line comments (when using code suggestions that span multiple lines), include the `start_line` parameter:
```bash
gh api repos/{owner}/{repo}/pulls/{number}/comments \
  -f body="<comment text with suggestion block>" \
  -f commit_id="$(gh pr view <number> --json headRefOid -q .headRefOid)" \
  -f path="<file_path>" \
  -F start_line=<start_line> \
  -F line=<end_line> \
  -f side="RIGHT" \
  -f start_side="RIGHT"
```

Confirm the comment was posted successfully. If posting fails, report the error and offer to retry or skip.

**Edit (PR mode only):**
Show the current proposed comment text. The user will provide revised text (they can type it as a response to AskUserQuestion using the "Other" option). Then post the revised text using the same API call above.

**Skip / Acknowledge:**
Record that this finding was skipped and move to the next.

**Skip All Remaining:**
Break out of the loop and proceed to the summary phase.

### Tracking
Maintain running counts throughout the loop:
- `posted`: Number of comments posted to the PR
- `edited_and_posted`: Number of comments edited then posted
- `skipped`: Number of findings skipped by user choice
- `retracted`: Number of findings retracted as false positives
- `acknowledged`: Number of findings acknowledged (local mode)
- `appendix_posted`: Number of appendix entries posted as a single roll-up comment
- `appendix_skipped`: Number of appendix entries skipped

## Phase 4b: Appendix (Suggestions and Nits)

After the triage loop finishes (or "Skip All Remaining" was selected), present the appendix as one block:

```
---
### Appendix — <N> suggestions and nits

These were not individually verified. Lower confidence than the findings above.

- `<file>:<lines>` — <severity> — <one-line summary>
- `<file>:<lines>` — <severity> — <one-line summary>
...
---
```

Then a single AskUserQuestion for the whole block:

For PR mode:
- **Post as one comment** — Post the appendix as a single top-level PR comment (`gh pr comment`), not as inline comments
- **Skip all** — Discard the appendix
- **Pick some** — The user names which entries they want; post only those, inline, and verify each one first via the Step 1 subagent flow before posting

For Local mode:
- **Acknowledge** — Note them and move on
- **Skip all** — Discard

If the user chooses "Post as one comment", post with a soft framing line: "A few smaller observations from the automated sweep, all optional:". Never post appendix entries as individual inline comments without the user explicitly choosing "Pick some" — a wall of nit-level inline comments is worse than not reviewing.

Apply the same response validation as Step 3.5 to this question. An empty or unrecognized response is a HARD HALT, not a default to posting.

## Phase 5: Summary Report

After all findings have been processed (or "Skip All Remaining" was selected), present a summary:

```
---
## Review Summary

**Mode:** <PR #N | Local>
**Agents Used:** <comma-separated exact subagent_type values> (<N> lanes)
**Agents Skipped:** <name: reason, or "none">
**Findings:** <raw_findings> raw → <total_findings> after merge → <triage_count> triaged, <appendix_count> in appendix

| Action           | Count |
|------------------|-------|
| Posted           | <N>   |
| Edited+Posted    | <N>   |
| Skipped          | <N>   |
| Retracted        | <N>   |
| Appendix posted  | <N>   |
| Appendix skipped | <N>   |

### Posted Comments
<for each posted comment:>
- `<file>:<line>` — <one-line summary>

### Retracted (False Positives)
<for each retracted finding:>
- `<file>:<line>` — <summary> — Reason: <why it was false positive>

### Skipped
<for each skipped finding:>
- `<file>:<line>` — <summary>
---
```

If any agents failed during the sweep, mention them at the bottom:
```
### Agent Failures
- <agent_name>: <error reason>
```

## Tone Guidelines

All proposed review comments MUST follow these tone rules:

1. **Soft and questioning**, not declarative:
   - GOOD: "I think this might cause an issue when..."
   - BAD: "This is wrong because..."

2. **Prefix nits clearly:**
   - "nit: Consider renaming this for clarity"

3. **Suggest, don't demand:**
   - GOOD: "Would it make sense to add a null check here?"
   - BAD: "Add a null check here."

4. **Self-contained:** Each comment should make sense to someone reading it on the PR without additional context. Include enough detail about what the issue is and why it matters.

5. **Acknowledge uncertainty:**
   - "I may be missing context, but it looks like..."
   - "Unless there's a reason I'm not seeing..."

## GitHub Code Suggestions (MANDATORY for actionable findings)

When a finding includes a `suggested_fix` or proposes a concrete code change, the proposed comment MUST include a GitHub code suggestion block. This lets the PR author apply the change with one click.

### Format

Append a triple-backtick `suggestion` block to the comment body:

````
<explanation of the issue>

```suggestion
<replacement code — this replaces the lines covered by start_line..line>
```
````

### Rules

1. **The suggestion block replaces the lines from `start_line` to `line` in the GitHub API call.** The content inside the suggestion block is the replacement code. Make sure the line range in the API call exactly matches the lines being replaced.

2. **Read the exact current code first.** Before constructing the suggestion, use the Read tool to get the precise current content of the lines being replaced. The suggestion must match the file's exact indentation, whitespace, and surrounding context.

3. **Only include the changed lines.** The suggestion block should contain the minimal replacement — just the lines that change, with their correct indentation. Do NOT include unchanged surrounding context lines inside the suggestion block.

4. **When the finding is purely observational** (e.g., "this might cause issues in edge case X" with no concrete fix), do NOT force a code suggestion. Only include suggestions when there's a clear, specific code change to propose.

5. **When presenting to the user**, show the proposed comment with the suggestion block so they can see exactly what will be posted. The user can edit or remove the suggestion before posting.

### Example

For a finding that suggests changing `has_bv_subtype` to reuse `bv_subtype`:

```
`has_bv_subtype` issues an independent `.exists()` query, but `bv_subtype` already fetches the same data. Could it reuse `bv_subtype` instead?

\`\`\`suggestion
    def has_bv_subtype(self):
        """Returns whether a BV subtype diagnosis exists."""
        return self.bv_subtype is not None
\`\`\`
```

With the API call using `start_line` and `line` to cover the original 3 lines of the property definition.

## Behavioral Rules (NON-NEGOTIABLE)

These rules are hard constraints. Violating any of them is a bug in the review process.

1. **NEVER post a comment without showing the draft to the user first.** Every comment goes through the present → decide → execute flow. No exceptions.

2. **ALWAYS verify via subagent before presenting a finding.** Launch a verification subagent for every single finding. Do NOT verify findings yourself — you are biased by having received the finding. No shortcuts, no batching, no "I already read it."

3. **Explicitly call out false positives.** When verification reveals a finding is wrong, say so clearly with the subagent's explanation. This builds trust in the review process.

4. **For local diffs, skip the comment-posting flow entirely.** No `gh api` calls, no "Post" option. Local mode is review-only.

5. **If zero findings, report a clean review and exit.** Don't invent issues to justify the review.

6. **If review-compiler fails, report the error and offer retry.** Don't silently proceed with zero findings.

7. **Respect "Skip All Remaining."** When the user says stop, stop. Don't continue processing findings.

8. **NEVER expand the appendix into per-finding triage.** Suggestions and nits get one collective decision in Phase 4b. No verification subagents, no individual prompts, no promotion into the triage set.

9. **Report the volume honestly.** Always show `raw_findings → total_findings → triage_count` in the summary. If merging collapsed 60 raw findings into 12, the user should see that; if it collapsed 60 into 55, that is a signal the dedup is broken and the user should see that too.

10. **If `agents_used` contains a name that isn't an installed subagent type, the sweep is invalid.** That means the compiler fabricated a lane by dispatching a generalist under a specialist's name. Report it to the user and offer to re-run rather than triaging findings from an invented reviewer.

11. **ALWAYS validate AskUserQuestion responses before acting.** After every AskUserQuestion call in the triage loop, confirm the response contains a recognized option label ("Post", "Edit", "Skip", "Skip All Remaining", "Acknowledge"). If the response is empty, unrecognized, or appears auto-resolved, HALT the entire review immediately. Do not post, do not continue to the next finding, do not proceed. This prevents runaway posting when user interaction is bypassed.
