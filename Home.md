Modular A/V is voice and video for Foundry VTT (v14, and v13 from build
351), built from modules you pick: a core, the service your table talks
through, the look of the camera dock, effects for your microphone and
camera, and a mixer for your voice.

It reconnects by itself, never shows a state it isn't in (a mute that
isn't applied, a blur that isn't running), and keeps your server's secret
away from players.

![Four players' cameras scattered over Foundry's screen, each in a frame of twisted branches and ivy from the vines theme](images/dock-scattered-vines.png)

## Start here

- [Getting started](Getting-Started): install in one go with the starter
  set, or pick your own modules.
- [Choosing a service](Choosing-a-Service): peer to peer, LiveKit or
  Jitsi, and what each asks of you.
- [Module map](Module-Map): which module needs which, in one diagram.
- [Moving from LiveKit AVClient](Moving-from-LiveKit-AVClient): what
  comes along and what doesn't.

## The modules

| Module                      | What it does                                                     | Page                                     |
| --------------------------- | ---------------------------------------------------------------- | ---------------------------------------- |
| `modular-av`                | The core: needed by all the others                               | [Plan your modules](Plan-Your-Modules)   |
| `modular-av-p2p`            | Calls directly between browsers, for small tables                | [P2P](P2P)                               |
| `modular-av-livekit`        | Calls over LiveKit Cloud or your own LiveKit server              | [LiveKit](LiveKit)                       |
| `modular-av-jitsi`          | Calls over your own Jitsi Meet server                            | [Jitsi](Jitsi)                           |
| `modular-av-dock`           | The camera dock, voice panel and settings window                 | [Dock and themes](Dock-and-Themes)       |
| `modular-av-dock-vines`     | A theme for the dock: cameras framed in branches and ivy         | [Dock and themes](Dock-and-Themes)       |
| `modular-av-dock-scrolls`   | A theme for the dock: each camera in a scroll on a wizard's desk | [Dock and themes](Dock-and-Themes)       |
| `modular-av-dock-hides`     | A theme for the dock: each camera on a hide in a barbarian's hall | [Dock and themes](Dock-and-Themes)       |
| `modular-av-dock-plates`    | A theme for the dock: each camera in a plate of a fighter's harness | [Dock and themes](Dock-and-Themes)       |
| `modular-av-dock-mirrors`   | A theme for the dock: each camera held by spirit hands in a warlock's black mirror | [Dock and themes](Dock-and-Themes)       |
| `modular-av-dock-strongbox` | A theme for the dock: each camera a window in a rogue's locked box | [Dock and themes](Dock-and-Themes)       |
| `modular-av-dock-spaceship` | A theme for the dock: each camera a small CRT monitor in a cargo hauler's hold | [Dock and themes](Dock-and-Themes)       |
| `modular-av-mic-denoise`    | Noise cancellation: RNNoise, Speex or GTCRN                      | [Noise cancellation](Noise-Cancellation) |
| `modular-av-livekit-krisp`  | Adds LiveKit's Krisp to noise cancellation, on LiveKit Cloud     | [Noise cancellation](Noise-Cancellation) |
| `modular-av-audio-mixer`    | A window for your voice's effects; GMs change the table's voices | [Audio mixer](Audio-Mixer)               |
| `modular-av-audio-reverb`   | A reverb for your voice                                          | [Voice effects](Voice-Effects)           |
| `modular-av-audio-echo`     | An echo for your voice                                           | [Voice effects](Voice-Effects)           |
| `modular-av-audio-eq`       | A three band equalizer for your voice                            | [Voice effects](Voice-Effects)           |
| `modular-av-audio-radio`    | A walkie-talkie for your voice: static and squelch               | [Voice effects](Voice-Effects)           |
| `modular-av-audio-boost`    | Raises a quiet microphone and evens out its peaks                | [Voice effects](Voice-Effects)           |
| `modular-av-cam-background` | Blurs or replaces your camera's background                       | [Camera background](Camera-Background)   |
| `modular-av-starter-set`    | Installs the modules most tables start with                      | [Getting started](Getting-Started)       |

## When something goes wrong

- [Troubleshooting](Troubleshooting): what the dock's messages mean and
  what to do about them.
- [Privacy and security](Privacy-and-Security): what goes where.
- Found a bug? [Open an issue](https://github.com/Affid/modular-av/issues).
