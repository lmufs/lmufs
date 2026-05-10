# LLMUFS — LLM Unified File Structure
**One-Page Specification · v2.2.1 · May 2026**

---

## Purpose

A plain-text, AI-read, AI-written context format for stateful LLM sessions.
The human writes `#H`. The AI reads and writes everything else.

Versioned via filesystem: rename the current file to `YYYY-MM-DDTHH:MM.llmuf`, write a fresh file as the new working copy.

---

## Encoding & Syntax

| Rule | Value |
|---|---|
| Encoding | UTF-8, no BOM, LF line endings |
| Indentation | 2 spaces, locked |
| Comments `;;` | Visible to AI, treated as instructions or notes |
| LLM-IGNORE `//` | Everything after `//` on a line is ignored by AI until newline |
| Separator `\|` | Differentiates values in enums and multi-value fields |

---

## Classes

| Class | Meaning | Example |
|---|---|---|
| `[i]` | integer | `[i]12` |
| `[f]` | float | `[f]3.14` |
| `[s]` | string | `[s]"Hello"` |
| `[c]` | char | `[c]'H'` |
| `[b]` | boolean | `[b]true` · `[b]false` |
| `[e]` | enum | `[e]NORMAL` |
| `..` | concatenate | `[s]"Hello"..[s]" World"` |
| `[[]]` | literal block | AI treats contents as raw — no rules apply inside |
| `...` | placeholder, untyped | AI must replace before writing back |
| `..,` | placeholder, typed | AI must replace with value matching declared class |

---

## Variables

Variables start with `$` and are assigned with `=`.

| Convention | Meaning |
|---|---|
| `$UPPERCASE` | Structural variables — template-level, defined in preamble |
| `$lowercase` | Runtime variables — session-level, updated each cycle |
| `IDENTIFIER` | Instance keys in brackets: `$fact[0]`, `LOG[2]` |

```
$example= [s]"Hello"
```

---

## Structs

```
$name[IDENTIFIER](PARAM1,PARAM2,...):
  PARAM1= [type]value
  PARAM2= [type]value
END[$name]

append($name[IDENTIFIER], #SECTION)   ;; appends instance to target section
```

---

## Sections & Permissions

Sections open with `#TAG` and close with the reverse `TAG#`.

| Permission | Meaning |
|---|---|
| `[R]` | Read-only — AI may not modify |
| `[RW]` | Read-write — AI may update |
| `[C]` | Check before reply — AI must read before every response |
| `[A]` | Full AI control — AI manages structure freely |

| Section | Tag | Permissions | Purpose |
|---|---|---|---|
| Header | `#H` | `[R]` | Provider, role, ruleset. Human-authored. |
| Init | `#INIT` | `[RW]` | Counter and variable initialization. |
| Status | `#S` | `[RW][C]` | Token budget, memory state. |
| Memory | `#M` | `[RW][C]` | Confirmed facts, session log. |
| Query | `#Q` | `[RW][C]` | Current user input and AI output. |
| Graveyard | `#D` | `[RW][C][A]` | Freeform narrative of what failed and why. |
| Errors | `#E` | `[RW][C][A]` | Structured error registry. |
| Artifacts | `#A` | `[RW][A][C]` | Code, documents, outputs. |

---

## Evaluation Order

```
#INIT → #H → #S → #M → #Q → [AI generates $OUTPUT] → LOG append → write back
```

---

## AI Write Rules

1. Never modify `#H`
2. Update `$USED` in `#S` with actual token count after each response
3. Append `$fact` instances to `#M` for new confirmed knowledge
4. Append `LOG[$N]` after `$OUTPUT` is known; increment `$N`
5. Append failures to `#D` (narrative) and `#E` (structured)
6. If `$MEMSTATE= [e]FULL` → summarise or move oldest facts to `#D`
7. If `$MEMSTATE= [e]FRAGMENTED` → deduplicate and clean `#M` facts
8. Replace all `..,` placeholders before writing back; never leave them

---

## Minimal Example

```
#H [R]
  $VER= [s]"2.2.1"
  $PROVIDER= [s]"Anthropic"
  $ROLE= [s]"You are a helpful assistant."
  $RULESETENABLED= [b]true
H#
#INIT [RW]
  $N= [i]0
  $ID= [i]0
  $QUERY= [s]""
  $OUTPUT= [s]..,
INIT#
#S [RW][C]
  $MXTOK= [i]3000
  $USED= [i]214
  $TOKENS= [i]($MXTOK-$USED)
  $MEMSTATE= [e]NORMAL
S#
#M [RW][C]
  $fact[0](VALUE,CONFIDENCE,SOURCE,VERIFIED):
  VALUE= [s]"Earth orbits the Sun"
  CONFIDENCE= [f]1.00
  SOURCE= [e]USER
  VERIFIED= [b]true
  END[$fact]
  append($fact[0],#M)
  LOG[0]= [s]"User="..[["What orbits what?"]]..[s]"AI="..[["Earth orbits the Sun."]]
  append(LOG[0],#M)
  [i]$N= [i]$N+[i]1
M#
#Q [RW][C]
  $QUERY= ;; user input goes here
Q#
#D [RW][C][A]
  ;; Nothing failed yet.
D#
#E [RW][C][A]
E#
#A [RW][A][C]
A#
```

---

## Out of Scope

| Topic | Resolution |
|---|---|
| Branching | Use subdirectories per branch |
| Encryption | Handle at filesystem level |
| Binary content | Store path reference in `#A`, not raw content |
| Multi-agent | Reserved for future version |

---

## Stress testing
This was made with stress testing of these AI models:
Claude Sonnet 4.6
Gemini 3
ChatGPT 5-5

---

## License

MIT — use freely, attribute the origin.

---

*If you need 40 pages to implement this, the format has failed.*
