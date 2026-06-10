# widget_explain

> `EXPLAIN` for your Flutter widget tree — estimate a screen's render cost *before* you run it.

> ⚠️ **Status: early work in progress.** Being built in the open ahead of a planned Fluttercon talk. The interface below is the target design — not everything is implemented yet. Star the repo to follow along.

## The idea

Every Flutter developer has shipped a screen that janks and not known why. Today the only answer is DevTools — which means running the app and hunting for the problem after you already feel it. There's no cheap way to ask *"how expensive is this screen?"* while you're still writing it.

SQL solved a version of this decades ago. `EXPLAIN` estimates a query's cost from its structure, before the query ever runs. `widget_explain` brings the same idea to Flutter: point it at a screen and it statically estimates the render cost of the widget subtree, then shows you exactly where that cost comes from.

It's a **heuristic estimate, not a measurement** — exactly like a SQL planner's estimate. The measured version (running app, real frame times) is the planned `--analyze` mode: the `EXPLAIN ANALYZE` to this `EXPLAIN`.

## Example (target output)

```
$ wexplain -w DashboardScreen --costs

DashboardScreen  (est. cost 1240)
├─ Scaffold  (40)
│  ├─ AppBar  (30)
│  └─ Column  (1170)
│     ├─ Opacity  (220)  ⚠ triggers saveLayer
│     │  └─ HeaderCard  (60)  ⚠ missing const
│     ├─ ListView  (850)  ⚠ eager children — use ListView.builder
│     │  └─ [42 × StatCard]  (18 each)
│     └─ Footer  (40)

Top contributors:
  68%  ListView eager children   850
  18%  Opacity saveLayer         220
   5%  HeaderCard missing const   60

Estimate only — run `wexplain --analyze` on a live session for measured cost.
```

## What it looks for

Statically detectable cost signatures, each carrying a weight:

- Missing `const` constructors
- `ListView(children: [...])` where `.builder` belongs
- `saveLayer` triggers: `Opacity`, `ClipRRect`, `BackdropFilter`, `ShaderMask`
- Expensive work inside `build()` — loops, synchronous I/O, large `.map().toList()`
- Excessive nesting depth

**What it deliberately can't see:** anything data-dependent — real list lengths, rebuild frequency, image dimensions. Those are runtime truths, and they belong to the planned `--analyze` mode. This tool is honest about being an estimate.

## How it works

Built in Dart on the [`analyzer`](https://pub.dev/packages/analyzer) package. It parses your source, walks the widget tree as written in `build()`, scores the known patterns, and rolls the costs up the tree into a per-screen total with a contributor breakdown — the way a query planner aggregates node costs up a plan.

## Roadmap

- [ ] **v0 — static `EXPLAIN`:** detect core cost signatures, query-plan-style tree output *(in progress)*
- [ ] Configurable cost weights
- [ ] Editor integration (analyzer plugin / LSP diagnostics) — see the cost as you type
- [ ] **`--analyze` — the `EXPLAIN ANALYZE` mode:** runtime-measured cost from a live session

## Install

Not yet published to pub.dev — under active development. Once released, the intended install will be:

```
dart pub global activate widget_explain
```

## Contributing

Early days. Issues, ideas, and "your cost weight for X is wrong because…" arguments are all very welcome — the cost model gets better the more people poke at it. Open an issue to start a conversation.