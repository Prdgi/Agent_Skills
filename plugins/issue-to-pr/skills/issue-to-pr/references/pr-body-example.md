<!-- An example PR body built by the rules in pr-body.md, from nlohmann/json#6262. Shape only: never copy its content. -->

- <details><summary><strong>About 2× faster JSON pointer inserts into <code>ordered_json</code>.</strong></summary>

  `unflatten()` and `operator[](json_pointer)` no longer search a second time for a key the lookup has already missed. With 2,000 keys, `unflatten()` goes from 17.91 ms to 9.65 ms.

  </details>
- <details><summary><strong>No public API or ABI change.</strong></summary>

  The fix is one private helper in `json_pointer.hpp`. No public declaration, signature or type layout changes.

  </details>
- <details><summary><strong>Output is unchanged.</strong></summary>

  Inserting into non-empty objects keeps the order and never duplicates a key, and malformed pointers and throwing inserts leave the object as it was.

  </details>

Closes #6242

This was opened deliberately as a comparison with #6244, which fixes the same issue and is already in review, while testing an issue-to-PR workflow in Claude Code. I'm happy for it to be closed in favour of #6244; credit belongs with @jarchit27.

<details>
<summary>Comparison with #6244</summary>

- This PR adds one helper; #6244 adds three overload sets. `json_pointer.hpp`: +49/−9 here, +67/−10 in #6244.
- Only this PR constrains the fast path to bidirectional iterators, and only this PR has a test that fails on `develop`.
- Speed is the same within 0.2% on every benchmark below.
</details>

### Why and what

**Why:** when a JSON pointer inserts a key that isn't there, the lookup searches for it, misses, and then `emplace()` searches for it again before inserting. For `ordered_map` both searches are linear, so `unflatten()` and `operator[](json_pointer)` do twice the work they need to on `ordered_json`.

**What:**
- `include/nlohmann/detail/json_pointer.hpp`: a private helper, `object_emplace_missing()`, appends a key the lookup missed with `emplace_new_key()`, without searching again. `object_add()` and the pointer walk use it; other object types keep using `emplace()`.
- `tests/src/unit-ordered_json.cpp`: the tests below.
- `single_include/nlohmann/json.hpp`: the same change.

### Tests written first

- `JSON pointers insert missing keys into ordered_map without searching twice`: counts searches through a test-only `ordered_map` subclass, in four sections (one reference token, more than one, into a non-empty nested object, and `unflatten()`). On `develop` (a3e89e5) every section fails, with 31 or 32 extra searches (`CHECK( 32 == 0 )`).
- `JSON pointers insert into non-empty ordered_json objects`: order, growth, an empty key, a malformed pointer, and a throw after the key was appended. These pass on `develop` too: they pin today's behaviour so the change can't alter it.

### Decisions worth a look

1. <details><summary><strong><code>unflatten()</code>'s fallback now goes through <code>object_add()</code> instead of <code>basic_json::operator[]</code>.</strong></summary>

   - Evidence: the `unflatten()` section of the search-count test fails on `develop` with 31 extra searches and passes with this change.
   - Notes: this changes the body of an existing overload, not its signature.
   - Rejected: a separate overload, as #6244 adds. It adds code without changing behaviour.

   </details>
2. <details><summary><strong>The fast path is chosen by whether the object type has <code>emplace_new_key()</code>, not by its type.</strong></summary>

   - Evidence: the search-count test uses an `ordered_map` subclass and gets the fast path; a separate test covers `ordered_json` itself.
   - Notes: it assumes such a type appends at the end and that a key its `find()` misses is absent, as the helper's comment documents. A custom type that breaks this could end up with duplicate keys. `fifo_map` and other types keep using `emplace()`.
   - Rejected: restricting it to `nlohmann::ordered_map`, which would make subclasses behave differently from the type they extend.

   </details>
3. <details><summary><strong>The fast path requires bidirectional iterators.</strong></summary>

   - Evidence: the helper returns `std::prev(members.end())`, and `std::prev` is unconstrained.
   - Rejected: no constraint. A type with forward-only iterators would then fail to compile or misbehave, instead of falling back to `emplace()`.

   </details>
4. <details><summary><strong>Searches are counted through a test-only <code>ordered_map</code> subclass.</strong></summary>

   - Evidence: on `develop` all four sections fail; with this change they pass.
   - Notes: `ordered_json` takes the same code path, but a test can't count its searches.
   - Rejected: checking output only. Output is identical on `develop`, so such a test would pass without the fix.

   </details>
5. <details><summary><strong><code>single_include/nlohmann/json.hpp</code> was edited by hand.</strong></summary>

   - Notes: `make amalgamate` needs astyle 3.4.13, which needs Python 3.10+, and that wasn't available locally. The amalgamation check in CI is the one to trust.

   </details>

### PR checklist

- [x] The changes are described in detail, both the what and why.
- [x] If applicable, an [existing issue](https://github.com/nlohmann/json/issues) is referenced.
- [ ] If applicable, a fixed [OSS-Fuzz](https://issues.oss-fuzz.com) issue is referenced as `OSS-Fuzz: <id>` (see [fuzz testing](https://github.com/nlohmann/json/blob/develop/tests/fuzzing.md#handling-oss-fuzz-reports)).
- [ ] The [Code coverage](https://coveralls.io/github/nlohmann/json) remained at 100%. A test case for every new line of code.
- [ ] If applicable, the [documentation](https://json.nlohmann.me) is updated.
- [ ] The source code is amalgamated by running `make amalgamate`. (Edited by hand instead; see decision 5.)

<details>
<summary>Calculated acceptance criteria</summary>

| # | Criterion | Verified by | What the verification establishes | Result |
|---|---|---|---|---|
| 1 | `operator[](json_pointer)` with one reference token doesn't search again for a missing key | search-count test, "one reference token" | 0 second searches for 32 inserts, on the test subclass | Met for the subclass; `ordered_json` shares the path, but its searches can't be counted |
| 2 | The same with more than one reference token | search-count test, "more than one" and "into a non-empty nested object" | 0 second searches, on the test subclass | As for 1 |
| 3 | `unflatten()` doesn't search again for a missing key | search-count test, "unflatten" | 0 second searches for 31 keys, on the test subclass | As for 1 |
| 4 | Inserting into a non-empty object keeps the order and doesn't duplicate keys | "keeps the order and does not duplicate existing keys", "while the object grows" | `dump()` output and sizes after inserts into existing objects | Met |
| 5 | `fifo_map` behaviour is unchanged | existing `fifo_map` tests | the existing tests pass unchanged | Met |
| 6 | Inserting through JSON pointers into `ordered_json` is about 2× faster | Benchmark below | 42–50% less time, on one machine with g++ | Met on that setup; not measured on other compilers or platforms |
| 7 | A malformed pointer inserts nothing | "a malformed pointer is rejected before anything is inserted" | the pointer is rejected before the object is touched | Met |
| 8 | A throw after a key is appended leaves the object unchanged | "a throw after the key was appended leaves the object unchanged" | the object equals its earlier value, and the key is absent | Met |
</details>

<details>
<summary>Behaviours addressed</summary>

| Behaviour | From issue | Verified by | Main files |
|---|---|---|---|
| A key that a JSON pointer lookup misses is appended to an `ordered_map` without a second search, with one reference token, with more than one, and in `unflatten()`. Output is unchanged. | #6242 | the two tests under "Tests written first" | `json_pointer.hpp`, `single_include/nlohmann/json.hpp`, `unit-ordered_json.cpp` |
</details>

### Benchmark

g++ 16.2 (MSYS2, Windows x64), `-O2 -std=c++17 -falign-functions=64 -falign-loops=64`; each figure is the median of 9 interleaved runs.

| `ordered_json` | develop | this PR | #6244 |
|---|---|---|---|
| `unflatten()`, 2,000 keys | 17.91 ms | 9.65 ms | 9.65 ms |
| `operator[](json_pointer)`, 2,000 missing keys | 16.47 ms | 8.43 ms | 8.42 ms |
| `operator[](json_pointer)`, 1,000 nested | 4.02 ms | 2.12 ms | 2.12 ms |
| 500 existing keys ×20 (control) | 10.21 ms | 10.22 ms | 10.20 ms |

<details>
<summary>Plain <code>json</code> controls and default alignment</summary>

Plain `json` (`std::map`) is not on the changed path. Its controls moved by the same amount with both PRs, which points to code layout rather than either change:

| `json` (control) | develop | this PR | #6244 |
|---|---|---|---|
| `unflatten()`, 2,000 keys | 0.79 ms | 0.83 ms | 0.83 ms |
| 2,000 missing keys | 0.53 ms | 0.57 ms | 0.57 ms |
| 1,000 nested | 0.52 ms | 0.53 ms | 0.52 ms |
| 500 existing keys ×20 | 0.86 ms | 0.87 ms | 0.87 ms |

With default alignment, this PR against `develop`: `unflatten()` 17.90 → 9.65 ms, missing keys 16.48 → 9.44 ms, nested 4.03 → 2.04 ms. The existing-keys control was 12% slower (10.22 → 11.48 ms), which disappears with fixed alignment, so it's also put down to layout.
</details>

### Candidate issues

- <details><summary><strong>Document <code>emplace_new_key()</code> in <code>ordered_map.md</code></strong></summary>

  - Concern: the `ordered_map` reference page lists its members but leaves out `emplace_new_key()`, which this PR's fast path relies on.
  - Evidence: `docs/mkdocs/docs/api/ordered_map.md` has no entry for it, while `include/nlohmann/ordered_map.hpp` defines it.

  </details>
