The service carries the call. A world runs one at a time; the GM picks it
in Modular A/V's settings (**Voice and video service**) or in
[Plan your modules](Plan-Your-Modules).

|                               | [P2P](P2P)                               | [LiveKit](LiveKit)                     | [Jitsi](Jitsi)             |
| ----------------------------- | ---------------------------------------- | -------------------------------------- | -------------------------- |
| Server                        | None                                     | LiveKit Cloud (free tier) or your own  | Your own Jitsi Meet        |
| Table size                    | Up to about 6 players                    | Any size                               | What your server handles   |
| What you set                  | Nothing                                  | Address, API key and secret            | Address, app id and secret |
| GM online for players to join | No                                       | Yes                                    | Yes                        |
| Players see each other's IP   | Yes, unless everything goes through TURN | No                                     | No                         |
| A GM's block is enforced by   | Everyone else's browser                  | The server, through the player's token | Everyone else's browser    |

## Which one?

- **Small table, nothing to run:** P2P. Each browser sends to each of the
  others, so calls get heavy past a few players.
- **Larger tables, or the best quality:** LiveKit. LiveKit Cloud has a
  free tier; you can also run your own server.
- **You already run Jitsi Meet:** Jitsi. Your server needs a few settings
  it doesn't have by default; see the [Jitsi](Jitsi) page.

meet.jit.si and 8x8's Jitsi as a Service aren't supported, nor is
Tavern's Patreon LiveKit server (you never get its key and secret).

## Switching later

Plan your modules switches the service for the world: it keeps the old
one on until the new one is installed, so calls keep working.
