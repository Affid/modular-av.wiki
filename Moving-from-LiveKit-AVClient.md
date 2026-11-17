Modular A/V replaces LiveKit AVClient (`avclient-livekit`): bekriebel's
module, and forks of it that keep the same id. The two can't run
together: disable LiveKit AVClient, then install and enable Modular A/V.
Your LiveKit server comes along by itself.

A player's choices come along only from two forks, which added them;
bekriebel's module has none of them:

- [devnagui's fork](https://github.com/devnagui/fvtt-module-avclient-livekit)
  (version 0.8): noise cancellation models and the noise gate.
- The krisp builds (versions `0.6.8-krisp.*`, a fork no longer on
  GitHub): those two, plus automatic input sensitivity, the dock's layout
  and a camera background.

## What to install

| For                                           | Install                                                |
| --------------------------------------------- | ------------------------------------------------------ |
| Calls on your LiveKit server or LiveKit Cloud | `modular-av`, `modular-av-livekit`, `modular-av-dock`  |
| Noise cancellation (RNNoise, Speex, GTCRN)    | also `modular-av-mic-denoise`                          |
| A camera background (blur, an image)          | also `modular-av-cam-background`                       |
| Tavern's Patreon server                       | not supported: set up LiveKit, or use `modular-av-p2p` |

The [starter set](Getting-Started#the-starter-set) installs the first
three rows in one go.

## What comes along

**The server (GMs).** The first time a GM opens the world, Modular A/V
offers to use LiveKit AVClient's server: the address goes to the world's
settings, the API key and secret only to that GM's browser. It then offers
to remove the old setting from the world. Do: LiveKit AVClient kept the
secret where every player's browser could read it.

**Replace your LiveKit key.** Because every player could read the old
secret, create a new API key and secret in your LiveKit project, enter
them in Modular A/V: LiveKit's settings, and delete the old key there.
Enter the key and secret in each browser a GM uses to run the game.

**Each player's choices (forks only).** When a player first loads the
world in a browser where they used one of the forks above, Modular A/V
brings over what they had saved there, once:

| The fork                             | Modular A/V                                                      | Saved by         |
| ------------------------------------ | ---------------------------------------------------------------- | ---------------- |
| Noise gate level                     | The same level, as input sensitivity in voice and video settings | both forks       |
| Noise cancellation model             | The same model, turned on (if noise cancellation was on)         | both forks       |
| Automatic input sensitivity          | The same, in voice and video settings                            | the krisp builds |
| Dock layout (grid, focus, compact)   | Grid or focus; compact becomes grid                              | the krisp builds |
| Floating dock                        | Floating dock                                                    | the krisp builds |
| Camera background (blur or an image) | Blur or replace background, with its strength, quality and image | the krisp builds |

The noise cancellation model needs `modular-av-mic-denoise`, and the
camera background `modular-av-cam-background`.

Mute, hide and volume settings were Foundry's own and stay as they were.

## What doesn't

- Tavern's Patreon server. It is a LiveKit server, but you never get its
  key and secret: tokens come from Tavern's own Patreon sign-in service,
  while Modular A/V signs them in a GM's browser with a key you hold.
  Move to LiveKit Cloud or your own LiveKit server, or use P2P.
- Breakout rooms, the external A/V client and music mode.
- From the krisp builds: volumes above 100% and players muted only for
  you. Set them again in the dock.

## Differences you'll notice

- Camera background needs Chrome, Edge or another Chromium browser;
  without one, the camera works without the effect.
- When a camera background can't run, your camera is kept off rather than
  sent without it, and the dock says why.
- Noise cancellation is off until a player turns a model on.
- Players can join only while a GM is online, since a GM's browser signs
  their tokens.
