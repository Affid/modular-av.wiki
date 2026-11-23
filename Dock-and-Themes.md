`modular-av-dock` is the face of Modular A/V: a Discord-like camera dock
with a voice panel, a voice and video settings window, and badges in the
player list. Without it, Foundry's own camera dock shows the call.

Manifest URL:

```
https://raw.githubusercontent.com/Affid/modular-av/manifests/modular-av-dock/module.json
```

Choose it in Modular A/V's settings: **Cameras shown by** (for the world,
and per player) and **Voice and video settings window**.
[Plan your modules](Plan-Your-Modules) does this for you when you apply a
plan with the dock in it.

## Where the cameras go

The button at the top of the dock moves it:

![The dock on the left of Foundry's screen with four cameras, and its menu of places open](images/dock-placement-menu.png)

- **Docked** beside Foundry's sidebar, or **floating**, as a grid or with
  one player in focus.
- **In a window of its own**: a normal window you can drag to another
  monitor and put full screen with the button in its title bar. Allow
  popups for your Foundry site if the browser blocks it.
- **In a window always on top** (Picture-in-Picture), in Chrome and Edge:
  it stays above every other window, but browsers don't let it go full
  screen.
- **Scattered over the screen**: each camera on its own, against a corner
  or an edge or wherever you drag it, resized as you like, by mouse or
  keyboard. Foundry's sidebar, controls, hotbar and chat stay clear.

Either window closes when you close or leave Foundry's page.

A GM can save a scattered arrangement as a scene's layout for everyone. A
player who moves a camera there keeps their own arrangement, and can go
back to the scene's.

Each player's layout is kept per player, across devices.

## The voice panel

![The voice panel: the connection, then mute, deafen, camera, the audio mixer, settings and leave](images/voice-panel.png)

Mute, deafen, camera, [screen sharing](Screen-Sharing), your input
level and sensitivity, and the effects
other modules add: [Noise cancellation](Noise-Cancellation) and
[Camera background](Camera-Background). Other voice effects, such as
reverb and echo, are set in the [Audio mixer](Audio-Mixer), which opens
from here and from the settings window's **Voice** tab.

When a module asks for your voice (a transcriber, live captions), a line
under the connection says so: "Transcriber wants your voice", or how many
modules want it. It opens the list of those modules, where you allow or
refuse each one. See
[Modules that receive your voice](Privacy-and-Security#modules-that-receive-your-voice).

The settings button opens the voice and video settings window:

![The settings window's Voice tab: devices, input mode, noise cancellation and the audio mixer](images/settings-voice.png)

## Players

![A GM's menu for one player: their volume, hiding them, and blocking their voice or video](images/player-menu.png)

Who is speaking, muted, deafened or blocked; a volume per player; and a
menu for GMs. The volume goes up to 200%, for a player on a quiet
microphone: above 100% they are boosted on your computer only, through a
limiter so they can't clip. A page you opened without clicking anything
may play them at 100% until your first click. Deafened is what that player says of themselves: it can't
be checked.

An ear on a player's camera and in the player list means their browser
runs a module receiving voices; its tooltip says whose.

## Themes

Other modules add themes. Each player picks one in **Voice & Video
Settings, Appearance**, or follows the world's theme, which a GM sets
there too. A theme only restyles the dock: mute, deafen, speaking,
blocked and connection states always show.

### Vines

`modular-av-dock-vines` is a druid's grove. In the theme list it is
**Vines (a druid's grove)**.

Each camera sits in a frame of twisted branches, with ivy growing from
one corner. There are four frames, no two the same shape, and a scattered
camera takes the one for the corner of the screen it sits in. Each name
hangs under its camera on a strip of bark, so the picture stays clear.

While someone speaks, a soft light in a tint of their colour shows on the
picture's rim. While they're muted, their leaves turn to autumn, and a
player who is out of the call has bare stems.

Docked, floating or in a window of its own, the dock is one plant: a
trunk runs down its free edge, and the cameras hang from it on lianas.
The plant takes room, so cameras there are somewhat smaller than in the
dock's own look. The dock offers its scattered layout when you choose the
theme, where the frames have the most room, and the theme works in every
layout. Nothing moves when your system asks for reduced motion.

![Four cameras scattered to the corners of the screen, each in an uneven frame of twisted branches with ivy growing from its corner](images/dock-scattered-vines.png)

```
https://raw.githubusercontent.com/Affid/modular-av/manifests/modular-av-dock-vines/module.json
```

### Scrolls

`modular-av-dock-scrolls` is a wizard's desk, seen from above. In the
theme list it is **Scrolls (a wizard's desk)**.

Each camera is a picture in a scroll of worn vellum, with a roll at each
side. Four cut stones in the player's colour hold it open, and they show
how the player stands: they glow while the player speaks, go dull while
they're muted, and are cracked and colourless when the player is out of
the call. A row of pen-drawn signs under the picture lights blue with a
voice; on your own scroll it lights as far as your level. Each name is
cut into a plate of bone on the scroll, and the states' icons hang on
the scroll's left rod.

Docked, floating or in a window of its own, the dock is the desk: dark
wood, with the header and the voice panel as papers and the buttons as
cut stones. Where the cameras leave room, a wizard's things lie on it.
Scattered, each scroll lies on the scene by itself. A scroll takes room,
so cameras that fill the dock are somewhat smaller than in the dock's own
look. The theme works in every layout, and nothing moves when your system
asks for reduced motion.

![Foundry with the dock on the left as a desk of dark wood: four cameras, each in a scroll of vellum held open by cut stones](images/dock-scrolls.png)

```
https://raw.githubusercontent.com/Affid/modular-av/manifests/modular-av-dock-scrolls/module.json
```

### Hides

`modular-av-dock-hides` is the wall of a barbarian's hall, seen from the
front. In the theme list it is **Hides (a barbarian's hall)**.

Each camera is a picture on a hide, laced with thongs into a frame of
four poles, with the hide's hair showing past its edge. War paint in the
player's colour is daubed round the picture. The hide shows how the
player stands: firelight comes through it while the player speaks, it
goes dark and dry while they're muted, and the thongs of one corner are
cut and hang when the player is out of the call. Tally marks under your
own name fill with your level; no other hide has them. Each name is
branded into a tag of pale rawhide, and the states' icons hang on the
frame's left pole.

Docked, floating or in a window of its own, the dock is the wall: dark
upright timbers, with the header and the voice panel as pieces of hide
nailed to it and the buttons as the heads of iron nails. Where the
cameras leave room, a horned skull hangs from a peg. Scattered, each
frame hangs over the scene by itself. A frame takes room, so cameras
that fill the dock are somewhat smaller than in the dock's own look. The
theme works in every layout, and nothing moves when your system asks for
reduced motion.

![Foundry with the dock on the left as a wall of dark timber: four cameras, each on a hide laced into a frame of poles](images/dock-hides.png)

```
https://raw.githubusercontent.com/Affid/modular-av/manifests/modular-av-dock-hides/module.json
```

### Plates

`modular-av-dock-plates` is a fighter's harness, seen from the front. In
the theme list it is **Plates (a fighter's harness)**.

Each camera sits in a plate of dark, worn steel: hammered, dented, rusty
in its corners, with a rolled edge and a rib round the picture. A cord in
the player's colour is laced round the plate. The plate shows how the
player stands: a voice polishes it, it goes dull and dark while they're
muted, and it rusts and loses its cord down one side when the player is
out of the call. A knife lies under your own name, and its blade shines
as far as your level; no other plate has one. Each name is cut into a
band of the plate that is left black, and the states' icons stand at the
plate's upper left corner.

Docked, floating or in a window of its own, the dock is mail over deep
blue cloth, with the header and the voice panel as larger plates and the
buttons as small hammered ones. Where the cameras leave room, one of the
fighter's things shows, the tallest that fits: a mace, a pair of
gauntlets or a buckler. Scattered, each plate lies over the scene by
itself. A plate takes room, so cameras that fill the dock are somewhat
smaller than in the dock's own look. The theme works in every layout,
and nothing moves when your system asks for reduced motion.

![Foundry with the dock on the left as mail over blue cloth: four cameras, each in a plate of dark steel laced with a coloured cord](images/dock-plates.png)

```
https://raw.githubusercontent.com/Affid/modular-av/manifests/modular-av-dock-plates/module.json
```

### Mirrors

`modular-av-dock-mirrors` is a warlock's black mirror. In the theme list
it is **Mirrors (a warlock's black mirror)**.

The whole dock is one pane of old black glass in a worn, tarnished silver
frame, and gaunt spirit hands reach out of the glass to hold each camera
by its sides, in two grips that take turns. The glass shows how the
player stands: a violet light wells up round the hands while the player
speaks, breath fogs the glass while they're muted, the hands' grip goes
slack while they're deafened, and out of the call the mirror is smoked
and cracked and the hands let go. A camera that is off is black glass
reflecting a window. Nine marks cut into the glass above your own camera
light with your level. Each name is lettered on the glass, with the
player's colour as a cut gem before it.

The header, the voice panel and the buttons are panes of the same glass
in silver bezels. Where the cameras leave room, a hand holds up a
contract by its top edge, and with more room a second hand offers the
quill. Scattered, each camera is held in its own pane over the scene. The
hands take room, so cameras that fill the dock are somewhat smaller than
in the dock's own look. The theme works in every layout, and nothing
moves when your system asks for reduced motion.

![Foundry with the dock on the left as a black mirror: four cameras, each held at its sides by clawed hands reaching out of the glass](images/dock-mirrors.png)

```
https://raw.githubusercontent.com/Affid/modular-av/manifests/modular-av-dock-mirrors/module.json
```

### Strongbox

`modular-av-dock-strongbox` is a rogue's locked box, seen from the front.
In the theme list it is **Strongbox (a rogue's locked box)**.

The dock is the front of a box of dark oiled boards in a forged iron band,
with folded iron brackets on its corners and a padlock hanging from the
header. Each camera is a window bound in an iron strap with a lock over
its top edge; three kinds of lock take turns, so neighbours differ. The
lock shows how the player stands: the lamp inside the box shines amber
through the keyhole while the player speaks, and gutters on a poor link;
while they're muted an iron shutter slides down and a padlock hangs on
the hasp; while they're deafened a rag is stuffed into the keyhole; out
of the call the lock is forced and the window goes dark. A camera that is
off shows the box's padded velvet lining. Your level is the lamp's flame
seen through a slot under your own camera. Each name is stencilled in
pale paint on the boards.

The buttons are forged iron plates, and a pressed one sinks into its rim.
Where the cameras leave room, a rogue's things come onto the bare boards:
a knife stuck in the wood, then a ring of lockpicks, then keys on a nail,
then a rope with a grappling hook. Scattered, each window sits on its own
panel of boards over the scene. A window takes room, so cameras that fill
the dock are somewhat smaller than in the dock's own look. The theme
works in every layout, and nothing moves when your system asks for
reduced motion.

![Foundry with the dock on the left as the front of a strongbox: four cameras, each a window strapped in iron with a different lock](images/dock-strongbox.png)

```
https://raw.githubusercontent.com/Affid/modular-av/manifests/modular-av-dock-strongbox/module.json
```

### Spaceship

`modular-av-dock-spaceship` is the hold of a worn cargo hauler. In the
theme list it is **Spaceship (a cargo hauler's hold)**.

The dock is a bulkhead of grey-green painted steel sheets, riveted,
chipped and edged in angle steel, and each camera is a small CRT monitor
in a chipped yellow steel case screwed to it, behind curved dusty glass.
Each name is lit on a green segment readout in the monitor's chin and
slides along it when it is long. The monitor shows how the player stands:
a voice drives the readout full and lights the TX lamp beside it; while
they're muted two strips of gaffer tape cross the grille; while they're
deafened the headset hangs on the case; a poor link snows in the tube's
margin; out of the call the set is off. A camera that is off shows the
tube lit with no picture. The player's colour is a strip of tape on the
case's corner, and your level is a column of green segments in your own
monitor's side.

The header and the voice panel are gunmetal plates riveted on, with a
pilot lamp for the call: green in it, amber while joining, red once it
has ended. The buttons are rubber keys, and those that latch light an LED
when the key is down. Where the cameras leave room, a roll of tape, a
wrench, a clipboard and a fire extinguisher hang on tool rails on the
bulkhead. Scattered, each monitor stands on its own over the scene. A
monitor's case takes room, so cameras that fill the dock are somewhat
smaller than in the dock's own look. The theme works in every layout,
and nothing moves when your system asks for reduced motion.

![Foundry with the dock on the left as a cargo hold's bulkhead: four cameras, each in a small yellow CRT monitor with its name on a green readout](images/dock-spaceship.png)

```
https://raw.githubusercontent.com/Affid/modular-av/manifests/modular-av-dock-spaceship/module.json
```

### Making a theme

A theme is a small Foundry module that registers with the dock's API. The
guide is in the repository:
[docs/dock-theming.md](https://github.com/Affid/modular-av/blob/main/docs/dock-theming.md).

## Accessibility

The dock works by keyboard and with screen readers.
