# Statistics

> 🇰🇷 [한국어로 보기 (Read in Korean)](Statistics-ko)

Unifyl keeps a running count of what you actually do with it — bytes moved, files renamed, searches run — and shows it in one panel. Added in 1.6.0.

Every number is computed and stored **on your own Mac**. Nothing is uploaded, there is no account, and the panel says so at the bottom of its own window.

![Statistics](images/statistics.png)

---

## Table of Contents

- [Opening Statistics](#opening-statistics)
- [What Is Counted](#what-is-counted)
- [All Time vs This Month](#all-time-vs-this-month)
- [Turning Collection Off](#turning-collection-off)
- [Resetting the Numbers](#resetting-the-numbers)
- [Where the Data Lives](#where-the-data-lives)

---

## Opening Statistics

| Route | How |
|---|---|
| Menu | **Tools ▸ Statistics…** |
| Command Palette | `Cmd+Shift+P`, then type "Statistics" |

The panel is a sheet on the main window. **Close** or `Esc` dismisses it.

---

## What Is Counted

| Metric | Counts |
|---|---|
| **Data moved & copied** | Total bytes of every completed copy and move |
| **Files copied & moved** | Number of files, not operations — a 40-file copy counts 40 |
| **Files renamed** | Includes inline rename, Multi-Rename and AI Rename |
| **Files deleted** | Anything sent to the Trash or removed |
| **Archives handled** | ZIP archives created plus archives extracted |
| **Searches run** | Each run of **Advanced Search** or **Search File Contents** (the panel filter is not counted) |
| **Remote transfers** | Bytes of online-only cloud files downloaded when you open them. The card appears only once this is above zero |
| **With Unifyl** | Days since first launch — "Day 45" |

Failed operations are not counted. A copy or move that fails or is cancelled adds nothing to the counters.

---

## All Time vs This Month

The panel has two blocks. **All time** is the running total since first launch; **This month** is the current calendar month.

The store keeps one bucket per calendar month rather than a single counter, which is why the monthly figure can be read back without the all-time total having to be recomputed — and why a year-end summary is possible from data that was already there.

`Day 45` appears only under All time. There is no per-month equivalent.

---

## Turning Collection Off

**Settings ▸ General ▸ Collect usage statistics (local only)**

On by default. Turning it off stops new events from being recorded; numbers already collected stay until you reset them. The Statistics panel is still reachable with collection off — it simply stops moving.

---

## Resetting the Numbers

**Reset Statistics** at the top right of the panel asks for confirmation, then clears every monthly bucket, including past months and so the all-time totals. It cannot be undone, and there is no per-metric or per-month reset. The first-launch date is kept, so the **With Unifyl** day count carries on. The button is disabled while nothing has been recorded.

---

## Where the Data Lives

The counters are stored in Unifyl's own preferences under `unifyl.usageStats.*` — three keys: the monthly buckets, the first-launch date, and the collection toggle.

They travel with your preferences, so a new Mac restored from a backup carries the history over; a fresh install starts at Day 1 with everything at zero.

---

## See Also

- [Settings](Settings) — where the collection toggle lives
- [File Operations](File-Operations) — the operations being counted
- [Pro and Licensing](Pro-and-Licensing) — Statistics is available on the free tier
