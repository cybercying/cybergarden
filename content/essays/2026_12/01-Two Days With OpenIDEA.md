---
created: 2026-12-19T14:40
updated: 2026-12-19T14:45
title: "Two Days with OpenIDEA: When AI Software Clone Stops Looking Like Slop"
---
A couple of weeks ago I saw news that JetBrains—the company behind many of my favorite IDEs—is cutting people down. Around the same time, there were stories about free Adobe clones released by a single developer using AI months ago. My first reaction was: okay, the AI offensive against software companies looks serious, but how legit is it really? Critics said those clones were only about 30% functional compared to the originals. Thirty percent probably covers most people's daily usage of any software, and that alone is enough to dent the revenue stream of a serious company—yet it still felt more like a nuisance than an existential replacement.

That understanding changed radically two days ago, when I stumbled onto **OpenIDEA** via a random YouTube recommendation.

## Hardware Reality, RustRover, and Zed

If you look at how I've been working in Rust, the friction has been obvious for a while. I've been torn between RustRover and Zed. RustRover is genuinely good in concept, but it just can't handle a project of reasonable size. Maybe my workstation is a bit old—a 2012 machine—but it still runs most games fine because it was top-tier hardware when bought, with 32GB of RAM. Back then that was monster-class gear, and it _should_ still run serious software without drama. Mostly it does—right up until you encounter RustRover.

To me, RustRover is a huge resource hog. Expecting it to behave normally only works on toy projects with maybe fewer than 10 files. Once you pull in dependent crates that do real work, like the `windows` crates, it doesn't behave as anyone would expect. That's why I moved to Zed. To be honest, Zed never felt like it put the IDE part of the job first. The Zed team seems far more interested in proving GPUI is the next generation of GUI development than in delivering a deep IDE experience. For a veteran engineer, the learning curve is horrible. Still, to keep a reasonably functioning IDE alive inside my working environment, I didn't have much choice but to adapt to its oversimplified design ideology.

## What Changed in 48 Hours

Installing OpenIDEA changed the math completely. It isn't even at 1.0 yet, and it _already outperforms_ JetBrains in ways that are hard to put into words. From what I gather, this single IDE is aiming to replace the whole lineup of language-specific JetBrains products. I haven't stress-tested every language yet, so I'm extrapolating from Rust—but the impression is hard to ignore.

A major flaw in Zed's minimalism is that it lacks basic refactoring functions. For a strongly typed, strictly idiomatic language like Rust, refactoring—even without AI—should be non-negotiable. Moving a module ought to be a piece of cake, yet those workflows are missing from Zed. In OpenIDEA, they're there. I wouldn't call it 100% of RustRover yet, but easily over 95%, which is more than enough. Worse—or better—is the performance: it feels like it uses even less RAM than Zed. How is that even possible?

I've only had it for two days, which is nowhere near enough for a final verdict. Still, zero crashes and roughly 99.9% of advertised behavior out of the box makes me seriously worried about the future of JetBrains—and honestly, all software companies built on similar economics.

## Clones, "HuaLongAI," and a Different Kind of Leverage

It's obvious to me that OpenIDEA is not some result of creative work but merely a clone work done by AI. At its main GitHub page, it says it's backed by a Chinese AI company, "HuaLongAI." But the level of sophistication and stability is already beyond what we would have called an AI-slop. I mean, I just can't say it's a slop anywhere. It's already a masterpiece at this early stage of development. 

It reminds me that Trump always says that "the Chinese are stealing our IP" or something like that. But does Chinese really _steal_ anything? Maybe it's time to reconsider that position. Maybe it's the Communist's strategy of attacking the US from a whole new perspective. I mean, instead of offering some cheap products from its mountain-side factory, they're now distributing software products with the level of sophistication that out-right pushed the original ones out of the market. 

Isn't that something we should really worry about?
