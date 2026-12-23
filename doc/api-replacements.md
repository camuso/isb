# isb API replacement rules

This document describes the JSON format and behavior of
`api-replacements.json`: how Phase 3 filters commits, how build-time
auto-fix rewrites source, and how to add your own rules.

Short pointers live in [README.md](../README.md) and
[isb(1)](../isb.1). The authoritative man page for this format is
**isb-api-replacements(5)** (`man 5 isb-api-replacements`).

## Files

| Path | Role |
|------|------|
| `<isb-install-dir>/api-replacements.json` | Baseline shipped with isb. Do not edit; updated with each release. |
| `~/.config/isb/api-replacements.json` | Optional user overlay. Merged on top of the baseline. |

Both files use the same schema. Keys whose names start with `_`
(e.g. `_comment`, `_format`, `_template`) are documentation only and
are ignored by the loader.

## Load and merge order

1. Load the baseline file next to the `isb` script (if present).
2. Load `~/.config/isb/api-replacements.json` (if present).
3. **filter_symbols:** append new names; keep first-seen order; do not
   duplicate.
4. **replacements:** later entries for the same symbol **override**
   earlier ones (user beats baseline).

Malformed replacement values (not a two-element array) are skipped with
a warning. JSON parse errors skip that file with a warning.

## Top-level keys

### `filter_symbols`

Array of C identifier strings (function / macro names).

**When used:** Phase 3 (`classify_commits`). For each upstream commit,
isb inspects **added** diff lines. If any `filter_symbols` entry
appears as a substring of an added line **and** that symbol is **not**
defined under the RHEL tree’s `include/` (via `git grep`), the commit
is **omitted** with a reason like:

```text
uses devm_kzalloc_obj, which is not available in RHEL tree
```

**Notes:**

- Presence in RHEL `include/` is cached for the process lifetime.
- Matching is a simple substring check on `+` lines (not a full C
  parse). Prefer distinctive names (`devm_kzalloc_obj`, not `alloc`).
- A symbol listed only here (no `replacements` entry) can still cause
  omit; it will **not** be auto-rewritten on build failure.
- If the API already exists in this RHEL (e.g. `kzalloc_obj` on some
  branches), `_sym_exists_in_rhel` is true and the commit is **not**
  omitted for that symbol.

### `replacements`

Object mapping **symbol name** → `[replacement_template, regex_pattern]`.

**When used:** After a cherry-pick build failure,
`try_fix_missing_api` scans the compiler log for:

```text
path/file.c:LINE:COL: error: implicit declaration of function 'SYMBOL'
```

If `SYMBOL` is a key in `replacements`, isb rewrites every matching
call in:

1. The file(s) named in the error log, and
2. Sibling files under those paths’ directories (up to two parent
   levels), found with `git grep -l SYMBOL -- <dirs>`

so a treewide in-scope conversion is fixed in one pass instead of one
rebuild per file. Changed files are `git add`’d; notes are attached to
the fix / Conflicts path as appropriate.

**Notes:**

- Rewrite runs **only** when the compiler reports an implicit
  declaration for that symbol. It does not rewrite prophylactically on
  every cherry-pick.
- gcc “did you mean ‘devm_kzalloc’?” will **not** strip `_obj` for
  symbols that have a `replacements` entry (avoids wrong arity).
- A symbol in `replacements` but not in `filter_symbols` can still be
  auto-fixed after a failed build; Phase 3 will not omit solely for
  that symbol.

## Replacement entry format

```json
"devm_kzalloc_obj": [
    "devm_kzalloc({dev}, sizeof({obj}), GFP_KERNEL)",
    "devm_kzalloc_obj\\(([^,]+),\\s*([^)]+)\\)"
]
```

| Index | Meaning |
|-------|---------|
| `[0]` | Replacement template (Python `str.format` keywords). |
| `[1]` | Python regex applied with `re.subn` to the whole file. Must contain capturing groups for the template. |

In JSON, backslashes in the regex must be doubled (`\\(` → `\(` in the
actual pattern).

### Template placeholders

| Placeholder | Meaning |
|-------------|---------|
| `{arg}` | Capture group 1 (legacy single-arg rules). |
| `{1}`, `{2}`, … | Capture groups by number. |
| `{dev}` | Alias for group 1 when there are at least two groups. |
| `{obj}` | Alias for group 2 when there are at least two groups. |

Examples:

```text
kzalloc_obj(*p)
  → kzalloc(sizeof(*p), GFP_KERNEL)
    template: kzalloc(sizeof({arg}), GFP_KERNEL)
    regex:    kzalloc_obj\(([^)]+)\)

devm_kzalloc_obj(dev, *ipmi)
  → devm_kzalloc(dev, sizeof(*ipmi), GFP_KERNEL)
    template: devm_kzalloc({dev}, sizeof({obj}), GFP_KERNEL)
    regex:    devm_kzalloc_obj\(([^,]+),\s*([^)]+)\)

devm_kzalloc_objs(dev, *p, n)
  → devm_kcalloc(dev, n, sizeof(*p), GFP_KERNEL)
    template: devm_kcalloc({1}, {3}, sizeof({2}), GFP_KERNEL)
    regex:    devm_kzalloc_objs\(([^,]+),\s*([^,]+),\s*([^)]+)\)
```

### Writing a good regex

- Anchor on the **call** (`name\(`), not bare identifiers in comments
  if you can avoid it (comments that look like calls can still match).
- Use `[^,]+` / `[^)]+` carefully: nested parentheses inside arguments
  will break a naive `[^)]+` pattern.
- Test against real upstream call shapes (macros often pass `*ptr`
  or `&client->dev`).
- Prefer rewriting to APIs that already exist on the oldest RHEL you
  target (`devm_kzalloc`, `devm_kcalloc`, `kzalloc`, …).

## Omit vs rewrite (decision guide)

| Situation | Typical setup |
|-----------|----------------|
| Pure treewide “introduce API we will never have” | Put the symbol in `filter_symbols`. Optional: also add `replacements` so a kept mixed commit can still be fixed after build. |
| In-scope code must keep using a rewritten form | Put the symbol in `replacements`. Rely on build-fix after pick (and/or keep it out of `filter_symbols` if omit would drop wanted functional hunks). |
| API already present in this RHEL’s `include/` | Filter will not omit; replacements only matter if something still fails to link/compile. |

## Adding a user rule

```sh
mkdir -p ~/.config/isb
cp /path/to/isb/api-replacements.json /tmp/baseline.json   # optional reference
```

Create `~/.config/isb/api-replacements.json` with only what you need:

```json
{
  "filter_symbols": [
    "some_new_upstream_helper"
  ],
  "replacements": {
    "some_new_upstream_helper": [
      "legacy_helper({arg})",
      "some_new_upstream_helper\\(([^)]+)\\)"
    ]
  }
}
```

Restart isb (rules load at process start). Confirm with a dry build
failure or a commit that only adds the new call.

## Shipped baseline symbols (summary)

See the current `api-replacements.json` next to `isb` for the live
list. Broadly:

- Non-device-managed: `kzalloc_obj`, `kmalloc_obj`, `kcalloc_obj`,
  `krealloc_obj` (and related filter-only names).
- Device-managed: `devm_kzalloc_obj`, `devm_kmalloc_obj`,
  `devm_kzalloc_objs`, `devm_kmalloc_objs` (plus filter entries for
  flex helpers that are omit-only until a safe rewrite exists).

## Related isb behavior

- Phase 3 omit reasons land in `omit_commits.txt` / `Omitted-fixes`.
- Build auto-fix notes can appear in conflict / build-fix messaging.
- Brew or other full-tree builds may hit missing APIs that isb’s
  host-arch `make M=<subsystem>` did not; keep the series rewritten
  (or omit the conversion) before submitting.

## See also

- [README.md](../README.md) — feature overview
- **isb(1)** — command reference (`man 1 isb`)
- **isb-api-replacements(5)** — this material in man page form
  (`man 5 isb-api-replacements`)
