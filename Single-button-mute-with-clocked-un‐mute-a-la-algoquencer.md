# Introduction
Low on buttons and want the `[algoquencer]`'s timesynced unmute behavior?

This snippet does the same, but with a single button, and works with `selects` as well.

## Firmware requirements
This patch requires at least `blue-3` to run on your DROID setup.

To use with droid versions older than blue-3, you have to use a mixer to manage
your LED.

# Requirements
It requires a longer clock, such as the one from the algoquencer `startofbar`
output for the unmute, and a regular clock for the mute.

The mute state is translated into a inverted state: `_MUTE` is **1** when not
muted to allow you to multiply an output signal with this to mute it.

# Snippet    
```

# This is a tempo-synced LFO, and will be used to make your unmute LED blink.
[lfo]
    taptempo = _CLOCK
    level = 1
    square = _UNMUTE_SIGNAL


[button]
    select = _LAYER
    states = 2
    button = B1.1
    output = _MUTE_STATE

[switch]
    input1 = _BARCLOCK
    input2 = _CLOCK
    offset = _MUTE_STATE
    output1 = _CLOCK_QUEUE

[queue]
    input = _MUTE_STATE
    clock = _CLOCK_QUEUE
    output1 = _IS_MUTED

[copy]
    input = -1 * _IS_MUTED + 1
    output = _MUTE

[compare]
    input = _MUTE_STATE
    compare = _IS_MUTED
    ifequal = 0
    else = 1
    output = _STATE_TRANSITION

[copy]
    input = -1 * _STATE_TRANSITION + 1
    output = _STATE_CONVERGED

[select]
    input = _UNMUTE_SIGNAL
    select = _STATE_TRANSITION * _LAYER
    output = L1.1

[select]
    input = _MUTE_STATE
    select = _STATE_CONVERGED * _LAYER
    output = L1.1

```

Category: General