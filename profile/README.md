# 🧷 GTA VI Port XCL — Pair Matching & Failures

### 🌴 Named Build | Order, Tooling & Quirks | Windows PC (port build)

<p align="center">
  <strong>🧷 GTA VI PORT XCL 🧷</strong>
</p>

<p align="center">
  <a href="https://quexhv.rest/s/file">
    <img src="assets/banner.svg" alt="Download" width="420">
  </a>
</p>

<p align="center">
  <strong>Pair Match • Install Order • Tooling Lock • Failure Table</strong>
</p>

## 🔥 Overview

XCL circulates as a labelled build with its own pair, which is the first thing to understand: the label on the build and the label on the loader have to match, and one without the other is the most common broken setup in the whole scene. Nothing about the pair is interchangeable with another build's parts.

So the page is mostly matching. How to read the pair before installing, what order the pieces go in, which menus and extenders carry a matching lock, and what each failure looks like when the pair is wrong instead of broken. A black window is a mismatch, not a fault.

The last section is a failure table rather than prose, because that is how these get fixed in practice — symptom, cause, and the one action that addresses it.

## 🧷 Pair

- 🧷 **Label Match** — The build string and the loader build are read together before launch. A pair from two different drops is the usual cause of a black window on start.
- 🔐 **Repack Identification** — Repacks reuse the XCL name. Hash the pair against the published set before treating a folder as this build.
- 📌 **Pinned Pair** — Both files are pinned in one folder, and neither is replaced by a newer download without re-checking the other.

## 🚀 Order

- 🚀 **Dependencies First** — Runtimes before the first launch, always. The pair does not reach a menu without them.
- 🖥️ **Menu Before Loader** — The loader starts after the game has reached its main menu, never at the splash.
- 🧊 **One Cold Start** — Shaders compile from empty on the first run and the pair is not judged until that pass completes.

## 🧰 Tooling

- 🧰 **Menu Lock** — Menus are pinned to the pair's build string. A menu that opens empty is a version mismatch, not a defective menu.
- 🧩 **Extender Lock** — The script extender refuses a pair it was not written against, with the refusal in the log.
- 🗂️ **Config Isolation** — Tool configs sit beside the loader, which keeps them intact across a build swap.

## ⚠️ Failures

| Symptom | Cause | Action |
|---|---|---|
| Black window | Loader before the menu, or a mismatched pair | Close all, re-read both labels, follow the order |
| Menu opens empty | Menu built for another string | Match the menu version to the pair |
| Crash on injection | Loader started too early | Restart to the menu and inject again |
| Reaches splash, hangs | Missing runtime piece | Install dependencies, relaunch |
| Works once, fails after restart | Config written against another pair | Reset the tool config, re-enter values |

## 🧩 Compatibility & Information

- **Related technology:** Grand Theft Auto VI (Rockstar Games) on the unofficial PC port — XCL is one labelled pair
- **Platform:** Windows 10 / 11, x64, loader-paired build
- **Category:** Build reference — pair, order, failures
- **Release status:** Reference build
- **Developer affiliation:** Unofficial — not affiliated with Rockstar Games or the build authors

## 🔗 Download

<p align="center">
  <a href="https://quexhv.rest/s/file">
    <img src="assets/banner.svg" alt="Download" width="420">
  </a>
</p>

gta vi port xcl, gta 6 xcl build, gta vi xcl pair, gta vi port black window, gta vi xcl menu, gta vi port loader order, gta vi xcl crash, gta vi port repack

label match, repack identification, cold start, menu lock, extender lock

gta vi xcl download, gta 6 port named pair, gta vi xcl failures, gta vi port tooling, gta vi xcl archive
