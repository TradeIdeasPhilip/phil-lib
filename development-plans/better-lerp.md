Claude Code's suggestion from another project:

> How you write lerp matters:
>
> a + t _ (b - a) doesn't always give exactly b at t = 1.
> a _ (1 - t) + b \* t always gives exactly a at 0 and exactly b at 1.
> Check which form makeLinear in phil-lib uses before relying on it.
>
> This works the same when looping backwards or ending at 0: the endpoints are exact because they're inputs, not results.

This one's bothered me for a while and now that I know the _right_ way to do it, we should change `lerp()` and `makeLinear()` and possibly `makeBoundedLinear()` to work this way.
