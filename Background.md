Years ago, I began making a language called [lin](https://github.com/molarmanful/lin). Initially a weekend mini-project, lin started out as an experiment in designing a language that:

- was easy to program in.
- was easy to implement.
- incorporated design patterns from both practical and esoteric languages that I liked.

After a few years of hiatus, I revisited lin with a fresh mindset, fleshing it out significantly. However, this draft implementation became rather cumbersome, and I found that I was being bogged down by the growing codebase. Thus, I decided to wipe the slate and reimplement lin using a new language.

At first, I began the reimplementation using F# - [flin](https://github.com/molarmanful/flin). Creating interpreters using functional languages can be wonderfully convenient; I found I was able to let F# handle the lower-level mechanics like GC while I focused on reasoning out the higher-level abstractions.