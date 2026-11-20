`modular-av-jitsi` carries calls over your own Jitsi Meet server: one set
up for tokens, or an open one, as Jitsi installs itself, joined by its
room link.

Manifest URL:

```
https://raw.githubusercontent.com/Affid/modular-av/manifests/modular-av-jitsi/module.json
```

meet.jit.si and 8x8's Jitsi as a Service aren't supported: meet.jit.si
gives its sign-in tokens only to its own pages, and JaaS's terms for a
module like this one haven't been checked.

## Two ways in

- **With tokens**: the server checks a token that a GM's browser signs
  for each player. It takes some setting up on the server (below), and
  then the server itself vouches for every player, and nobody without a
  token gets into the room.
- **An open server**: anyone with the room link joins, as on a fresh
  docker-jitsi-meet or Debian install. Nothing to change on the server;
  you paste the room link and players join, even with no GM online.
  Foundry vouches for each player instead of the server, and anyone who
  has the link can still join the room (see [An open
  server](#an-open-server)).

## A server with tokens

A self-hosted Jitsi Meet (tested with docker-jitsi-meet `stable-11248-2`)
with the settings below. The names are docker-jitsi-meet's environment
variables.

| What                                        | docker-jitsi-meet                                                                                        | Why                                                      |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| Token (JWT) authentication, no guests       | `ENABLE_AUTH=1`, `AUTH_TYPE=jwt`, `JWT_APP_ID`, `JWT_APP_SECRET`, `JWT_ALLOW_EMPTY=0`, `ENABLE_GUESTS=0` | Only players with a token from a GM get in               |
| `presence_identity` on the main VirtualHost | `XMPP_MODULES=presence_identity`                                                                         | Tells everyone who each participant is, from their token |
| No moderator rights for players             | `XMPP_MUC_MODULES=token_affiliation`, `ENABLE_AUTO_OWNER=0`, `JICOFO_ENABLE_AUTH=0`                      | A moderator's client can mute or remove others           |
| XMPP WebSocket reachable                    | `/xmpp-websocket` open to players' browsers, from Foundry's address                                      | Players' browsers connect through it                     |

`presence_identity` isn't on in any of Jitsi's default setups. It is a
security requirement, not only a working one: it is what stops a modified
client from claiming to be another player. Without it nobody appears in
the call, and the browser console says why.

A Jitsi server with tokens makes everyone a moderator by default. The
tokens this module signs grant no moderator rights, and the console warns
when the server makes a player one anyway. Prosody still checks every
token with `JICOFO_ENABLE_AUTH=0`.

## An open server

An open Jitsi server lets in anyone with the room link, as
docker-jitsi-meet and the Debian packages set themselves up. Its XMPP
WebSocket (`/xmpp-websocket`) must be reachable from players' browsers.

- **Who is who.** The server vouches for nobody, so Foundry does. Each
  player's browser names its Foundry user in Jitsi, and claims its place
  in the room over Foundry's own connection, where Foundry's server names
  the sender. A place counts only when both name the same player: a
  modified client can't take another player's place, and nobody outside
  the world gets one.
- **Who else can be in the room.** Anyone who has the room link. They
  get no tile in Foundry, but the server sends them everyone's sound and
  video all the same, so keep the link private. When someone in the room
  isn't in the world, GMs see a notice after a minute and a half. A long
  random room, as the module makes when the link has none, can't be
  guessed.
- **A player's tabs and devices.** The one that joined last stays, and
  an older one stops. Which joined last goes by each device's own clock:
  a device whose clock runs behind can lose even when it joins later.
- **Moderators.** An open server makes the first one in the room its
  moderator, and a moderator's client can mute or remove others. This
  module never does; a modified client, or someone joining from Jitsi's
  own page, could.
- **Room names.** Letters, digits, `-` and `_`. A name you choose, such
  as `OurTable`, is easy to guess: leave the room out of the link and the
  module makes one that isn't.
- **Jitsi's own page.** Someone who opens the room link in a browser
  joins the same room, sees the players without their names, and is a
  stranger to Foundry, as above.

Room passwords and servers where a moderator has to sign in aren't
supported.

## Setting it up

1. In this module's settings, as a GM:
   - **How players get in** (world): with tokens, or an open server.
   - **Jitsi server address** (world): `https://meet.example.com`. For an
     open server, the room link instead, such as
     `https://meet.example.com/OurTable`; without a room, a random one is
     added when you save, and it comes off again when you go back to
     tokens. A sign-in token pasted with a link is taken out, since every
     player can read this setting. Plain `http://` works only on your own
     computer or a private network.
   - **XMPP domain** and **conference domain** (world): leave them empty
     when they follow the address (`meet.example.com`,
     `conference.meet.example.com`). Docker installs use `meet.jitsi` and
     `muc.meet.jitsi`; for an open server, those are tried by themselves
     when the address's own name doesn't work.
   - **Jitsi app id** and **secret** (this browser only, tokens only): the
     server's `JWT_APP_ID` and `JWT_APP_SECRET`. Enter them in each
     browser a GM uses to run the game. They hide while an open server is
     chosen.

   Changing any of the world settings moves the call, so Foundry offers
   to reload everyone's game.

2. If the world has more than one service enabled, choose Jitsi in
   Modular A/V's settings (**Voice and video service**).

![The module's settings: how players get in, the server's address and domains, and the app id and secret kept in this browser only](images/settings-jitsi.png)

## How players join

On an open server, players join with no token, so no GM needs to be
online.

With tokens, the secret never leaves the GM's browser. A player's browser asks a GM's
for a token; the GM's browser signs a short-lived one for that player
alone and this world's room, with no moderator rights and no name (names
shown in Foundry come from Foundry). So a GM must be online for players
to join or reconnect. When a token runs out during a long call, the
player's browser gets a fresh one the same way, without leaving the call.

## What's different from LiveKit

- Jitsi's tokens can't limit what a player sends, so a GM's block is
  enforced by everyone else's browser, which refuses that player's audio
  or video (and asks the server not to send it).
- Every call goes through the server, even for two players (Jitsi's own
  peer-to-peer mode is off).
- Who is speaking comes from each player's own voice detection, shared
  over Foundry.
- A [screen share](Screen-Sharing) carries its picture only, not its
  sound: Jitsi sends one sound track per player.
- End-to-end encryption, the lobby, recording and transcription aren't
  supported.
- Servers much older or newer than the tested one may not work: Jitsi
  publishes no rule for which versions of its client and server work
  together.

## Logs

The browser talks only to your Jitsi server: lib-jitsi-meet's analytics,
statistics and log collection stay off. Jitsi's client puts the token in
the WebSocket's address, so it can show in the browser's console and in
your server's logs while it is valid (ten minutes): don't log query
strings on the server or its proxy. On an open server, the module's log
leaves out the room, which is all that keeps the call private.
