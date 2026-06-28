# Software Engineer's Refresher

A no-fluff refresher on the core competencies every backend-leaning software engineer is expected to keep sharp, written for people who are past the beginner stage and just need to knock the rust off.

It came out of a simple observation: you can spend two years buried in one codebase, get very good at that one thing, and quietly lose your edge on the fundamentals. Then a design review or an interview asks you to explain database isolation levels or reason about a system at 100x its current load, and you realize the knowledge went stale. This is the document for refilling that tank quickly.

## What's inside

The tutorial covers ten areas, each written as a refresher rather than an introduction:

1. **Programming Fundamentals** — the mental models (memory, mutability, closures, error handling) that outlast any syntax
2. **Data Structures** — picking the right container by reflex, and knowing the tradeoff you just made
3. **Algorithms** — the patterns worth recognizing, from two pointers to dynamic programming
4. **Databases** — indexes, transactions, normalization, and the ORM tax, which is the stuff most of us go years without revisiting
5. **APIs** — designing contracts that are hard to misuse and easy to evolve
6. **System Design** — making things survive too much traffic, too much data, and too many failures
7. **Testing** — writing tests that let you change code without fear
8. **Git** — understanding the graph underneath so the scary moments stop being scary
9. **Debugging** — the systematic search that beats randomly changing things every time
10. **Problem Solving** — the meta-skill the whole list is in service of

## Who it's for

Mid to senior engineers. The writing assumes you know how to ship software and have opinions about it. It skips the basics on purpose and spends its time on nuance, tradeoffs, gotchas, and the things that are easy to forget. If you're brand new to programming, this will move too fast and skip too much; a structured beginner course will serve you better first.

## How to use it

You don't need to read it in order. A few ways people find it useful:

- **Interview prep.** Skim all ten sections a week before, then go deep on system design and algorithms in the days before.
- **Targeted refresh.** Heading into a project heavy on one area? Read just that section. Each one stands on its own.
- **A periodic tune-up.** Reread the whole thing once or twice a year. Different parts land differently depending on what you've been working on.
- **A shared baseline.** Hand it to a team as a common reference for what "knowing the fundamentals" means, so reviews and mentoring have something to point at.

## Files

| File | What it is |
|------|------------|
| `tutorial.md` | The full refresher, all ten sections |
| `README.md` | This file |

Open `tutorial.md` in any Markdown viewer, or just read it as plain text. It renders nicely on GitHub or in any editor with Markdown preview.

## A note on philosophy

The source that inspired this made one point above all: stop worrying about which language is best. Everything here transfers across every language and stack. The fundamentals are the durable investment. Languages and frameworks come and go, and you'll learn three more before your career is over, but the ability to model data, design systems, and debug methodically pays off in all of them.

None of this is learned once and kept forever. It's kept sharp through use. Treat this as a sharpening stone, not a textbook.

## Contributing

If you spot something wrong, dated, or worth adding, change it. This is meant to be a living document. The best refresher is one that reflects how the work actually gets done, and that keeps shifting.
