Three modules shape how your voice sounds: a reverb, an echo and an EQ.
Each is a module of its own: enable the ones your table wants. They run
in your browser, and no audio leaves it for them.

Each player turns them on and sets them in the
[Audio mixer](Audio-Mixer). The dock offers only noise cancellation, so
without the mixer these effects are reachable only from the core's API,
for macros and other modules.

## Reverb

`modular-av-audio-reverb`: a hall, a cave, a cathedral. It starts on a
send, beside your voice, so it rings on after you stop speaking without
holding the voice gate open.

```
https://raw.githubusercontent.com/Affid/modular-av/manifests/modular-av-audio-reverb/module.json
```

| Setting    | Range        | Starts at |
| ---------- | ------------ | --------- |
| Decay      | 0.3 s to 3 s | 1.5 s     |
| Brightness | 0% to 100%   | 50%       |

It takes about 1% of a core while you speak, and next to nothing in
silence.

## Echo

`modular-av-audio-echo`: a canyon, a distant call, a spirit. It starts on
a send too, so the repeats carry on after you stop speaking.

```
https://raw.githubusercontent.com/Affid/modular-av/manifests/modular-av-audio-echo/module.json
```

| Setting | Range           | Starts at |
| ------- | --------------- | --------- |
| Time    | 50 ms to 600 ms | 300 ms    |
| Decay   | 0.3 s to 3 s    | 1.5 s     |

Decay is how long the repeats take to die away. A decay no longer than
the time gives one repeat.

## EQ

`modular-av-audio-eq`: a three band equalizer. Warm your voice up, thin
it out, or take the edge off a harsh microphone. It starts before the
voice gate and uses the browser's own filters, so it takes next to
nothing.

```
https://raw.githubusercontent.com/Affid/modular-av/manifests/modular-av-audio-eq/module.json
```

| Band | Where        | Range           | Starts at |
| ---- | ------------ | --------------- | --------- |
| Low  | Below 200 Hz | -12 dB to 12 dB | 0 dB      |
| Mid  | Around 1 kHz | -12 dB to 12 dB | 0 dB      |
| High | Above 4 kHz  | -12 dB to 12 dB | 0 dB      |

## If one stops working

You are heard without it, and the mixer says it failed. Turn it off and
on again in the mixer.
