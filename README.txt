Kelvin
========

Match white balance and EI across ARRI ALEXA and Sony VENICE cameras,
then move them together.

Kelvin shows a colour wheel for every camera. Match each camera by
eye on its own wheel, link the ones you've matched, and a master wheel
moves all of them at once while keeping the offsets between them.

Version 1.10.0. Newest download:
https://github.com/Kunkles/Kelvin-releases/releases/latest


WALKTHROUGH
-----------

The first time Kelvin opens, a walkthrough points at each control in
the window. It runs on two practice cameras, Practice A and Practice
B, which aren't on the network, so nothing it shows can change a real
camera. They're removed when the walkthrough ends, and your own
cameras (hidden during it) come back. See it again any time from
Help > Kelvin Walkthrough.


WHAT YOU NEED
-------------

- A Mac running macOS 14 (Sonoma) or later.
- ARRI ALEXA or Sony VENICE cameras on the same network as the Mac,
  and each camera's IP address (shown in the camera's network
  settings). Kelvin has been used with the ALEXA 35 and the VENICE.
- For a VENICE, the user name and password for its web remote: the
  ones a browser asks for at the camera's address.


INSTALLING
----------

1. Unzip Kelvin.zip.
2. Drag Kelvin into your Applications folder.
3. Open it.

The first time Kelvin looks for a camera, macOS asks whether it may
find devices on your local network. Click Allow. Without it, Kelvin
can't reach the cameras.

If you clicked Don't Allow by mistake: System Settings > Privacy &
Security > Local Network, and turn Kelvin on.

Kelvin > Check for Updates... says whether there's a newer Kelvin. It
also looks once a day by itself, and only speaks up when there is one.
With no internet, as on most sets, it says nothing.


IMPORTANT BEFORE A SHOOT
------------------------

- Every change goes to the camera straight away. Dragging a wheel or
  a slider changes the live picture.
- In ProRes, white balance is recorded into the image. In ARRIRAW it's
  metadata and can be changed later.


THE WINDOW
----------

  Sidebar       Your cameras: name, IP address, a status dot, current
                kelvin and tint, and a link button.
                Type an IP address in the box at the bottom and press
                Return (or +) to add a camera. Double-click a camera's
                IP address to change it.

  Master card   The lighter card on the left. It moves every linked
                camera together.

  Camera cards  One per camera, side by side, all the same size as the
                master.

Status dot: green is connected, orange is connecting, red is offline.
An offline camera's card shows the reason in red under its name.


ADDING, RENAMING AND REMOVING CAMERAS
-------------------------------------

- A camera that reports its index letter is named after it: a camera
  that says it is B is called "B Cam". Rename it and Kelvin stops.
- Add: type the camera's IP address in the sidebar box and press
  Return.
- Rename: click the name at the top of the camera's card and type.
- Rename: double-click the camera's name in the sidebar, or click the
  name at the top of its card.
- Change the address: double-click the address under the camera's name
  in the sidebar, type the new one, and press Return (Escape cancels).
  The camera reconnects at the new address, keeping its name, colour
  and link. An address another camera already has is refused.
- Remove: right-click the camera in the sidebar, or use the (...) menu
  on its card, and choose Remove Camera. Or select it in the sidebar
  and press Delete.

Kelvin remembers your cameras, which ones are linked, and the card
size, between launches.


MATCHING A CAMERA
-----------------

Each camera's wheel is laid out like a vectorscope:

  left ......... warmer (higher kelvin)
  right ........ cooler (lower kelvin)
  up and right . more magenta
  down and left  more green

The puck is that camera's setting. The small dots are the other
cameras, so you can see how far apart they are.

- Drag anywhere on the wheel to move the puck. It moves from where it
  is; grabbing the wheel never makes it jump.
- Hold Shift while dragging, or turn on Fine in the toolbar (or
  View > Fine, Option Command F), to move at a fifth of the speed.
- Hold Command while dragging for kelvin only, or Option for tint
  only, when you want one without touching the other. The toolbar
  shows both, and the one you're holding lights up.
- Click the wheel, then use the arrow keys:
      Left / Right   warmer / cooler by 100 K (10 K with Shift)
      Up / Down      magenta / green by 1 CC (0.1 with Shift)
- Or type a value into TEMP or TINT and press Return.

The (...) menu on a card has the camera's own white balance presets
(for example 3200 K and 5600 K), Zero Tint, and Copy White Balance to
All Cameras, which sets every other camera to exactly this camera's
values as a starting point.

Kelvin moves in 10 K steps and tint in 0.1 CC steps, as on the camera.
A VENICE takes tint in whole steps, so its card does too.


PRESETS
-------

Presets are white balances you keep in Kelvin, with a name: "Day ext",
"Tungsten +2 green". They work on any camera.

- To make one: a card's (...) menu > Presets > Save White Balance as
  Preset..., and give it a name. It keeps that card's kelvin and tint.
- To use one on a camera: the card's (...) menu > Presets, and pick it.
- To move the linked cameras to one: the master's (...) menu > Move
  Linked Cameras to Preset. Their middle goes to the preset and each
  keeps its offset from the others, as with the master wheel, so a
  match you made by eye survives. Copy White Balance to All Cameras is
  still there when you want them identical.
- To delete one: Presets > Delete Preset.


THE CAMERA'S OWN MEMORY
-----------------------

A VENICE keeps a list of white balances of its own. Its card's (...)
menu lists them, with their tints, and can add to it:

- Save ... to Camera Memory keeps the white balance the camera is on.
  The camera only remembers what it is actually set to, so set it
  first, then save.
- Delete ... from Camera Memory appears when the camera is on one that
  was added to it. The camera's built-in ones can't be deleted, and it
  moves itself to another of its white balances when the one it's on
  goes, so check the card afterwards.
- Change a Camera Memory to ... swaps one that was added for the white
  balance the camera is on, like Add/Change Step's Change on the
  camera. It deletes the old one and adds the new one, so it works with
  the memory full. To delete the old one the camera has to go back to
  it, so the picture shows that white balance for a moment before
  returning.

These are the same memories the camera's own menu and web remote show.
An ALEXA's list can't be changed from Kelvin yet.


LINKING AND THE MASTER WHEEL
----------------------------

Once cameras match, link them:

- Click the link button on a camera's card or in the sidebar, or
- Choose Link All in the toolbar or in the master card's (...) menu.

A linked card is outlined in your Mac's accent colour, and its link
button is highlighted. The master card says how many cameras it is
moving.

Each camera's ... menu has the white balance presets, Zero Kelvin
(5600 K), Zero Tint, and Copy White Balance to All Cameras.

The master puck sits in the middle of its wheel and stays where you put
it. It's a handle, not a reading: moving a camera on its own moves that
camera's dot on the master wheel and leaves the puck alone. Its
readouts show how far you've shifted the rig, not a colour temperature
-- the middle is zero. "Zero the Master" in the master's menu takes the master's shift back
off the linked cameras and puts the handle back in the middle; what you
dialled on each camera by hand stays. "Zero Kelvin" and "Zero Tint" do
the same for one axis.

When you move the master, every linked camera moves by the same amount:
the same amount of warming or cooling (the way a gel shifts
light, rather than the same number of kelvin) and the same tint in
CC. So if B camera sits 200 K warmer than A because that's what
matched by eye, it stays that much warmer.

If a move would push any linked camera past the end of its range, the
whole group stops there, so no camera falls out of the match.

You can still adjust any linked camera on its own wheel.


EI
--

Each card has an EI slider underneath the TEMP and TINT readouts.

- There is a tick for every EI the camera can use right now, with 800
  in the middle.
- Drag the slider: near a tick it pulls onto it. The camera only
  accepts listed EIs, so the value is always a tick.
- Or click a tick, or click the slider and use Left / Right to step one
  EI at a time.
- "ES" next to the value means the camera is in Enhanced Sensitivity.
- "not available" means Kelvin doesn't recognise this camera's EI
  list. EI is supported on the ALEXA 35 for now.

The master card's EI slider moves every linked camera by the same
number of stops. If the linked cameras are at different EIs, the
master shows the range, for example 400-800.

To keep white balance linked but set EI on each camera separately,
uncheck Link EI on the master card. The master EI slider greys out and
says "unlinked".


LENSES
------

Lenses have their own colour cast, so a lens change can break a match
you just made. Kelvin can hold the look across the change.

Under each camera's readouts is the lens on that camera. Choose one and
Kelvin moves that camera by the difference between the two lenses, so
the look stays where it was and only that camera's own cast changes.

The zero lens:

Pick one lens as the one everything else is measured from. Put it on
every camera, add it with New Lens, and match the cameras as usual. Its
offset stays zero: what you dial in there is the difference between the
bodies, which is the match itself. Every other lens is then measured
against that.

Setting a lens's offset:

1. Put the lens on the camera and choose it in the camera's lens menu.
   New Lens adds one, on that camera, with no offset yet. Nothing opens
   over the window, so the wheel stays under your hand.
2. Set the white balance: drag the wheel, type a value, or white
   balance on the camera itself. What you've moved it by shows in
   orange beside the lens name.
3. Click that orange amount, or choose "Apply ... to <lens>" from the
   lens menu.

From then on that lens carries the offset onto any camera it goes on.
If one body really does see a lens differently, use "Apply to <lens> on
This Camera Only" and that body keeps its own value for it; the rest
keep using the lens's.

"Make <lens> the Zero Lens" measures everything from a different lens
instead. Every lens moves by the same amount, so they keep their
relationships, and nothing on a camera moves.

An offset is a fixed amount of warming or cooling, not a fixed number
of kelvin, so a lens that runs a little warm runs just as warm at
3200 K as at 8000 K. That means the kelvin it is worth depends on where
you are: the lens list shows each offset at 5600 K, and a camera's card
shows it from wherever that camera is sitting.

Moving the master doesn't count as a lens correction: the look moves
and the offsets are kept. Only moving a camera on its own does.

INTERNAL ND
-----------

Beside the lens on each card is the internal ND in that camera: No ND,
0.6, 1.2 or 1.8. No ND is the one the others are measured from.

On a camera that reports its filter, Kelvin follows it. Turn the ND
wheel on the camera and Kelvin sees the new filter and applies that
camera's offset for it, so the look holds without you touching the app.
Choosing an ND in Kelvin moves the filter in the camera the same way it
sets kelvin or EI. Note that an ND is a couple of stops of exposure, so
it is a bigger change to a live image than a white balance nudge.

On a camera that doesn't report one, Kelvin just notes which ND you say
is in, and moves the white balance by the difference.

An ND never leaves the body it's in, so its offset belongs to that
camera alone: setting ND 1.2 on one camera doesn't touch another's.
Put the ND in, match the camera, then click the orange amount (or
"Apply ... to ND 1.2" in the ND menu). "Clear ND 1.2 Offset" undoes it.

A lens offset and an ND offset add up, so a camera on a 35 mm at ND 1.2
sits at both.

On a narrow card the orange amount shows as a + button; what it will
apply is in its tooltip and in the menus.


Lens Offsets... in the lens menu lists every lens, what it does, and
any camera that has its own value for one. Each lens also holds its
make, model and serial number, so an offset belongs to the piece of
glass it was measured on rather than to the model: two copies of the
same lens don't have the same cast. The card shows only the short name
you give it; the rest is in the list and in the tooltip.


SIZE
----

All cards scale together when you drag the window's edge, the master
included. When you let go, the window fits itself to the cards.
Window > Fit Window to Wheels (Command 0) snaps the window back to the
cards.

The window can't be made smaller than the cards at their smallest.
If there are more cameras than fit on the screen, the cards scroll
sideways.


SETTINGS
--------

Kelvin > Settings (Command ,) has two tabs.

  Wheels    How far a wheel moves for a given drag, and how much
            slower Fine is. The line underneath says what the two
            come to.

  Panel     Tangent panel support, and which panel it can see.

A camera's address belongs to the camera rather than to Kelvin:
double-click it in the sidebar, or open "Camera Settings..." from the
camera's ... menu, which also says which camera is answering there.


HOW KELVIN REACHES A CAMERA
---------------------------

Through the camera's Web Remote interface, the same one the camera
serves to a browser. Nothing has to be set up on the camera beyond
being on the network with the Mac.

Kelvin asks each camera for its values about four times a second and
sends yours back as you move, so changes made on the camera itself
show up in the app within a moment, and the app never overwrites a
change made at the camera in the middle of your drag.

A camera that stops answering says why in red under its name and keeps
trying, backing off as it goes; a camera that comes back is picked up
without anything from you. If a different body turns up at an address,
Kelvin forgets what it learned about the last one rather than showing
you the old camera's EI and ND lists.


A SONY VENICE
-------------

Add a VENICE by its IP address like any other camera. Kelvin notices
that it isn't an ALEXA -- a VENICE asks for a password an ALEXA never
does -- and the card says it needs one. Open Camera Settings... on the
card, and under Kind give the web remote user (usually admin) and
password. The password is kept in this Mac's keychain. You can also
choose Sony VENICE there yourself before Kelvin works it out.

A VENICE tells Kelvin about every change the moment it happens, so
there is no polling. Its card covers 2000 to 15000 K and tint -100 to
+100, the EIs the camera lists and its eight ND filters. The camera
doesn't check what it's sent -- past +/-100 its tint wraps round to the
other side -- so Kelvin keeps every change inside what it can really do.


SHARING A CAMERA WITH YOUR OTHER TOOLS
--------------------------------------

A camera only lets so many things talk to it at once, and on some
bodies that is one. CamControlHub is a separate free app that connects
to each camera once and shares that connection, so Kelvin and whatever
else you run can have the same camera at the same time. It also means
one conversation with the camera instead of one per tool, which matters
on a long radio link.

  1. Install and open CamControlHub, and add your cameras to it.
  2. In Kelvin: Settings > Bridge, switch it on. The address is
     127.0.0.1:5260 when CamControlHub is on this Mac, which is the
     usual case.
  3. On each card, Camera Settings... > Bridge, and pick which
     CamControlHub camera that card is.

Nothing is lost if CamControlHub isn't running. A card whose camera it
can't reach goes to the camera's own address by itself within a few
seconds, says "No bridge" beside anything it finds there, and moves back
on when CamControlHub returns. Cards can be mixed: some through
CamControlHub, some not.

CamControlHub is available separately; ask Ryan for it while it is in
testing.


TANGENT PANEL
-------------

Kelvin can be driven from a Tangent panel (Element, Wave, Ripple).
Install Tangent Hub from tangentwave.co.uk, connect the panel, and
open Kelvin: the panel finds it on its own, and the sidebar says which
panel is connected. The Panel button in the toolbar (or Window > Use
Tangent Panel) turns this off and on; off, the panel is left to your
other apps, such as Livegrade, even with Kelvin in front.

The panel has two modes; the B button steps between them.

  Camera   Ball 1 is the camera selected in the sidebar. The two
           buttons beside it select the previous and next camera.
           The ring is that camera's EI.

  Rig      Ball 1 is the master and moves every linked camera, as the
           master wheel does. Balls 2 and 3 are cameras, each cycled
           with the two buttons beside it, so you can hold two cameras
           under your hands. Each ring is that camera's EI.

Left and right on a ball is kelvin, up and down is tint, the same as
the wheel on screen, and a diagonal roll moves both. A count is a fixed
amount of warming, so a turn shifts the light by as much at 3200 K as
at 8000 K; up or down, a count is a tenth of a CC. The A button is ALT:
hold it for finer moves.

The displays show which camera each ball is on and its values. On a
panel with a bigger display, the same is spelled out in full.

The layout above is the default. Tangent Mapper can change any of it:
Kelvin appears there as "Kelvin", with every control it has.


TROUBLESHOOTING
---------------

A camera stays red (offline)
  - Check the IP address against the camera's network settings. If
    it's wrong, double-click it in the sidebar, fix it and press
    Return.
  - Make sure the Mac and camera are on the same network.
  - Check Local Network permission: System Settings > Privacy &
    Security > Local Network > Kelvin.

The panel does nothing
  - Check Tangent Hub is installed and running, and that the panel is
    connected (Kelvin's sidebar says which panel it sees).
  - Check the Panel button in the toolbar is lit (or Window > Use
    Tangent Panel is ticked).
  - Kelvin has to be the application the panel is on. The Hub switches
    that automatically when Kelvin is in front.

The wheel seems to fight you
  - Someone may be changing white balance on the camera itself.
    Kelvin follows changes made on the camera, but never in the
    middle of your drag.

EI says "read only", or shows no slider
  - The camera's EI list isn't one Kelvin recognises, so it won't
    guess what stepping the slider would set. The EI the camera
    reports is still shown, and white balance works as usual. EI can
    be set on the ALEXA 35 for now.

The card says "The camera didn't accept the password"
  - A VENICE wants its web remote login: Camera Settings... > Kind.
    It's the user and password a browser asks for at its address.

The ND didn't change
  - Kelvin says so under the camera's name if the camera refuses the
    change or leaves the filter where it is. An internal ND can be
    busy or switched off at the camera; try it on the camera itself.


ABOUT
-----

Kelvin is free. It is signed with a Developer ID certificate and
notarised by Apple.

ARRI and ALEXA are trademarks of ARRI. Sony and VENICE are trademarks
of Sony. Kelvin is not affiliated with or endorsed by either.
