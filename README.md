# ctxaudit

**See what your `CLAUDE.md` and `AGENTS.md` files actually cost you.**

![ctxaudit report](docs/demo.png)

*Real output. Try it yourself on the included example: `python3 ctxaudit.py examples/demo-repo`*

Claude Code loads `CLAUDE.md` from your working directory *and every parent
directory* — every session, before you type anything. In a repo with nested
context files, that bill is invisible. You never see the number. You just feel
the symptoms:

- Claude ignores instructions that are definitely in the file
- Rules you deleted months ago keep resurfacing
- Context runs out earlier than it should
- Two `CLAUDE.md` files disagree and you can't tell which one wins

`ctxaudit` makes the number visible, then tells you what to cut.

Every number in the screenshot above is real output from the bundled
`examples/demo-repo`, not a mockup. Run it yourself in two commands.

The row that usually lands hardest is `packages/web/admin`: **46 tokens of its
own, 1.4k inherited.** Thirty times its own context, paid on every session,
for instructions written somewhere else.

---

## Install

There is no install. One file, zero dependencies, Python 3.8+.

```bash
curl -O https://raw.githubusercontent.com/vaultcj/ctxaudit/main/ctxaudit.py
python3 ctxaudit.py /path/to/your/repo
```

It **only reads**. It never modifies, moves, or deletes anything.

---

## Two conventions, two sets of rules

`ctxaudit` reads both of the common context conventions, and treats them
differently because they load differently:

| File | Inheritance | What that means |
|---|---|---|
| `CLAUDE.md`, `CLAUDE.local.md` | **Cumulative** | Every ancestor loads too. A deep package pays for every parent's instructions, and cannot opt out. |
| `AGENTS.md` | **Nearest-wins** | Only the closest file applies. Ancestors are fallbacks that never load. |

This distinction is not cosmetic. Applying cumulative arithmetic to a
nearest-wins convention would invent inherited tokens nobody actually pays —
so duplication across `AGENTS.md` files is reported as **drift risk**, not as
reclaimable tokens. The copies cost nothing per session, but they diverge, and
the one that wins stops matching the one people edit.

---

## What it checks

### 1. Load simulation — the headline number

For every directory that could be a working directory, `ctxaudit` walks the
parent chain exactly the way Claude Code does and totals the cost. The
`inherited` column is the one that stings: context you're paying for in that
directory but didn't write there, and **cannot opt out of**.

This is usually the finding that changes how people structure their repo.

### 2. Duplicated instructions

Finds blocks repeated across files — exact and near-identical (lightly edited
copy-paste, the most common real case).

Results are reported as **clusters, not pairs**. One boilerplate block shared
by 8 files is a single finding — not 28 pair-wise findings — and the
reclaimable figure counts keeping one copy and deleting the rest. Pair-wise
reporting overstates waste by multiples; this doesn't.

### 3. Over line budget

Anthropic's guidance is to keep `CLAUDE.md` under ~200 lines, because longer
files are followed less reliably. Flags offenders worst-first. Tune with
`--max-lines`.

### 4. Repeated section titles

Two `Testing` sections in one load chain, saying different things, with no
signal about precedence. This is where contradictions hide.

### 5. Freshness

Parses `Last Updated:` / `Last Reviewed:` fields (falling back to the newest
date mentioned) and flags anything past `--stale-days`. Files with no date
marker are listed separately — you can't detect drift you never timestamped.

Stale instructions are worse than missing ones, because Claude follows them.

---

## Usage

```bash
python3 ctxaudit.py [PATH] [options]
```

| Option | Default | Does |
|---|---|---|
| `--json` | off | Machine-readable output, for CI |
| `--max-lines N` | 200 | Per-file line budget |
| `--stale-days N` | 90 | Age at which a file is flagged stale |
| `--top N` | 5 | Entries shown per section |
| `--min-dup-words N` | 12 | Ignore duplicate blocks shorter than this |
| `--no-color` | off | Disable ANSI colour |
| `--today YYYY-MM-DD` | real today | Pin the date for reproducible reports |

### In CI

`--fail-under N` exits 1 when health drops below `N`, so context rot gets
caught in review instead of creeping back:

```bash
python3 ctxaudit.py . --fail-under 70
```

A ready-made GitHub Action is in [`.github/workflows/ctxaudit.yml`](.github/workflows/ctxaudit.yml).
It runs on any PR touching a `CLAUDE.md`, fails below the threshold, and
uploads the JSON report as an artifact.

A pre-commit hook is in [`hooks/pre-commit`](hooks/pre-commit):

```bash
cp hooks/pre-commit .git/hooks/pre-commit && chmod +x .git/hooks/pre-commit
```

It only runs when the commit actually touches a context file. Set
`CTXAUDIT_THRESHOLD` to change the bar, or `git commit --no-verify` to bypass.

---

## How the numbers work

**Token counts are estimates**, at ~4 characters per token. That's good to
roughly ±10% for English prose and markdown, and the *relative* numbers —
which file is worst, what's worth cutting — are what the report is for. If you
need exact counts, feed the paths to a real tokeniser.

**The health score is a heuristic**, deliberately simple and fully itemised:
every deduction is printed with its reason. Treat it as a smoke alarm, not a
measurement. A tree can score 100 and still contain bad instructions —
`ctxaudit` audits *structure*, not whether your rules are any good.

**What it does not do:** it doesn't read `~/.claude/CLAUDE.md` (your global
file, outside any repo), doesn't resolve `@imports`, and doesn't judge
instruction quality.

---

## Tests

```bash
python3 test_ctxaudit.py
```

53 tests, stdlib only. Covers both inheritance modes, cluster collapsing,
reclaimable-token math, date parsing (including malformed dates), code-fence
exclusion, and CLI exit codes.

---

## Licence

MIT.
