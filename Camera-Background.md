`modular-av-cam-background` blurs or replaces your camera's background in
your browser, with MediaPipe's selfie segmentation. Turn it on in the
voice panel or the voice and video settings (**Camera background**). It
needs Chrome, Edge or another Chromium browser; elsewhere it isn't
offered and your camera works without it.

Manifest URL:

```
https://raw.githubusercontent.com/Affid/modular-av/manifests/modular-av-cam-background/module.json
```

| As it is                                                                      | Blur                                                                     | Replace                                                                                     |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| ![A player's camera with the room behind them](images/cam-background-off.png) | ![The same camera with the room blurred](images/cam-background-blur.png) | ![The same camera with a bookshelf in place of the room](images/cam-background-replace.png) |

## Options

- **Blur**, with a strength from light to strong.
- **Replace**, with an image your GM offers, or
  [one of your own](#your-own-images).
- **Quality**: Standard (the default) or High, which is cleaner around
  hair and takes a little more of your graphics card. High needs graphics
  acceleration in your browser; without it, Standard is used.

It runs in a background thread and on your graphics card, so your page
stays as responsive as without it. Its files come with the module; your
video goes nowhere for it.

## Your own images

With **Replace** on, the buttons under the pictures add your own. You
don't need permission to browse or upload files.

- **Add from your computer…** takes one or several images. The last one
  is used at once, and all of them stay in your list.
- **From Foundry or the web…** takes an image from Foundry's files, if you
  may browse them, or an image's address. An image on another server is
  loaded by your browser from that server, which needs to allow it.
- **Remove this image** takes the one you're using off your list, if it
  is your own.

Images from your computer stay in this browser and are never uploaded;
other people see them only behind you on camera. They are kept for this
world and your user, so add them again in another world, browser or
computer.

No buttons? Your GM has turned them off for players.

## The GM's gallery

As a GM you decide which images players can pick. Open it with
**Background gallery…** in the voice and video settings (**Video**), or
under **Modular A/V: Camera background** in Foundry's **Configure
Settings**.

![The GM's gallery: a group of Cairo images with one of them hidden, a hidden dungeon group, and the module's own images](images/cam-background-gallery.png)

- **Add a folder…** makes a group of the images in a folder. It is named
  after the folder; click the name to change it.
- **Show or hide** a whole group with its switch, or one image with its
  eye. A new group starts hidden, so you can get it ready first. The
  module's own images and Foundry's can be hidden too.
- **After you add images to the folder**, use the group's refresh button.
  The new ones start hidden. If you moved the folder, point the group to
  its new place with the folder button.
- **Players can use their own images**: untick it to take the buttons
  above away from players.

Changes reach players at once. Someone already using an image keeps it
when you hide it or stop players' own images, until they pick another.

The gallery belongs to the world. Hiding keeps an image off the players'
list, but someone who looks in the browser's console can still find its
name and address, so don't give a secret away in a file's name.

## Your camera is never sent without it

While the effect starts, if it stops (a hidden tab may pause it), or if
it can't run, your camera is kept off and the dock says why. Turn the
effect off to send your camera as it is.

The dock's reasons, and what to do:

| The dock says                | Try                                                      |
| ---------------------------- | -------------------------------------------------------- |
| its files couldn't load      | Reload; check that nothing blocks the module's files     |
| it didn't start in time      | Reload; close other heavy tabs                           |
| the graphics card stopped it | Turn the effect off and on; update your graphics driver  |
| this browser can't draw it   | Turn on graphics acceleration in your browser's settings |
| this browser can't run it    | Use Chrome, Edge or another Chromium browser             |
| its image couldn't load      | Pick another image                                       |
