`modular-av-mic-denoise` removes background noise from your microphone,
in your browser. Each player picks a model in the voice panel, the
voice and video settings (**Noise cancellation**) or the
[Audio mixer](Audio-Mixer), where it runs before the voice gate; it is
off until they do.

Manifest URL:

```
https://raw.githubusercontent.com/Affid/modular-av/manifests/modular-av-mic-denoise/module.json
```

| Model   | Takes of your computer     | Notes                                        |
| ------- | -------------------------- | -------------------------------------------- |
| RNNoise | Light (about 2% of a core) | Recommended                                  |
| Speex   | Light (under 1%)           | Lightest                                     |
| GTCRN   | Medium (about 5%)          | Removes most; may crackle on a slow computer |

- Your browser's own noise suppression is turned off while a model runs:
  the two would fight each other. Its echo cancellation and gain control
  stay on.
- If a model stops working, you are heard without it, and the dock says
  so.
- The models' files come with the module; no audio leaves your browser
  for them.

## Krisp

`modular-av-livekit-krisp` adds LiveKit's Krisp filter to the same
choice, offered only while the call goes through LiveKit Cloud, which
licenses Krisp to its projects. It isn't shown on a self-hosted LiveKit
server or with P2P. It requires `modular-av` and `modular-av-livekit`, and
LiveKit has confirmed in writing that this module may load Krisp for its
users.

Manifest URL:

```
https://raw.githubusercontent.com/Affid/modular-av/manifests/modular-av-livekit-krisp/module.json
```

- **Krisp model quality** (per device): low, medium (default) or high,
  under the noise cancellation choice while Krisp is picked, in the voice
  panel and in the voice and video settings. Higher removes more noise and
  takes more of the computer; it applies the next time Krisp starts (turn
  it off and on).
- When a player turns Krisp on, their browser downloads
  `@livekit/krisp-noise-filter` from npm through jsDelivr, accepted only
  if it matches a fixed hash, and Krisp then downloads its models from
  LiveKit. Both are cached; a network that blocks either makes Krisp
  fail, and the player is heard without it.
- Krisp reports its use to your LiveKit Cloud project: the room's name
  and id, the player's Foundry user id and how long it ran. No audio
  leaves the browser for it beyond the call itself. GMs who don't want
  that can leave the module off.
