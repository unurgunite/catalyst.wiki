# Catalyst Rules

Static performance analysis for **Crystal**. Detect allocation anti-patterns,
algorithmic complexity issues, and resource leaks before they reach production.

## Quick links

- [Installation](https://github.com/unurgunite/catalyst#installation)
- [Usage](https://github.com/unurgunite/catalyst#usage)
- [`catalyst --list-rules`](https://github.com/unurgunite/catalyst#usage)

## Rules

**44 rules.** Numbers are not contiguous: CAT-019, 024, 036, 040, 044, 046,
047 and 048 were removed, and their numbers stay retired so an old `ignore` entry
still means what it did.

`opt-in` marks a rule that is off by default. Enable one for a single run with
`--rules <ID>`, or permanently with `rules: {<ID>: {enabled: true}}`.

<details>
<summary><b>Array & Enumerable</b> (10 rules)</summary>

| ID | Rule | Severity | Auto-fix |
|---|---|---|---|
| CAT-001 | [sort.first -> min/max](CAT-001) | warning | yes |
| CAT-002 | [map{}.sum -> sum{}](CAT-002) | warning | yes |
| CAT-003 | [select + reject -> partition](CAT-003) | warning | no |
| CAT-004 | [Array#include? -> Set](CAT-004) | warning | no |
| CAT-005 | [shift/unshift -> Deque](CAT-005) | warning | no |
| CAT-007 | [reverse.each -> reverse_each](CAT-007) | info | yes |
| CAT-008 | [select.first/last -> find](CAT-008) | warning | yes |
| CAT-022 | [shuffle.first -> sample](CAT-022) | warning | no |
| CAT-033 | [select.map -> single-pass](CAT-033) | info | no |
| CAT-034 | [each_with_index.map -> map_with_index](CAT-034) | info | no |
</details>

<details>
<summary><b>Hash</b> (5 rules)</summary>

| ID | Rule | Severity | Auto-fix |
|---|---|---|---|
| CAT-006 | [hash.keys.each -> each_key](CAT-006) | warning | yes |
| CAT-009 | [group_by -> counter hash](CAT-009) | warning | no |
| CAT-021 | [values.each -> each_value](CAT-021) | warning | no |
| CAT-030 | [keys.includes? -> has_key?](CAT-030) | info | no |
| CAT-031 | [values.includes? -> has_value?](CAT-031) | info | no |
</details>

<details>
<summary><b>String</b> (7 rules)</summary>

| ID | Rule | Severity | Auto-fix |
|---|---|---|---|
| CAT-010 | [String#+ in loop -> String.build](CAT-010) | warning | no |
| CAT-011 | [Multi-pass gsub](CAT-011) | info | no |
| CAT-018 | [match -> matches?](CAT-018) | info | yes |
| CAT-023 | [includes? -> char comparison](CAT-023) | info | no |
| CAT-032 | [split.first -> split_limit](CAT-032) | info | no |
| CAT-035 | [split("") -> each_char](CAT-035) | info | no |
| CAT-039 | [Regex.new in method -> constant](CAT-039) | info | yes |
</details>

<details>
<summary><b>Resource & IO</b> (8 rules)</summary>

| ID | Rule | Severity | Auto-fix |
|---|---|---|---|
| CAT-013 | [TCPSocket leak](CAT-013) | error | no |
| CAT-014 | [File.read -> streaming](CAT-014) | warning (opt-in) | no |
| CAT-020 | [IO::Memory -> String.build](CAT-020) | info | no |
| CAT-025 | [File.open leak](CAT-025) | info | no |
| CAT-026 | [Dir.open leak](CAT-026) | warning | no |
| CAT-027 | [Tempfile leak](CAT-027) | warning | no |
| CAT-028 | [HTTP::Client leak](CAT-028) | warning | no |
| CAT-029 | [DB.open leak](CAT-029) | warning | no |
</details>

<details>
<summary><b>Type & Serialization</b> (3 rules)</summary>

| ID | Rule | Severity | Auto-fix |
|---|---|---|---|
| CAT-012 | [JSON.parse -> Serializable](CAT-012) | warning | no |
| CAT-015 | [Struct vs Class](CAT-015) | info (opt-in) | no |
| CAT-016 | [Large union types](CAT-016) | info | no |
</details>

<details>
<summary><b>Error handling</b> (1 rule)</summary>

| ID | Rule | Severity | Auto-fix |
|---|---|---|---|
| CAT-045 | [raise -> Union return](CAT-045) | info (opt-in) | no |
</details>

<details>
<summary><b>Performance & Idiom</b> (6 rules)</summary>

| ID | Rule | Severity | Auto-fix |
|---|---|---|---|
| CAT-017 | [Time.local -> Time.utc](CAT-017) | info (opt-in) | no |
| CAT-037 | [Logging block form](CAT-037) | info | no |
| CAT-038 | [Capacity hints](CAT-038) | info (opt-in) | no |
| CAT-041 | [Parse -> constant](CAT-041) | info | no |
| CAT-042 | [sleep(0) -> Fiber.yield](CAT-042) | info | no |
| CAT-043 | [Random.new reuse](CAT-043) | info | no |
</details>

<details>
<summary><b>Concurrency</b> (4 rules)</summary>

| ID | Rule | Severity | Auto-fix |
|---|---|---|---|
| CAT-049 | [Thread.new -> spawn](CAT-049) | info (opt-in) | no |
| CAT-050 | [Fiber.new -> spawn](CAT-050) | info | no |
| CAT-051 | [Fiber fan-out bound](CAT-051) | warning | no |
| CAT-052 | [Blocking calls in spawn](CAT-052) | warning | no |
</details>

---

**44 rules** | [`catalyst --list-rules`](https://github.com/unurgunite/catalyst#usage)
