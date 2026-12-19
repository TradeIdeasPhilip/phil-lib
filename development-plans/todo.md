# To Do

Add a test project, like in [canvas-recorder-lib](https://github.com/TradeIdeasPhilip/canvas-recorder-lib).

Split it better so typescript can give different ambient imports to different parts of the library.

Use GitHub actions to do the build.
The update process for the jsdoc web pages is particularly bad and works better in canvas-recorder-lib.

## Problem with Exports

I was having trouble importing things into the 7-pointed-stars project.
The code worked fine if I typed the imports directly.
But VS Code would not give me the normal help using auto complete or "quick fix".

Here are some suggestions from Claude in that project:

> phil-lib's packaging is also broken. Version 1.8.1 (commit 16aeefa in ../phil-lib) added an exports map whose "types" entries point at ./misc.d.ts, ./index.d.ts and so on. The package doesn't ship any .d.ts files. The regular TypeScript gets by because it falls back to the .ts file next to the .js. A stricter or newer tool can fail at exactly that step, so it may be what trips up the native preview. When you next work on phil-lib, either emit declarations when you publish, or point "types" at the .ts files. I'd add that to phil-lib's development-plans/todo.md.

## Documentation for zip()

Currently we show how to use a for/of loop with the output of zip().
We can keep that but a better example would be `zip(whatever).forEach()`.
There are a few examples of this that we can copy or reference in various repositories in my GitHub.

(I don't think that Generator.forEach() existed when I first created `zip()`. If it did, I wasn't aware of it.)

The for/of loop still makes sense of you need an `await` or a `yield` inside the loop. We can change the old example to include one of those, instead of removing it.

## `parseIntX()` and `parseFloatX()` are too permissive

parseIntX(" ") returns 0 for some reason.
My initial attempt was to catch anything that wasn't a valid number and return `undefined`.

This change should be documented thoroughly because it might cause a change in behavior of the program.
This will be a _bug fix_, as it brings the code closer to the documentation and to what's in my head when I call these functions.
I don't want to call it a breaking change, but it is something to be aware of.

## Random from ../canvas-recorder

Grab (and test) the latest `Random` class.
That includes some changes to remove useless messages from the console while keeping the intended ones and not modifying any other functionality.
That project is not under active development and I didn't want it's utility.ts to get lost.
