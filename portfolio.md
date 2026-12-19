---
title: Recall
line: Code search in the terminal, across all my projects
language: Rust
status: active
featured: true
keywords: [rust, terminal, tui, daemon, watcher, code, search, memory, files]
source: https://github.com/Flame338/recall-tui
numbers:
  - value: 13.7×
    caption: faster indexing of a whole drive, from 1,286 to 17,614 files a second, with files Windows had already cached.
  - value: 3.9 KB
    caption: of RAM per indexed file. It was 25.7 KB.
  - value: ≈ 1 s
    caption: from saving a file to finding the change in results.
summary: Code search in the terminal, across every project on my machine. A background process watches the folders, so an edit shows up in results about a second after I save. Reopening a project only re-indexes the files that changed.
---

## What it is

Recall is code search in the terminal, across every project on my machine. It is written in Rust and calls LuxCore, my C++ search library, through its C API.

A scanner that respects .gitignore finds the files. A background process watches the project folders on Windows and keeps the index current, so an edit shows up in results about a second after I save. Each project's index is saved to disk, and reopening a project only re-indexes the files that changed.

I can search all my saved projects at once. Scripts can search from the command line and get the results as JSON.

![Recall searching two saved projects at once. While I type "fingerp", it suggests the rest of the word in grey. When I finish the misspelled word "fingerprnt", it matches "fingerprint" and lists 12 results across Recall and LuxCore, with the matching lines highlighted in the preview.](docs/portfolio/search.gif)

## The hard part

Indexing a whole drive used about 8% of the CPU on a 24-thread machine. My first measurement used files that Windows had already cached, so it missed the main limit. In a run on partly uncached files, less than one thread was busy, and the reader threads spent 96% of their time inside file reads. Going from 3 reader threads to 16 took indexing of uncached files from 894 to 3,616 files a second.

Cached files had a different limit, the work done on each file. Spreading that work over several threads and making LuxCore's index leaner took indexing of a cached drive from 1,286 to 17,614 files a second.

Memory was the second problem. After indexing a whole C: drive, Recall held 4.8 GB of RAM. I stopped keeping each file's full text in memory and changed how LuxCore stores words. RAM per indexed file went from 25.7 KB to 3.9 KB.

Recall also loaded every other saved project when it opened one. Now a saved project loads the first time a search includes it. The RAM those other projects took at open went from 884 MB to 0.4 MB.

## What still bothers me

I have built and tested Recall only on Windows. There is no CI yet, so nothing builds or tests it automatically.
