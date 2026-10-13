# Catalyst Rules

Static performance analysis for **Crystal**. Detect allocation anti-patterns, algorithmic complexity issues, and resource leaks before they reach production.

## Quick Links

- [Installation](https://github.com/unurgunite/catalyst?tab=readme-ov-file#installation)
- [Usage](https://github.com/unurgunite/catalyst?tab=readme-ov-file#usage)
- [`catalyst --list-rules`](https://github.com/unurgunite/catalyst?tab=readme-ov-file#usage)

## Categories

<details>
<summary><b>Array & Enumerable</b> (13 rules)</summary>

| ID | Rule | Severity | Fix |
|---|---|---|---|
| CAT-001 | [sort.first -> min/max](CAT-001) | warning | ✅ |
| CAT-002 | [map{}.sum -> sum{}](CAT-002) | warning | ✅ |
| CAT-003 | [select + reject -> partition](CAT-003) | warning | ❌ |
| CAT-004 | [Array#include? -> Set](CAT-004) | warning | ❌ |
| CAT-005 | [shift/unshift -> Deque](CAT-005) | warning | ❌ |
| CAT-007 | [reverse.each -> reverse_each](CAT-007) | info | ✅ |
| CAT-008 | [select.first/last -> find](CAT-008) | warning | ✅ |
| CAT-022 | [shuffle.first -> sample](CAT-022) | warning | ❌ |
| CAT-033 | [select.map -> single-pass](CAT-033) | info | ❌ |
| CAT-034 | [each_with_index.map -> map_with_index](CAT-034) | info | ❌ |
| CAT-046 | [reverse.reverse no-op](CAT-046) | info | ❌ |
| CAT-047 | [upcase/downcase no-op](CAT-047) | info | ❌ |
| CAT-048 | [puts to_s redundant](CAT-048) | info | ❌ |
</details>

<details>
<summary><b>Hash</b> (6 rules)</summary>

| ID | Rule | Severity | Fix |
|---|---|---|---|
| CAT-006 | [hash.keys.each -> each_key](CAT-006) | warning | ✅ |
| CAT-009 | [group_by -> counter hash](CAT-009) | warning | ❌ |
| CAT-021 | [values.each -> each_value](CAT-021) | warning | ❌ |
| CAT-024 | [keys/values.map -> each_kv](CAT-024) | warning | ❌ |
| CAT-030 | [keys.includes? -> has_key?](CAT-030) | info | ❌ |
| CAT-031 | [values.includes? -> has_value?](CAT-031) | info | ❌ |
</details>

<details>
<summary><b>String</b> (10 rules)</summary>

| ID | Rule | Severity | Fix |
|---|---|---|---|
| CAT-010 | [String#+ in loop -> String.build](CAT-010) | warning | ❌ |
| CAT-011 | [Multi-pass gsub](CAT-011) | info | ❌ |
| CAT-018 | [match -> matches?](CAT-018) | info | ✅ |
| CAT-023 | [includes? -> char comparison](CAT-023) | info | ❌ |
| CAT-032 | [split.first -> split_limit](CAT-032) | info | ❌ |
| CAT-035 | [split("") -> each_char](CAT-035) | info | ❌ |
| CAT-036 | [chars.each -> each_char](CAT-036) | info | ❌ |
| CAT-039 | [Regex.new -> constant](CAT-039) | info | ❌ |
| CAT-019 | [Regex.new in loop](CAT-019) | warning | ✅ |
| CAT-040 | [String.build for literals](CAT-040) | info | ❌ |
</details>

<details>
<summary><b>Resource & IO</b> (8 rules)</summary>

| ID | Rule | Severity | Fix |
|---|---|---|---|
| CAT-013 | [TCPSocket leak](CAT-013) | error | ❌ |
| CAT-014 | [File.read -> streaming](CAT-014) | warning | ❌ |
| CAT-020 | [IO::Memory -> pipe](CAT-020) | info | ❌ |
| CAT-025 | [File.open leak](CAT-025) | info | ❌ |
| CAT-026 | [Dir.open leak](CAT-026) | warning | ❌ |
| CAT-027 | [Tempfile leak](CAT-027) | warning | ❌ |
| CAT-028 | [HTTP::Client leak](CAT-028) | warning | ❌ |
| CAT-029 | [DB.open leak](CAT-029) | warning | ❌ |
</details>

<details>
<summary><b>Type & Serialization</b> (3 rules)</summary>

| ID | Rule | Severity | Fix |
|---|---|---|---|
| CAT-012 | [JSON.parse -> Serializable](CAT-012) | warning | ❌ |
| CAT-015 | [Struct vs Class](CAT-015) | info | ❌ |
| CAT-016 | [Large union types](CAT-016) | info | ❌ |
</details>

<details>
<summary><b>Error handling</b> (1 rule)</summary>

| ID | Rule | Severity | Fix |
|---|---|---|---|
| CAT-045 | [raise -> Union return](CAT-045) | info | ❌ |
</details>

<details>
<summary><b>Performance & Idiom</b> (9 rules)</summary>

| ID | Rule | Severity | Fix |
|---|---|---|---|
| CAT-017 | [Time.local -> Time.utc](CAT-017) | info | ❌ |
| CAT-037 | [Logging block form](CAT-037) | info | ❌ |
| CAT-038 | [Capacity hints](CAT-038) | info (opt-in, off by default) | ❌ |
| CAT-041 | [Parse -> constant](CAT-041) | info | ❌ |
| CAT-042 | [sleep(0) -> Fiber.yield](CAT-042) | info | ❌ |
| CAT-043 | [Random.new reuse](CAT-043) | info | ❌ |
| CAT-044 | [** -> Math.pow](CAT-044) | info | ❌ |
| CAT-049 | [Thread.new -> spawn](CAT-049) | info | ❌ |
| CAT-050 | [Fiber.new -> spawn](CAT-050) | info | ❌ |
</details>

<details>
<summary><b>Concurrency</b> (2 rules)</summary>

| ID | Rule | Severity | Fix |
|---|---|---|---|
| CAT-051 | [Fiber fan-out bound](CAT-051) | warning/info | ❌ |
| CAT-052 | [Blocking calls in spawn](CAT-052) | warning | ❌ |
</details>

---

**Total: 52 rules** | [`catalyst --list-rules`](https://github.com/unurgunite/catalyst?tab=readme-ov-file#usage)
