<!-- markframe:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/hero.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/hero-light.svg"/><img src="./brand/readme/hero.svg" width="100%" alt="snare -- Bounded OSA matching, zero external deps."/></picture>
</p>

<p align="center">
  <a href="#quick-start"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-quick-start.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-quick-start-light.svg"/><img src="./brand/readme/nav-quick-start.svg" alt="Quick Start"/></picture></a>&nbsp;
  <a href="#documentation"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-documentation.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-documentation-light.svg"/><img src="./brand/readme/nav-documentation.svg" alt="Documentation"/></picture></a>&nbsp;
  <a href="#layout"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-layout.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-layout-light.svg"/><img src="./brand/readme/nav-layout.svg" alt="Layout"/></picture></a>&nbsp;
  <a href="#notes"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-notes.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-notes-light.svg"/><img src="./brand/readme/nav-notes.svg" alt="Notes"/></picture></a>
</p>

<p align="center">
  <a href="#quick-start"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-fast-exact-edit-detection.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-fast-exact-edit-detection-light.svg"/><img src="./brand/readme/card-fast-exact-edit-detection.svg" width="48.8%" alt="Fast Exact Edit Detection"/></picture></a>&nbsp;
  <a href="#layout"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-bk-tree-domainset-weights.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-bk-tree-domainset-weights-light.svg"/><img src="./brand/readme/card-bk-tree-domainset-weights.svg" width="48.8%" alt="BK-Tree, DomainSet &amp; Weights"/></picture></a>
</p>

---
<!-- markframe:end -->

Edit-distance typosquat detection for Go — **build a `Set` over your targets, query
for the nearest within a small edit budget**, pure standard library, no
dependencies. snare *detects* typosquats — query → nearest target; it is the counter
to `twister`, which *generates* the look-alike domains to hunt for. It is the
edit-distance sibling of `ditto` — the same build-index-then-query shape,
Damerau-Levenshtein (OSA) instead of a locality-sensitive hash.

<!-- markframe:block:snare-pipeline:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/diagram-snare-pipeline.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/diagram-snare-pipeline-light.svg"/><img src="./brand/readme/diagram-snare-pipeline.svg" width="100%" alt="SNARE BUILD &amp; BOUNDED QUERY PIPELINE -- TARGETS → BUDGET → OSA DP → NEAREST"/></picture>
</p>
<!-- markframe:block:snare-pipeline:end -->

<!-- markframe:block:sec-quickstart:start -->
<a id="quick-start"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-quickstart.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-quickstart-light.svg"/><img src="./brand/readme/section-sec-quickstart.svg" width="100%" alt="01 -- Quick Start"/></picture>
</p>
<!-- markframe:block:sec-quickstart:end -->

```go
s := snare.New([]string{"paypal", "google", "amazon", "apple"})

s.Nearest("paypa1")  // ("paypal", 1, true)  — substitution l -> 1
s.Nearest("papyal")  // ("paypal", 1, true)  — adjacent transposition
s.Nearest("paypal")  // ("", 0, false)       — exact match is the target, not a squat
s.Nearest("paypal-secure") // ("", 0, false) — combosquat, far past the budget
```

```sh
go run ./app/snare near -t targets.txt paypa1 papyal   # nearest per query
printf 'paypa1\n' | go run ./app/snare near -t targets.txt   # queries on stdin
```

<!-- markframe:block:sec-docs:start -->
<a id="documentation"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-docs.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-docs-light.svg"/><img src="./brand/readme/section-sec-docs.svg" width="100%" alt="02 -- Documentation"/></picture>
</p>
<!-- markframe:block:sec-docs:end -->

- **Start here** — [docs/introduction.md](docs/introduction.md) ·
  [docs/executive-summary.md](docs/executive-summary.md)
- **Deep dive** — [docs/architecture.md](docs/architecture.md)
- **Operations** — [docs/userguide.md](docs/userguide.md)
- **Examples** — [example/README.md](example/README.md)

<!-- markframe:block:sec-layout:start -->
<a id="layout"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-layout.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-layout-light.svg"/><img src="./brand/readme/section-sec-layout.svg" width="100%" alt="03 -- Layout"/></picture>
</p>
<!-- markframe:block:sec-layout:end -->

| File | Purpose |
|---|---|
| [snare.go](snare.go) | `Set`, `New` (dedup + length buckets), `Nearest`, and the `kFor` length-relative budget policy |
| [distance.go](distance.go) | `editDistance` — bounded Damerau-Levenshtein (OSA) over runes; three-row DP with length and row-min prunes |
| [domainset.go](domainset.go) | v0.2 — `DomainSet.Check`: tld-swap (same label, other TLD) + typo detection over registrable domains |
| [weighted.go](weighted.go) | v0.2 — `NearestWeighted`: confusability-weighted OSA (caller-supplied per-class substitution cost) |
| [index.go](index.go) | v0.2 — `Set.Index`: a BK-tree for sublinear *exact* nearest lookup on a large target list |
| [doc.go](doc.go) | package doc — the name metaphor (detects, not generates) and the one-question scope |
| [app/snare/](app/snare/main.go) | the CLI — `near` (`-index`) · `domain` · `version` |

<!-- markframe:block:sec-notes:start -->
<a id="notes"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-notes.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-notes-light.svg"/><img src="./brand/readme/section-sec-notes.svg" width="100%" alt="04 -- Notes"/></picture>
</p>
<!-- markframe:block:sec-notes:end -->

- Go module `github.com/netstar-labs/snare`. **Standard library only** — no
  dependencies. Build standalone with `GOWORK=off`.
- snare normalizes nothing and knows no brands: it compares a raw query against a
  raw target list and returns nearest + distance. The caller normalizes (lowercase,
  eTLD+1, IDNA) and owns the target list; consumers wire it in a
  few lines.
- Combosquats (`paypal-secure`) and homoglyphs are out of scope by design — a
  different signal and a different metric; see
  [docs/architecture.md](docs/architecture.md) § "Deliberately out (YAGNI)".

---

<div align="center">

<sub>Visual modules rendered with [markframe](https://github.com/grassclaw/markframe)</sub>

</div>
