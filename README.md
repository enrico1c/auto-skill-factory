# auto-skill-factory

Scan session history for recurring workflows (≥3 occurrences) that have no dedicated skill, automatically generate the skill file, create its GitHub repo, and wire it into the auto-orchestrator routing map so it triggers on future matching prompts.

## When to use
- `/auto-skill-factory` — manual on-demand scan
- Called automatically at session end by `update-skills` (if new sessions detected)
- Weekly cron for background detection
- When the user says "check if there are patterns to automate", "detect recurring workflows", or "build missing skills"

## Do NOT use when
- The user explicitly wants to build a specific named skill (use `skill-builder` directly)
- No session history exists (first session ever)

---

## State file
All detected pattern state is stored at:
```
C:/Users/enric/.claude/skills/.auto-skill-factory-state.json
```

Format:
```json
{
  "last_scan": "2026-04-14T18:00:00",
  "known_patterns": {
    "<pattern-slug>": {
      "count": 5,
      "sessions": ["session-2026-...", "session-2026-..."],
      "status": "skill_created | candidate | ignored",
      "skill_name": "<skill-name>",
      "github_repo": "enrico1c/<skill-name>"
    }
  }
}
```

---

## Execution procedure

### Step 0 — Load state
Read the state file if it exists. If missing, initialize with empty `known_patterns` and today's date as `last_scan`.

```bash
# Check state file exists
ls "C:/Users/enric/.claude/skills/.auto-skill-factory-state.json" 2>/dev/null || echo "MISSING"
```

### Step 1 — Inventory existing skills
Build a list of all current skill names to use as a filter later:
```bash
ls "C:/Users/enric/.claude/skills/" | sed 's/\.md$//'
```
Store as `existing_skills` set.

Also read the routing map from `~/.claude/skills/auto-orchestrator.md` — specifically the skill names already in the ROUTING MAP — to build `routed_skills` set.

### Step 2 — Load session history
List all session files:
```bash
ls "C:/Users/enric/Claude/Network/Sessions/*.md" | grep -v session-activity-log
```

For each session file, extract:
- **Title**: from the H1 heading (`# Session — <Title>`)
- **Topics**: from the `[[topic]]` wikilinks line
- **Tools**: from the `Tools used:` line
- **Decisions**: from `## Decisions & Actions` section (first 3 bullet lines)

Build a session list of: `{filename, title, topics[], tools[], date}`

Only process sessions **after** `last_scan` date if running in automated mode. In manual mode, scan all.

### Step 3 — Cluster sessions into workflow patterns

Read all session titles and topics. Group them by semantic similarity using these clustering rules:

**Rule 1 — Title prefix clustering**
Sessions whose titles share the same core action+domain are the same pattern:
- "build X dashboard" + "fix X dashboard" + "extend X dashboard" → cluster: `finance-spa`
- "add feature to telegram bot" + "debug telegram" + "configure openclaw" → cluster: `telegram-bot`

**Rule 2 — Topic overlap clustering**
Sessions sharing ≥2 of the same `[[topic]]` tags are likely the same pattern.

**Rule 3 — Tool sequence clustering**
Sessions using the same tool sequence (e.g. Bash+Edit+Write for a Python script) on the same domain.

For each cluster, record:
- `pattern_slug`: kebab-case name derived from cluster (e.g. `finance-spa`, `telegram-bot`)
- `count`: number of sessions in the cluster
- `sessions`: list of session filenames
- `example_title`: most representative session title
- `domain`: inferred (finance / bot / research / tooling / writing)

**Minimum cluster size to consider**: 3 sessions.

### Step 4 — Filter: no existing skill, not already created
For each cluster with count ≥ 3:
1. Check if `pattern_slug` or any close synonym exists in `existing_skills` → if yes, skip (already covered)
2. Check if state file shows `status: "skill_created"` for this pattern → if yes, skip
3. Check if state file shows `status: "ignored"` → if yes, skip
4. Otherwise: mark as **candidate**

Build `candidates` list of qualifying patterns.

### Step 5 — Present candidates (manual mode) OR auto-proceed (automated mode)

**Manual mode** (user invoked `/auto-skill-factory`):
Show the candidates table and ask which to build:

```
━━━ AUTO SKILL FACTORY — Pattern Scan ━━━
Sessions scanned: <N>
Patterns detected: <M>
New candidates (no skill yet): <K>

Candidates:
┌─────────────────────────┬───────┬──────────────────────────────────────────┐
│ Pattern                 │ Count │ Example sessions                         │
├─────────────────────────┼───────┼──────────────────────────────────────────┤
│ finance-spa             │  5    │ build-congressional-stock-trade-tracking │
│ telegram-bot            │  4    │ build-audio-to-text-system-for-telegram  │
│ vercel-debug            │  3    │ secure-backend-architecture-for-github   │
└─────────────────────────┴───────┴──────────────────────────────────────────┘

Which patterns should I build skills for? (all / comma-separated numbers / none)
```

Wait for user response. If "none" → update state, exit. If "all" → proceed with all. If numbers → proceed with selected.

**Automated mode** (called from Stop hook or cron):
Proceed automatically with ALL candidates. No confirmation needed.

### Step 6 — For each confirmed candidate: generate skill

For each candidate pattern, collect evidence from the session files:

1. **Read 2-3 representative session files** from the cluster to extract:
   - What tools were used (Bash, Edit, Write, Read, gh, etc.)
   - What files were created or modified
   - What commands were run
   - What the final output was
   - Any errors hit and how they were fixed

2. **Infer skill structure** from the evidence:
   - **Name**: `<pattern-slug>` (the cluster name)
   - **When to use**: triggers derived from session titles and user-facing actions
   - **Steps**: ordered from the most-common tool sequence across sessions
   - **Quality gates**: derived from what the sessions verified before finishing
   - **Graph tag**: from the domain (finance → `#graph/finance`, etc.)

3. **Generate skill content** following this template, populated with real evidence:

```markdown
# <skill-name>

<description inferred from session evidence>

## When to use
- <trigger 1 from session titles>
- <trigger 2 from session titles>
- Detected from <N> recurring sessions in vault history

## Detected pattern evidence
Skill auto-generated from <N> recurring sessions:
- <session title 1> (<date>)
- <session title 2> (<date>)
- <session title 3> (<date>)

## Execution procedure

### Step 1 — [Inferred from session tool sequence]
[Instructions]

### Step 2 — [Next step]
[Instructions]

[... continue for all steps]

## Quality gates
- [ ] [Gate inferred from session verification steps]

## Usage
\`\`\`
/<skill-name>
\`\`\`
```

4. **Write to** `~/.claude/skills/<skill-name>.md`

### Step 7 — Create GitHub repo

For each new skill:
```bash
# Create local repo dir
mkdir -p "C:/Users/enric/Claude/Network/<skill-name>"
cp "C:/Users/enric/.claude/skills/<skill-name>.md" "C:/Users/enric/Claude/Network/<skill-name>/README.md"

# Init and push
cd "C:/Users/enric/Claude/Network/<skill-name>"
git init -q
git add README.md
git commit -q -m "Auto-generated skill: <skill-name>"
gh repo create enrico1c/<skill-name> \
  --public \
  --description "<one-line description>" \
  --source . \
  --remote origin \
  --push
```

Capture the repo URL.

### Step 8 — Wire into auto-orchestrator (skill-call integration)

Read `~/.claude/skills/auto-orchestrator.md`. Find the section of the ROUTING MAP that matches the skill's domain:
- Finance / trading / dashboard → `### 💰 Finance Projects` section
- Research / bibliography / YouTube / NotebookLM → `### 🔬 Research Pipeline` section
- Telegram / bot / audio → `### 🤖 OMC Orchestration` or create a new `### 🤖 Bot & Automation` section
- Tooling / setup / configuration → `### 🗂️ Memory & Meta` section

Add a new routing row:
```markdown
| <user intent phrase 1> / <phrase 2> / <phrase 3> | `<skill-name>` |
```

The user intent phrases should match how the user typically phrases this request in session titles.

Write the updated `auto-orchestrator.md`.

**Verify**: confirm the new skill name appears in the routing map before proceeding.

### Step 9 — Register in memory + CLAUDE.md

**skills.md** (`~/.claude/projects/c--Users-enric-Claude-Network/memory/skills.md`):
Add a row to the most relevant section table.

**CLAUDE.md** (`C:/Users/enric/Claude/Network/CLAUDE.md`):
Add a row to the "Domain & Workflow Skills" table.

### Step 10 — Update state file

Write updated state back to `.auto-skill-factory-state.json`:
```json
{
  "last_scan": "<now ISO timestamp>",
  "known_patterns": {
    "<pattern-slug>": {
      "count": <N>,
      "sessions": ["..."],
      "status": "skill_created",
      "skill_name": "<skill-name>",
      "github_repo": "https://github.com/enrico1c/<skill-name>",
      "created_at": "<now ISO timestamp>"
    }
  }
}
```

### Step 11 — Report

```
━━━ AUTO SKILL FACTORY — Results ━━━
Patterns scanned: <N>
New skills created: <K>

Created:
  ✓ <skill-name> → ~/.claude/skills/<skill-name>.md
       GitHub: https://github.com/enrico1c/<skill-name>
       auto-orchestrator: wired (triggers: "<phrase 1>", "<phrase 2>")

Already covered (skipped):
  — <pattern> → covered by <existing-skill>

Ignored:
  — <pattern> → below threshold or manually ignored

Next scan: <next-scan-date>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Auto-trigger integration with update-skills

The `update-skills` skill runs at every session end (Stop hook). To make `auto-skill-factory` run automatically, **add the following step to `update-skills.md`** Step 4.5 (between "Rewrite skill files" and "Update auto-orchestrator"):

```
### Step 4.5 — Run auto-skill-factory check
If today is Sunday OR this session created any new sessions since last_scan:
  Read ~/.claude/skills/.auto-skill-factory-state.json
  Check if any session files are newer than last_scan date
  If yes: invoke auto-skill-factory in automated mode (no user confirmation)
```

This makes the detection fully automatic without requiring a separate cron.

Alternatively, register a weekly cron:
- Schedule: Sunday 10:00
- Prompt: `/auto-skill-factory`
- Register via `session-init` at each session start

---

## Quality gates
- [ ] State file read/initialized at start
- [ ] Only sessions with ≥3 occurrences AND no existing skill are candidates
- [ ] Skill content references actual evidence from real session files (not invented)
- [ ] GitHub repo created and pushed successfully
- [ ] auto-orchestrator.md contains new skill in routing map
- [ ] State file updated with `skill_created` status for each processed pattern
- [ ] No duplicate skills created (state file prevents re-creation)

---

## Edge cases

**Pattern already partially covered**: If a cluster's sessions are partially covered by an existing skill (e.g. `bibliography-builder` covers most but not all bibliography sessions), mark as `status: "ignored"` and note which skill covers it.

**Conflicting pattern names**: If the inferred `pattern-slug` conflicts with an existing skill name, append `-v2` or choose a more specific slug.

**Low-evidence clusters**: If a cluster has count=3 but all 3 sessions are very short or have minimal decisions captured, flag it as `"low_evidence"` and skip auto-creation — report it to the user for manual review instead.

**New session naming drift**: If session titles change format (e.g. future sessions use a different naming convention), the clustering may degrade. Fall back to topic-tag clustering (Step 3, Rule 2).

---

## Usage
```
/auto-skill-factory
```
Full manual scan with candidate confirmation before building.

```
/auto-skill-factory --auto
```
Fully autonomous: detect + build + publish without prompting. Use for cron/Stop hook calls.

```
/auto-skill-factory --scan-only
```
Detect and report patterns but do not create any skills.

```
/auto-skill-factory --ignore <pattern-slug>
```
Mark a pattern as intentionally ignored (won't be suggested again).
