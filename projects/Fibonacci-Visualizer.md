This is a renderer based on a [youtube video](https://www.youtube.com/watch?v=o1eLKODSCqw) that I thought was neat.

The basics are that you take some sequence (For example, the Fibonacci sequence), and evaluate it modulo some value. The resulting sequence has a period after which it repeats. You can visualize this sequence in a variety of ways, those of which I've implemented so far are listed below:

## Visualizers:
- Dreamcatcher: 

    This is the one most demonstrated in the video. It maps the values modulo `n` as points evenly spaced around a circle. The sequence is rendered as a path which starts at the first value and then traces a line to each value in the sequence in order.
- Angle Walk:

    This one isn't in the video at all. A path begins at `(0, 0)` and, for each value `x` in the sequence, steps one unit in a direction given by `(2 PI x) / n` resulting in angles evenly spaced around a circle. The path is scaled independently in the x and y axies to fit in the canvas.

    There are two versions of this visualizer which are _slightly_ different. As described above, this is the "Absolute" mode, whereas there is also a "Relative" mode. In "Relative" mode, each step is treated as a _change in ange_ from the previous step. 
- Square Walk:

    This is another walk, this one mentioned in the video. For a modulo of 0, the path steps forward. For odd values, it turns 90 degrees to the right and then steps forward, and for even values, it turns 90 degrees to the left and steps forward.

    This is implemented based on a description in the youtube video. I'm not _sure_ why 0 is treated as no-turn instead of being treated as a regular even value, but either way, it's neat.

## Generators:

In addition, this vizualizer supports more sequences than just the Fibonacci sequence, and allows you to change the "seed values". The "seed values" are jus the start of the sequence, so "0 1" will generate the Fibonacci sequence. The various generators are described below:

- Fibonacci

    Standard Fibonacci. `f(n) = f(n-2) + f(n-1)`
- Fibonacci +1
    
    There's probably a more mathematically correct name for this sequence, but I don't know it. `f(n) = f(n-2) + f(n-1) + 1`
- Sum of Three

    Similar to Fibonacci, but sums the previous three values. There's also probably a better name for this, but I'm no mathematician. `f(n) = f(n-3) + f(n-2) + f(n-1)`
- Triangle

    This one generates triangular numbers. `f(n) = f(n-1) + n`

## Bad Seed Values

It's also entirely possible to provide seed values which result in a sequence which never _really_ repeats. For example, if you do Fibonacci with a seed of `1 1 1` you'll get a modulo sequence which starts with `1 1 1`. You'll never see another `1 1 1` again, it's impossible, so how do we detect loops?

Well, if the seed is "Valid" in the generator you have selected, we can detect loops by when the modulo series repeats your whole seed value. If you provide a _bad_ seed array, we look for the same values as appear at the _end_ of the provided seed, which _can_ repeat eventually. For example, in the `1 1 1` example, we'll look for `1 1` since that will generate the same sequence going forward, (other than the leading 1).

(Strictly speaking, we can do a little better by just looking for the _first_ few values if the seed is valid, but I didn't implement that.)

[[Back to Project List|projects-list]]