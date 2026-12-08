# Changelog

Kelvin matches white balance and EI across ARRI ALEXA cameras, then
moves them together. It was called CamMatch until 1.2.0.

## 1.11.0 — 2026-12-08

### Added
- **Change a Camera Memory.** A VENICE card's (...) menu can swap one of
  the white balances added to the camera for the one it's on, as
  Add/Change Step's Change does on the camera. It's a delete and then an
  add, so it works with the memory full; the camera shows the old white
  balance for a moment while it's deleted.
- **A Panel switch in the toolbar,** on a Mac with Tangent's Hub. Lit
  while Kelvin is using the panel; off, the panel is left wholly to
  other apps such as Livegrade.
- **Check for Updates.** In the Kelvin menu. Kelvin also looks once a day
  by itself and only says something when there's a version it hasn't
  offered before; with no internet, as on most sets, it says nothing.

### Fixed
- **Tint on an ALEXA Mini LF went the wrong way.** A Mini LF counts tint
  the other way round from Kelvin, so moving its puck toward green turned
  the picture magenta. Kelvin now knows, so the wheel, the arrow keys,
  the panel, the master and Copy to All all move a Mini LF the right
  way, and its card still shows the camera's own numbers.
- **The Tangent ball's up and down barely moved tint.** Tangent Hub
  scales a ball by the range of what it controls, and tint's ±16 next
  to kelvin's thousands turned a whole roll into a few tenths. Up and
  down now move tint as freely as left and right move kelvin, a tenth
  of a CC a count, so a diagonal roll is a diagonal move.

### Changed
- **The wheel speed goes twice as slow.** The tortoise end of Settings ›
  Wheels › Wheel speed is now half what it was, and Fine slows with it.
- **noCAP is now called CamControlHub.** Kelvin's settings and walkthrough
  use the new name. Nothing else changes: cards set up to go through it
  keep working.

## 1.10.0 — 2026-10-27

### Added
- **Sony VENICE.** Add one by its address like any other camera. Kelvin
  notices it isn't an ALEXA and asks for its web remote login, which
  goes in the card's Camera Settings… and is kept in the keychain. The
  camera tells Kelvin about every change as it happens, so nothing is
  polled. Its card covers 2000–15000 K, tint ±100 in whole steps, the
  EIs the camera lists and its ND filters, and Kelvin keeps every
  change inside those: the camera itself doesn't check, and past ±100
  its tint wraps round to the other side.
- **Presets.** Save any card's white balance under a name, kept in
  Kelvin, and put any camera on it from the card's menu. From the
  master's menu, Move Linked Cameras to Preset moves their middle to it
  and keeps each one's offset, so a match made by eye survives.
- **Camera memory, on a VENICE.** Save the white balance the camera is
  on to its own memory, and delete ones that were added to it — the
  same list its menu and web remote show. Its memories apply with
  their tint, not just the kelvin.

### Fixed
- **Through noCAP, a camera at exactly 0 tint showed no white balance
  at all**, and "No ND" whatever its filter was. A tint of 0 was being
  read as "false".
- An address that answers but isn't a camera now says so, rather than
  "The data couldn't be read because it isn't in the correct format".

## 1.9.1 — 2026-10-26

### Changed
- **Kelvin asks the camera for a lot less.** It was fetching the
  camera's entire state — around 285 KB — every five seconds, on top
  of the small updates it already receives four times a second. That
  full fetch now happens every thirty seconds, which is still often
  enough to recover anything a small update missed. Nothing responds
  any slower; there is simply far less traffic to a camera that may be
  at the end of a long radio link.

## 1.9.0 — 2026-10-26

### Added
- **Kelvin can share a camera with your other tools.** A camera only
  lets so many things talk to it at once, and on some bodies that is
  one. noCAP is a separate free app that connects to each camera once
  and shares that connection, so Kelvin and whatever else you run can
  have the same camera at the same time. Turn it on in Settings ›
  Bridge, then pick which noCAP camera each card is in that card's
  Camera Settings…. noCAP is available separately; ask while it is in
  testing.
- **The walkthrough covers it**, between how Kelvin reaches a camera
  and the Settings window.

### Changed
- **A card set up that way looks after itself.** If noCAP isn't
  running, the card goes to the camera's own address within a few
  seconds and says "No bridge" beside whatever it finds there, then
  moves back on when noCAP returns. Cards can be mixed: some through
  noCAP, some straight at the camera.
- **A camera reached that way brings its own limits and lists**, rather
  than Kelvin assuming ARRI's. A body with a different white balance
  range, a different set of NDs or a different EI list reads correctly
  without Kelvin having to know the make.

## 1.8.2 — 2026-09-25

### Added
- **A Settings window** (⌘,): how far a wheel moves for a given drag,
  and how much slower Fine is. Both used to be constants in the code.
- **Camera Settings…** in a camera's menu, with that camera's address
  and which camera is answering at it.
- **The walkthrough covers the newer half of the app**: the internal ND
  and how its offsets are set, how Kelvin reaches a camera, and the
  Settings window. The pages already there mention renaming a camera
  from the sidebar, Zero Kelvin and Zero Tint on the cards and the
  master, and where the wheel speeds live.

### Changed
- **A camera that stops answering backs off** instead of asking again
  every two seconds, and says what happened in plain words — "No
  answer from the camera", "Nothing is answering at that address" —
  rather than repeating the network's own wording.
- **A different body at the same address starts clean.** Kelvin forgets
  the last camera's EI list, ND filters, presets and limits rather than
  showing you one camera's settings against another's picture.
- **ND goes back in the camera's own words.** Bodies don't all spell
  their filters the same way, and a word Kelvin made up is a change the
  camera quietly ignores. If the camera refuses the change, or the
  filter doesn't move, the card says so.
- **EI on a camera Kelvin doesn't have a list for** now shows the EI the
  camera reports, marked "read only", instead of "not available". Only
  the slider is out of action.
- **The lens the camera reports** is in the lens menu's tooltip, so a
  card left on yesterday's lens is easy to spot.

### Fixed
- **Every camera was being connected to twice**, which was invisible
  over the Web Remote interface but twice the traffic.

## 1.7.0 — 2026-09-24

### Added
- **The axis keys are in the toolbar**, quietly: ⌘ K and ⌥ Tint, each
  lighting up while you hold it, so the lock shows as well as reminds.
- **Rename a camera from the sidebar.** Double-click its name, the way
  its address already works. Return saves, Escape cancels, and clicking
  away saves.

## 1.6.0 — 2026-09-18

### Added
- **Kelvin-only and tint-only drags.** Hold Command while dragging for
  kelvin alone, Option for tint alone.
- **Cameras are named after themselves.** A camera that reports its index
  letter is called "B Cam" and so on, until you give it a name of your
  own.
- **Zero Kelvin and Zero Tint on every card.** On a camera they put that
  axis back to neutral; on the master they undo its shift on that axis.
- **White balance presets on every camera's menu**, the camera's own when
  it reports them and the usual four when it doesn't.

### Changed
- **Zeroing the master undoes what it did.** It used to drop the handle
  back in the middle and leave the shift on the cameras. It now takes its
  own shift back off the linked cameras; what you dialled on each camera
  by hand stays. The master's menu has lost its colour temperatures,
  which meant nothing on a control that only ever shifts.
- **Fine lights up in the accent colour.** The system's "on" grey for a
  toolbar button is too quiet to catch across a cart.
- **The wheels move at half the speed.** Dragging tracked the wheel one
  for one, which is more than the hand wants when matching by eye. Fine
  is unchanged, so it's finer again by the same margin as before.
- **The master puck stays where you put it, and reads out a shift.** It
  sat at the linked cameras' average, so dialling one camera by hand
  dragged the master around with it. The master moves cameras by a shift,
  so it's a handle rather than a reading: it now sits in the middle of
  its wheel at zero, only moves when you move it, and its readouts say
  how far the rig has been shifted (+200 K, +0.5 CC) rather than a colour
  temperature. Zero the Master, in its menu, puts the handle back in the
  middle without moving a camera. A master move still shifts every linked
  camera equally and still stops at the first camera's limit.
- **The ND list comes from the camera.** A camera that reports its
  filters offers those; only one that reports none falls back to the
  ALEXA 35's.

## 1.5.0 — 2026-09-18

### Changed
- **No lens button on the master card.** The master has no lens, so the
  row is blank space there; it keeps the cards the same height and the EI
  sliders lined up. The lens list is still in each camera's lens menu.

## 1.5.0 — 2026-09-18

### Added
- **Internal ND offsets.** Each card now carries the ND in that camera
  beside its lens — No ND, 0.6, 1.2, 1.8. An ND stays with the body, so
  its offsets are that camera's alone: match the camera with the ND in
  and click the orange amount to set it. ND and lens offsets add up.
- **Kelvin follows the ND in the camera, and can move it.** Turn the ND
  wheel on the camera and Kelvin sees the filter change and applies that
  camera's offset for it, with nothing to tell the app; choosing an ND in
  Kelvin moves the filter in the camera. On a camera that reports no
  filter, the ND is just something you tell Kelvin, as before.

### Changed
- **No lens button on the master card.** The master has no lens, so the
  row is blank space there; it keeps the cards the same height and the EI
  sliders lined up. The lens list is still in each camera's lens menu.

### Fixed
- **What you've dialled clears as soon as it's applied.** The amount
  beside the lens is worked out from a value the card wasn't watching, so
  it sat there stale until something else redrew the card.

## 1.4.4 — 2026-09-18

### Fixed
- **The window fits the cards again.** The lens row, added in 1.4.0, made
  every camera card taller than the master, and the window still ended at
  the bottom of the master: the cards were cut off. The master now has a
  row of its own (Lens Offsets…, which opens the list), so the cards are
  the same height again, and the window fits whichever card is tallest so
  this can't cut one off again.
- **Fine can't go missing.** It's now in the View menu (⌥⌘F) as well as
  the toolbar, and the two toolbar buttons are separate items rather than
  a group, so a crowded toolbar can't drop Fine while keeping Link All.

## 1.4.3 — 2026-09-18

### Fixed
- **The walkthrough's "Or type it" page points at the readouts again.**
  The lens row, added in 1.4.0, had taken over the marker the tour aims
  at, so the page spotlighted the lens menu instead. The same slip left
  the kelvin and tint fields editable on an offline camera.

## 1.4.2 — 2026-09-18

### Changed
- **It's called kelvin, the way the camera does.** The walkthrough, the
  guide, the public page and the Tangent panel's controls all say kelvin
  rather than colour temperature, so the app and the camera use one word
  for the same setting. The panel's displays read "A K", "Rig K", and
  the readouts on the cards are unchanged.
- **Lens offsets read in kelvin, not mireds.** Nothing on screen says
  mired any more. A correction you've dialled shows as the change you
  actually made — "Apply +530 K" — and a lens in the menu shows what it
  is worth on that camera where it sits now; the lens list shows each one
  at 5600 K. An offset is still held as a fixed amount of warming, so it
  holds at any kelvin, which is why the number it is worth moves with the
  look.

## 1.4.1 — 2026-09-18

### Changed
- **The walkthrough covers lenses.** Two pages after EI: one pointing at
  the lens on a card, and one on setting an offset — pick a zero lens,
  put a new lens on, match it, apply it.

## 1.4.0 — 2026-09-18

### Added
- **Lens offsets.** Each camera card has the lens that's on it. Choosing
  a different one moves that camera by the difference between the two
  lenses' casts, so a match survives a lens change. Match a camera after
  putting a lens on and the correction shows beside the lens name; fold
  it into that lens and every camera that takes the lens gets it, or
  apply it to one body only when that body really does see the lens
  differently. New Lens puts a lens on the camera with no offset and
  opens nothing over the window, so the wheel is there while you set it,
  and one lens can be made the zero every other lens is measured from.
  Each lens also holds its make, model and serial, so an offset belongs
  to the copy it was measured on. Offsets are kept in mireds and CC, so they hold at any
  colour temperature, and moving the master moves the look without
  touching them.

## 1.3.0 — 2026-09-18

### Added
- **Tangent panel support.** With Tangent Hub installed, an Element,
  Wave or Ripple panel finds Kelvin by itself. In Camera mode ball 1 is
  the camera selected in the sidebar; in Rig mode ball 1 is the master
  and balls 2 and 3 are cameras you cycle with the buttons beside them.
  Rings set EI, and the panel's displays name the camera each ball is on
  and show its colour temperature and tint. One count is one mired, so a
  turn shifts the light by as much at 3200 K as at 8000 K. Every move
  goes through the same code as the wheels, so nothing the panel does is
  out of step with the window. Tangent Mapper can remap all of it, and
  Window › Use Tangent Panel turns it off, and the walkthrough has a page
  on it.

## 1.2.4 — 2026-09-16

### Added
- **Change a camera's address in the sidebar.** Double-click it, type the
  new one and press Return; Escape cancels. The camera reconnects at the
  new address and keeps its name, colour and link. An empty address, or
  one another camera already has, is refused.

## 1.2.3 — 2026-09-16

### Changed
- **No zoom controls.** The magnifying glass buttons are gone from the
  toolbar, and Bigger and Smaller Wheels from the Window menu. The cards
  still scale by dragging the window's edge, and Fit Window to Wheels
  (⌘0) still snaps the window back to them.

## 1.2.2 — 2026-09-16

### Changed
- **A new window opens at its smallest size.** With no remembered
  window, Kelvin used to open at a fixed 1400 × 880. It now opens with
  every card at its minimum width, and that's also the default card size,
  so the window doesn't open small and then grow. Card sizes you've
  already set are kept, and a window you've used before still reopens
  where you left it.

## 1.2.1 — 2026-09-16

### Added
- **Buy Me a Beer.** A code to point a phone at, at the end of the
  walkthrough and in Help › Buy Me a Beer. Deliberately not a link:
  Kelvin doesn't send anybody to a payment page.

### Changed
- **The toolbar's zoom slider is gone.** The two magnifying glass
  buttons, ⌘= and ⌘−, and dragging the window's edge already scale the
  cards, and the slider was the widest thing in the toolbar for the
  least use.
- **Fine is a button with its name on it.** As a bare icon it was
  indistinguishable from the plain buttons beside it, and an unlit
  toggle gave no sign it could be switched on.

### Fixed
- **No more resize on launch.** The window is restored at whatever size
  it was last left, which is rarely what the cards need, and the first
  fit animated that difference — measured from one saved frame, the
  window slid through twelve sizes over about half a second. That fit
  happens without animation now, so the window simply opens at the right
  size. Fits you cause, like adding a camera, still animate.

## 1.2.0 — 2026-09-16

### Changed
- **The app is called Kelvin.** CamMatch sat too close to TCMatch, the
  timecode app, for two apps that live on the same cart. Your cameras,
  window size and Local Network permission carry over: the app keeps the
  identity it has always had underneath. Downloads have moved with it,
  to github.com/Kunkles/Kelvin-releases.

## 1.1.0 — 2026-09-15

### Added
- **A walkthrough.** The first launch dims the window and spotlights each
  control in turn, with a card saying what it's for, the way Ringr's tour
  does. It runs on two practice cameras that never touch the network and
  are removed when it ends; your own cameras are hidden, not removed,
  while it's open. It stays in Help › CamMatch Walkthrough.

## 1.0.0 — 2026-09-15

The first release.

### Added
- **A wheel for every camera.** Add cameras by IP address. Each gets a
  card with a colour wheel laid out like a vectorscope, colour
  temperature and tint readouts you can type into, and a menu with the
  camera's own white balance presets. The other cameras show as dots on
  every wheel.
- **Link cameras to a master wheel.** Moving the master moves every
  linked camera by the same shift, in mireds and CC, so a match made by
  eye survives global changes. It stops at the end of any camera's range
  instead of breaking the match.
- **EI sliders** with a magnet tick at each EI the camera can take and
  800 in the middle. The master EI slider moves linked cameras by stops,
  and **Link EI** turns that off while white balance stays linked.
- **Cards that scale together** from the toolbar, ⌘= and ⌘−, or by
  dragging the window's edge, with the window fitting itself to them.
- **Fine control:** hold Shift or turn on Fine to drag at a fifth of the
  speed, and step with the arrow keys.
- CamMatch remembers your cameras, which are linked, and the card size.
