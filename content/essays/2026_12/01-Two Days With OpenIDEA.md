---
created: 2026-12-19T14:40
updated: 2026-12-19T18:58
title: "Two Days with OpenIDEA: When AI Software Clone Stops Looking Like Slop"
---
A couple of weeks ago I saw news that JetBrains—the company behind many of my favorite IDEs—is cutting people down. Around the same time, there were stories about free Adobe clones released by a single developer using AI months ago. My first reaction was: "Okay, the AI offensive against software companies looks serious, but how legit is it really?" Critics said those clones were only about 30% functional compared to the originals. Thirty percent probably covers most people's daily usage of any software, and that alone is enough to dent the revenue stream of a serious company—yet it still felt more like a nuisance than an existential replacement.

That understanding changed radically two days ago, when I stumbled onto **OpenIDEA** via a random YouTube recommendation.

## Hardware Reality, RustRover, and Zed

If you look at how I've been working in Rust, the friction has been obvious for a while. I've been torn between RustRover and Zed. RustRover is genuinely good in concept, but it just can't handle a project of a reasonable size. Maybe my workstation is a bit old—a 2012 machine—but it still runs most games fine because it was top-tier hardware when bought, with 32GB of RAM. Back then that was monster-class gear, and it _should_ still run serious software without drama. Mostly it does—right up until you encounter RustRover.

To me, RustRover is a huge resource hog. Expecting it to behave normally only works on toy projects with maybe fewer than 10 files. Once you pull in dependent crates that do real work, like the `windows` crates, it doesn't behave as anyone would expect. That's why I moved to Zed. To be honest, Zed never felt like putting the IDE part of the job first. The Zed team seems far more interested in proving GPUI is the next generation of GUI development than in delivering a deep IDE experience. For a veteran engineer, the learning curve is horrible. Still, to keep a reasonably functioning IDE alive inside my working environment, I didn't have much choice but to adapt to its oversimplified design ideology.

## What Changed in 48 Hours

Installing OpenIDEA changed the math completely. It isn't even at 1.0 yet, and it _already outperforms_ JetBrains in ways that are hard to put into words. From what I gather, this single IDE is aiming to replace the whole lineup of language-specific JetBrains products. I haven't stress-tested every language yet, but I imagine they'll give a similar impression to Rust, which is _exceedingly satisfactory_.

A major flaw in Zed's minimalism is that it lacks basic refactoring functions. For a strongly typed, strictly idiomatic language like Rust, refactoring—even without AI—should be non-negotiable. Moving a module ought to be a piece of cake, yet those workflows are missing from Zed. In OpenIDEA, they're all there. I wouldn't call it 100% of RustRover yet, but easily over 95%, which is more than enough. Worse—or better—is the performance: it feels like it uses even less RAM than Zed. How is that even possible?

I've only had it for two days, which is nowhere near enough for a final verdict. Still, zero crashes and roughly 99.9% of advertised behavior out of the box make me seriously worried about the future of JetBrains—and honestly, all software companies built on similar economics.

## Clones, "HuaLongAI," and a Different Kind of Leverage

It's obvious to me that OpenIDEA is not some result of creative work but merely a clone work done by AI. At its main GitHub page, it says it's backed by a Chinese AI company, "HuaLongAI." But the level of sophistication and stability is already beyond what we would have called an AI-slop. I mean, I just can't say it's a slop anywhere. It's already a masterpiece at this early stage of development. 

It reminds me that Trump always says that "the Chinese are stealing our IP" or something like that. But does Chinese really _steal_ anything? Maybe it's time to reconsider that position. Maybe it's the Communist's strategy of attacking the US from a whole new perspective. I mean, instead of offering some cheap products from its mountain-side factory, they're now distributing software products with the level of sophistication that out-right pushed the original ones out of the market. 

Isn't that something we should really worry about?

## Personal Conclusion about Commercial IDE Software

Leaving aside all industry-wide concerns and geopolitical perspectives, from my personal, somewhat selfish point of view, I would actually welcome the emergence of such a powerful tool. In the past, I had to use various different tools (albeit from the same vendor) to open projects for specific programming languages. For example, PyCharm for Python and IntelliJ for Java, etc. They look very similar but are slightly different. Also, they don't necessarily have the same version that is equivalent to the latest version (because of build reproducibility, I don't necessarily update to the latest version). This causes many nuanced problems.

Also, because of my concerns about using a software tool that knows my identity (requires sign-in) and has a lot of access to my work (my computer and source code), adopting the latest versions of JetBrains products has often become a serious showstopper for me because newer versions often require sign-in. So here comes the chance to throw all those _commercial software_ hassles out the window all at once.

I've always had a big problem with an IDE being commercial software. Because of business incentives, the software tends to lock you in and exploit you for profit whenever possible. Or maybe I just have a problem with commercial software in general or even the _concept of commerce_ itself. With my recent spiritual awakening, I no longer believe in the modern monetary system. But that's a topic for another day.