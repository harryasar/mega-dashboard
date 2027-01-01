# Changelog

## 1.19.4 — 2027-01-01

### Fixed
- **Custom pages preserved on update.** Manually added views outside the Studio (such as custom clock/screensaver views) are now preserved and registered as manual pages during dashboard updates, new-device rebuilds and Studio edits instead of being dropped.

## 1.19.3 — 2026-12-30

### Fixed
- **Map editor selection handle.** The resize circle in *Points* mode now appears immediately when you press an icon, without having to move it first, and it keeps a constant size while the icon itself grows or shrinks. The selection frame is visible again and also keeps a constant thickness.

## 1.19.2 — 2026-12-30

### Added
- **Every icon visible in the map editor.** In the 3D floor-plan editor, *Points* mode now renders every point the way it looks on the dashboard — button-card custom fields and templates, state icons, badges and labels, images and unknown custom cards — not only hand-made lamp icons, so you always see what you are moving.
- **Resize icons on the map.** The selected point has a corner handle: drag out to make the icon bigger, in to make it smaller, with a *Size* slider in the side panel for every point type.
- **Your own icon.** Any point can get a custom icon: upload a PNG/JPG/WebP/SVG or paste an image address. It is stored in the dashboard configuration itself, shows immediately in *Points* mode, and can be removed to return to the previous look.

## 1.19.1 — 2026-12-30

### Fixed
- **Custom icons in the map editor.** In the 3D floor-plan editor, the *Points* mode now shows the actual custom SVG/image icon of a point (for example a hand-made lamp) instead of only a name label, so you can see what you are moving. The name appears on hover/selection and dragging works as before.

## 1.19.0 — 2026-12-11

### Added
- **Smart suggestions.** The dashboard now notices obvious things and offers a one-tap fix: an air conditioner and a radiator in the same room chasing the same temperature (it suggests dropping the radiator to a base temperature), a room below target with its radiator off, and an open window while heating runs. Suggestions are offers only, never automatic actions; at most two at a time, dismissed ones stay hidden for 24 hours. They rely on devices having an area in Home Assistant — without an area, the rule stays silent.
- **Quick actions on long press.** Holding a card with an entity (light, climate, camera, cover, lock) opens a small action menu. On cards that already have their own hold action (such as more-info), the two may overlap — please report if that gets in the way.
- **Haptic feedback.** A short vibration on phones/tablets when you toggle or act, with a setting to turn it off.

### Changed
- **Faster on every screen — desktop, tablet and phone.** Sections below the fold render when you approach them (`content-visibility`), including on older and hand-made dashboards without regeneration; camera sections stay live off-screen. Status counters are cached longer and shared, navigation icons warm up quietly in idle time, and large-area blur is lighter on narrow/touch screens.
- **Smoother and calmer.** Softer press feedback with the same easing as the page cascade (hover on desktop, touch on tablet/phone), skeleton blocks if a page takes a moment to build, quieter section headings, more readable secondary text, tabular numbers that no longer dance, and values that roll gently to their new reading on small changes. Reduced-motion is respected throughout.

## 1.18.10 — 2026-12-11

### Fixed
- **Cascade page animation actually cascades.** The zones are now read from where Home Assistant keeps card configuration (`_config`), so the staggered fade-and-rise from 1.18.9 really runs zone by zone instead of fading the whole page at once. Dashboards from older generations without zone markers cascade their page sections instead (the top bar stays put), and the animation is slightly more pronounced.

## 1.18.9 — 2026-12-11

### Changed
- **Cascade page animation.** When you switch pages, the zones now enter one after another with a short fade-and-rise (opacity and transform only), so navigation feels fluid instead of snapping. It works right after updating, respects reduced-motion, and never hides content if anything goes wrong.
- **Sliding navigation pill.** The top bar and side rail now use a new `mega-nav` card: the active section highlight glides behind the buttons and starts moving the moment you tap, before the page changes. Groups, “More”, external links, phone layout and keyboard navigation are unchanged. This needs a dashboard regeneration (“Update dashboard”) to appear, because the top bar is generated; manually changed tab buttons return to the generated layout.

## 1.18.8 — 2026-12-11

### Changed
- **Radiator / TRV cards for tablets.** Quick temperature buttons from 18° to 30° set the target in one tap (turning the TRV on first if needed), with larger ± controls, a clearer target display, and valve position and battery when available.
- **Current TRV entities after a gateway change.** If a saved Climate module points to old or missing gateway entities, it is regenerated with the current radiator and air-conditioner entities found in Home Assistant. Battery and valve sensors are also matched by entity name when they are not on the same device.

## 1.18.7 — 2026-12-09

### Fixed
- **Dashboard update notice.** The “dashboard can be updated” notice is no longer blocked by the new-devices check, transient check failures are retried, and manually changed modules no longer silently hide a new layout — the notice now warns that they will return to their defaults.

## 1.18.6 — 2026-12-09

### Changed
- **Camera strip on phones.** The mobile camera list under the player now matches the *Recent detections* strip: compact 172×97 thumbnails in one sideways-scrolling row. Wider screens keep the previous layout.

## 1.18.5 — 2026-12-09

### Changed
- **Camera carousel on phones.** On the Cameras page, the camera list under the player is now one streaming-style horizontal row you swipe sideways, instead of a grid extending down the page. Wider screens keep the previous layout.

## 1.18.4 — 2026-12-09

### Changed
- **Faster, calmer scrolling on phones.** Quick tiles now come right after the top bar on the phone Overview, the last content clears the floating button, card shadows and press effects are lighter, and the Studio pauses its heavy overlay scanning while you scroll.
- **Less background work.** The home status is calculated once and cached briefly instead of scanning every Home Assistant state for each template, cameras no longer preload live video, and 3D-map animations pause off-screen.

## 1.18.3 — 2026-12-09

### Fixed
- **Phone dialogs and menus.** Error dialogs no longer stay hidden when the launcher is hidden or shrink to the map edit button, the Studio **More** menu scrolls so its last actions are reachable, and dialogs fit the screen when the editor is scaled up.
- **Studio on narrow phones.** The dock and editor bar fit small screens, the hint no longer overlaps the device bar, invisible zone labels no longer intercept taps, fields avoid iOS focus zoom, and opening a window no longer pops up the keyboard by itself.
- **Top-bar labels on phones.** The *icons only* and *active only* label settings are respected on phones too.

## 1.18.2 — 2026-12-09

### Changed
- **Easier with touch, keyboard and screen readers.** Icon buttons and form fields now have proper names, switches and selected states are announced, keyboard focus is visible, dialogs keep focus inside and return it afterwards, and messages are announced — warnings and errors stay on screen longer.
- **Clearer confirmations.** Delete, save and close questions now use Mega Dashboard dialogs with named actions instead of browser popups.
- **Phone polish.** Larger touch targets, the Studio dock and panels respect the safe area, secondary text is larger and clearer, top-bar labels no longer shrink to 8.5 px, and reduced-motion settings are respected.

## 1.18.1 — 2026-12-09

### Fixed
- **States in the dashboard's language.** Valves, lawn mowers and cameras now show their state in the dashboard's language too (open/closed, mowing/docked, recording/live), instead of falling back to Home Assistant's language.

## 1.18.0 — 2026-11-06

### Added
- **Frigate cameras.** Frigate cameras come first. Their tiles show *REC* while recording and a badge for what is in front of the camera right now (person, car, cat…). The Cameras page gets a *Recent detections* strip with the latest snapshot of each object; tap one to open it. The live view also gets Frigate's clips, snapshots and PTZ controls.
- **More for air conditioners.** When sleep, eco, turbo or quiet are separate switches of the air conditioner, they now appear under *Extra* on its card.
- **Volume on Now playing.** The big player shows the volume, and takes the progress and picture from the second copy of the same device when one copy lacks them (for example ADB and Cast for the same TV).

### Changed
- **Room names instead of device names.** A device that is the only one of its kind in a room is called by the room: “Kitchen” instead of “Kitchen Bar Lights Group”, for lights, air conditioners, radiators, players and cameras.
- **States in the dashboard's language.** When Home Assistant and the dashboard use different languages, states such as off, closed, docked, cloudy and the fan and swing modes now follow the dashboard's language.
- **Rooms in a sensible order.** Living areas come first, then bathrooms and halls, and garage, balcony and outdoor areas last.
- **Fewer duplicates.** One camera per device (the main stream, not SD or snapshot streams), no tablet camera, and no temporary scenes made by `scene.create`. Scripts that look like scenes come first under *Scenes*, without the word “Scene” in front.

## 1.17.0 — 2026-11-05

### Added
- **Talk through your cameras.** The live camera view gets a *Talk* button when the camera supports two-way audio (for example through go2rtc or Frigate). Tap it to talk, tap again to stop. Browsers allow the microphone only over HTTPS.
- **Light colors in one strip.** On Home Assistant 2026.11 and newer, a light card added from the gallery shows a color strip under the brightness when the light supports colors.
- **The AI assistant can help with problems.** On Home Assistant 2026.11 and newer, the wizard's AI step tells you that you can ask the assistant why something isn't working, so it can check the log and the system information.

### Changed
- **Names ready for the new Home Assistant.** Home Assistant 2026.11 starts building names from the device and the entity, and the old name attribute will go away later. The dashboard now uses Home Assistant's own names when the old one is missing, and the vacuum's filter, brushes and other parts show only their own names.
- **Most used** in the wizard now counts only what people turned on. Actions from Node-RED, AppDaemon and similar tools that log in as a user no longer count.

### Fixed
- **Phone:** the Assist microphone was missing from the top bar. It now sits on the right, next to the time.

## 1.16.0 — 2026-11-05

### Added
- **Easy mode in the Studio, on by default.** A tap or click selects a whole module, and its bar has only what you need: settings, move up and down, copy, hide and delete. The bottom bar is shorter, and changes apply to every screen size at once. Everything else (single elements, layers, versions for phone and tablet) is one tap away in **⋯ → All tools**, and **⋯ → Easy mode** brings the simple view back.
- **Rooms step in the wizard.** Devices that aren't in a room yet are listed with a suggested room, which comes from the device name (*Kitchen Lights* → Kitchen; *Garage Door* → a new room called Garage). Pick the ones you want and they are placed for you. If you press *Next* with picks you haven't placed, the wizard offers to place them.
- **New Home Assistant with no devices yet?** The wizard now opens with a short guide on how to add devices, phones and integrations, with a *Check again* button, instead of building an empty dashboard.
- **New devices notice.** When you add something to Home Assistant after the dashboard was made, a small card offers to add it, in the right room. The change is saved in the history, so *Restore* can undo it.
- **Update notice.** When a new version fixes how a dashboard is built, admins see a one-time *This dashboard can be updated* card with *Update*, *Later* and *No*. The old dashboard stays in the history.
- **Devices by type.** A new module lists lights, plugs, blinds and fans in groups. The Overview uses it when no room has lights yet, instead of an empty *Rooms* block.
- A freshly installed dashboard that hasn't been set up shows a big *Set it up* invitation instead of an empty page.

### Fixed
- **Light theme.** With Home Assistant's light theme, built-in cards on the dashboard (alarm, graphs, energy, lists) and the dashboard's windows were dark text on a dark background.
- The shopping list opened empty in the dashboard's own window.
- The Overview showed the climate twice.
- **Phone:** *Energy* and *System* were hard to reach. They are now tabs at the top on narrow screens, and many tabs fit without cutting their names.
- Thermostats in *Heat/Cool* mode showed "off". They now show the range (for example *21–24°*), and + / − move both ends.
- "2 devices running" was cut off in the climate summary.
- The wizard's Rooms step stopped at the first device it couldn't place.
- The new devices window lost the dashboard theme.
- A shorter wizard: the *Add-ons* step is gone (Mega Dashboard installs what it needs by itself).

## 1.15.1 — 2026-10-27

### Added
- **Anonymous install count (optional).** Once a day the app sends a random installation ID and the app and Home Assistant versions to `apps.mega-dashboard.eu` so we know how many installations and which versions are in use. No IP address, device names, rooms or personal data are stored. You can turn it off at any time in the app's *Configuration* tab (`telemetry`, or `TELEMETRY=false` with Docker) — turning it off also deletes your record from the server.

## 1.15.0 — 2026-10-23

### Added
- **Mega Dashboard now speaks German, French, Spanish, Italian and Dutch**, as well as English and Bulgarian. The wizard, the Studio, every module and all messages are translated.
- The language follows Home Assistant by itself, so a German Home Assistant gets a German dashboard from the first start. You can change it in the wizard's first step or in *Help* at any time, and the change shows at once.
- Only the language you use is downloaded (about 70 KB), so the dashboard doesn't get slower.
- The app's notifications and its settings page are translated too.
- The AI assistant answers in your language, and its safety rules for locks, gates and doors also recognise scripts and scenes named in any of the seven languages.
- Rooms named in any of these languages get the right icon (for example *Küche*, *Salon*, *Dormitorio*, *Bagno*, *Woonkamer*).

### Fixed
- A room with one light said "1 lights".
- If you changed the language in the wizard, the bar of *See it on the dashboard* stayed in the old language.
- The wizard said "I took the language from Home Assistant" even after you picked one yourself.

## 1.14.7 — 2026-10-23

### Fixed
- **Full screen on Home Assistant 2026.10.1 and newer.** The app now ships kiosk-mode 15, which works with the new Home Assistant, and keeps kiosk-mode 14 for older versions. It picks the right one by itself and switches when you update Home Assistant, so you don't need to do anything.

### Changed
- The app now says it needs Home Assistant 2024.10 or newer, so an older Home Assistant shows that before installing instead of failing later.
- The app runs on Alpine Linux 3.24 with Python 3.14 (security updates).

## 1.14.6 — 2026-10-23

### Added
- **Suggest an idea / Report a problem.** Two new buttons in the Studio's **⋯** menu and in both *Help* windows. *Suggest an idea* opens a new idea on GitHub Discussions; *Report a problem* opens the bug form with your Mega Dashboard and Home Assistant versions already filled in.

## 1.14.5 — 2026-10-04

### Added
- **Show an animation still when the device is off.** *When it's not on* chooses between *Hide* and *Show it still*: the animation stays in place, dimmer and not moving, and starts when the device turns on. You can still tap it, for example to turn the fan on.
- New fans, TVs, sprinklers, pumps, washers and robot vacuums are shown still when off by default. Lights, doors and alarms are still hidden.
- If *When* includes *off* or *closed*, the panel warns that the animation would move while the device is off and fixes it with one tap.

## 1.14.4 — 2026-10-04

### Added
- **The animation panel says what's happening now:** *Now: off → hidden* (or *showing*), so you see at once why an animation doesn't appear.
- **Better device suggestions.** If the chosen device is off but another one from the same device is on, the panel suggests it with one tap. For example, a SHIELD's Cast player stays *off* while the screen is on, so the panel offers *Android TV* or *SHIELD Screen* instead.
- Animations are listed under *Points* too; tap one to open its settings.

### Changed
- *By attribute* offers only attributes that change, not internal ones like *supported_features*. If you pick one anyway, the panel explains why it can't work. The *When* chips show the attribute's values.

## 1.14.3 — 2026-10-04

### Added
- **Animations can be buttons.** Give a map animation a tap, double-tap or hold action, just like an icon — e.g. tap the *Lock* animation to lock or unlock the door. In the map editor choose *On tap* (*Lock / unlock*, *Details* or *Nothing*); for locks, covers and alarms it asks *Are you sure?* first unless you turn that off. Holding opens the device details. In the Studio, *Actions* offers all three.
- Animations are now selectable in the Studio like any other element on the map. *Alt*-click selects what's underneath.

### Changed
- An animation without an action still lets taps pass through to what's below it, so nothing changes for animations you've already placed.

## 1.14.2 — 2026-10-04

### Added
- **Smart animations** change their look with the device's state, so one animation is enough: *Lock* shows an open lock when unlocked, a green lock when locked and a red one when jammed; *Alarm* shows a shield when armed and the siren when triggered; the new *Air conditioner* blows cold air when cooling, warm air when heating and plain air otherwise. The library marks them as *smart*, and the panel says which looks they switch between.

### Changed
- *Unlocked* is now the smart *Lock* and shows for every lock state by default. Animations you already placed keep the states you chose.

## 1.14.1 — 2026-10-04

### Added
- **Home Assistant Container and Core.** Mega Dashboard now also runs as its own Docker container next to Home Assistant — with a long-lived token instead of Supervisor. It installs and updates the same files, resources and dashboard as the app. See *Install with Docker* in the guide.
- **New map animations:** *Locked* (a calm green lock), *Lock jammed* (a red, shaking lock), *Alarm armed* (a shield with a radar sweep) and *Gate / garage moving* (a sliding gate with a warning light) — 32 in the library now.
- Locks also offer *locking* and *unlocking*, and alarms *armed_night*, when you choose when an animation shows.

## 1.14.0 — 2026-10-04

### Added
- **Animation library for the map.** *Animations → Library* in the map editor has 26 ready animations for a smart home — light glow and rays, LED strip, fan, air conditioner (cool and heat), humidifier, TV, music, motion, presence, door, window, lock, doorbell, camera, alarm, smoke, leak, sprinklers, pool, washer, power, EV charger, fireplace, robot vacuum and blinds — with a live preview, search and categories. The ones that fit your devices are marked.
- Each animation follows a device: pick *when* it shows (any state, several states, *not* a state, or a number above or below a value — also from an attribute), or show it always. Set its colour, speed, size, rotation and brightness by night and by day.
- **Your own animation.** Upload a picture or give a link and choose an effect (pulse, spin, float, blink, glow, shake) — it works with the same device and state settings.
- **One bar for the Studio.** The two bottom bars are now one: *Add*, the page tools (Layout, Pages, Top menu, Style), the version you edit (computer, tablet, phone, *All* and copy), undo/redo, the view tools and *Save*. Groups show only the active label, every button has a tooltip with its shortcut, and rarely used actions (Advanced, Help, Hide, Close) are under *⋯*.
- **Find any action with Ctrl+K** — type a few letters (page, phone, style, save…) and press Enter. Pages are listed too.
- *Save* shows clearly when everything is saved.

### Fixed
- The map editor opens for maps embedded in another card (it said the map was not found).
- Room light corners show and can be dragged again; switching between *By room* and *Spot* keeps the shape.
- *Settings*, *Try* and *Element* in the popup editor work again, and *Try* no longer closes the editor.
- The popup editor shows popups at their real width (the clock popup looked squeezed).
- Text in the map preview panel stays in place.
- The slide-out panel no longer slides out while a Studio window is open on the right or the mouse is over the bottom bar.

## 1.13.0 — 2026-10-03

### Added
- **Right-click menu in the Studio.** Right-click any element for everything its toolbar has (settings, move, copy, hide, lock, delete) plus *Add an element after this one*, *New popup on tap*, the library, the layers, *Try* and *Hide the Studio*. Shift + right-click still opens the browser's menu.
- **Boxes and modules on their own row.** On hand-made pages, point between two rows — or above the first and below the last — and add *Box on a new row* or *Module on a new row*: a full-width row right under the top menu, between rows or under the bottom ones. Elements can be dragged there too.
- **Easy settings.** *All settings* on a card is now a friendly list with names, switches, colour and icon pickers and groups you open with an arrow — every setting the card has, including those without a form field. Add or remove a setting with one click; *JSON* stays for advanced users.
- **Column widths.** Drag the side of a column on a hand-made page to change its width (a pixel label shows the size).
- **Popups without Browser Mod.** Mega Dashboard now has its own popup: buttons that open a popup work even without Browser Mod (glass window, title, close button, closes with Esc or a tap outside; a bottom sheet on phones). With Browser Mod installed, it keeps doing the job, and popups also work from automations.
- **New popup in one click.** *New popup on tap* (right-click or *More*) gives any button or tile a popup and opens it straight in the popup editor. If tapping already does something, the popup goes on hold or double tap.
- **Slide-out panel on hand-made pages.** *Layout → Add a slide-out panel* adds the panel on the right that shows as a thin strip and slides out; put modules in it like in a box.
- Background from *Style* now applies to hand-made pages too (*As on the page* keeps their own).

### Changed
- The slide-out panel opens with a tap on phones and tablets and closes with a tap outside (before, it relied on hover).
- *Hide the Studio* slides the bars away smoothly and leaves a small *Studio* button at the bottom to bring them back.
- Menu groups, *More*, the clock's *Today* and the overview tiles open popups even without Browser Mod.

### Fixed
- **Room light corners can be removed.** Tap a corner and press the red ✕, or press Delete, or right-click it. A room keeps at least 3 corners.
- **Resizing a group of columns** on a hand-made page changes the column width instead of doing nothing.
- The popup editor shows the real content of popups made with button-card (templates written as `[[[[ … ]]]]`) instead of the template text, and new elements added to such popups keep working.

## 1.12.0 — 2026-10-03

### Added
- **Room lights on the map.** A light now lights up the room's own area on the map itself — no cut-out pictures. Draw the room's shape (corner points you drag, add with the dots between them, double-click to remove) or use a soft spot, and set softness, brightness by night and by day and the colour of the light. *Light* in the map editor adds one in one click.
- Old picture lights get *Turn into a room light*, or *Turn all old lights* at once.
- **Boxes.** On hand-made pages, the *Box* module adds a glass box with a title, and you can drop or add modules inside it — from the library or with *Add a module to the box*.

### Changed
- **Replacing the map keeps everything in place.** When you upload a new day picture of the house, the editor finds where the house sits in it and moves the room lights, points and effects with it; the night picture follows the room shapes too.
- The Studio's panels no longer cover what you edit: when the library, the layers or the settings panel is open, the page slides so the selected element stays in the free area, on computer, tablet and phone.
- On phones the settings sheet takes less of the screen.
- The *Try* bar sits above the Studio's bottom bar instead of covering the dashboard's top menu.

### Fixed
- Dragging a module from the library onto the page drops it again instead of leaving it stuck under the finger or mouse; if there is no place to drop it, a message says so.
- On a fixed-height page (for example a Wall Display), the 3D map no longer grows over the top menu.

## 1.11.3 — 2026-10-03

### Fixed
- An element made shorter than its content in the Studio (*scrolls inside*) no longer shows a grey scrollbar: it still scrolls with the mouse wheel or a finger, without the bar.

## 1.11.2 — 2026-10-03

### Fixed
- When Home Assistant's own top bar and sidebar are visible, the Studio's bars no longer cover the bottom of the dashboard: the page measures the real space between Home Assistant's header and the Studio's bars and fits into it, on computer, tablet and phone.
- Full-height pages fit under Home Assistant's visible top bar instead of running 56 px below the screen (takes effect the next time the dashboard is saved).

## 1.11.1 — 2026-10-03

### Fixed
- Card settings no longer slide sideways and cut off their left side: the tabs (*Content*, *Layout*, *Style*, *Actions*, *Visibility*, *Code*) wrap to a second row when the panel is narrow.
- In the phone and tablet versions the Studio leaves room under the page, so the last row of the dashboard is no longer hidden behind the Studio's bars.
- On phones the toolbar of a selected element on a hand-made page shows all its buttons instead of scrolling sideways.

## 1.11.0 — 2026-10-03

### Added
- **Separate computer, tablet and phone versions.** A bar above the Studio's bottom bar picks the version you edit — computer (over 1024 px), tablet (601–1024 px, upright or turned) or phone (up to 600 px). Order, position, width, spacing, colours, texts, hidden items, bars, the top bar, popups and the elements inside modules change only in that version; the canvas takes the device's size, so what you see is what the device shows. Pages, the dashboard name and the theme stay shared, and every panel says whether it edits *this version* or *all versions*.
- **All** applies a change to every version where the element is the same — even if its old value was different there, or the module sits elsewhere in the zone. A toast tells you where it went and where it was skipped.
- **⧉ Copy** copies a page, the top bar or the whole version from the one you're on to the others. Ctrl+Z undoes it.
- The Studio tour and the guide explain the versions.

### Changed
- Hiding or restyling something in one version no longer duplicates the page: the dashboard keeps one page with the differences per screen size, so it stays small and fast.
- *Hide* and *Delete* name the version they act on.
- Empty zones no longer draw an empty frame on the dashboard.
- Top-bar buttons that don't show on screens up to 900 px are marked so in the menu settings.

### Fixed
- The Studio opens on phones and upright tablets too.
- The page keeps its scroll position after a change, Undo or Redo.
- On 1024–1440 px screens the bottom bar no longer runs off the screen and *Save* stays visible.
- The bottom zone and messages are no longer covered by the Studio's bars.
- Redo returns to the version the change was made in.
- Long-press dragging with a finger no longer breaks off.
- On phones the page scrolls normally, also over the Studio's frames, and the phone's own spacing is used.
- In the popup editor the toolbar of the selected element no longer covers *Settings* and *Try*, and the header fits narrow popups.

## 1.10.1 — 2026-10-03

### Changed
- The dashboard file is about 20% smaller, so it loads faster, especially on tablets and phones.

## 1.10.0 — 2026-10-03

### Added
- **Mega Dashboard is a Home Assistant app.** In Home Assistant open *Settings → Apps → App store → ⋮ → Repositories*, add `https://apps.mega-dashboard.eu/` and install *Mega Dashboard*. The app installs the dashboard together with button-card, layout-card, card-mod, kiosk-mode, mini-graph-card and advanced-camera-card (an add-on that HACS already installed is left alone), creates a *Mega Dashboard* dashboard and keeps everything registered. HACS is no longer needed.
- On the dashboard the app creates, the setup wizard opens by itself.

## 1.9.1 — 2026-10-03

### Fixed
- The wizard no longer gets stuck on *Which devices do you use most?* when the Home Assistant logbook answers slowly. It now reads at most three days at a time, skips a day that doesn't answer within 20 seconds, shows suggestions right away and moves on with what it has after 40 seconds.

## 1.9.0 — 2026-10-03

### Added
- **Parts of a button are editable on their own.** Inside a selected card, tap the name, icon, state, label or a custom field to select just that part: drag it, nudge it with the arrow keys, resize it from the corner, or set its size, weight, colour, alignment, background, radius, padding and opacity in the panel. *Hide* fades it in the Studio and removes it on the dashboard; *Delete* takes it off the card. Alt+click goes straight to the innermost element.
- **Every bar can be managed** — the top bar, columns, bottom bar, slide-out panel and the zones of hand-made pages. Select one by its label or an empty spot in it to get a toolbar and a panel: **inner spacing (padding)** on all four sides, **outer spacing (margin)** separately, width or height (also with a handle on its edge), background and radius. *Hide* keeps the content and comes back with *Show*; *Delete* removes the bar and *Add bar* (or Ctrl+Z) brings it back. In both cases the other zones take the freed space.
- *Layout* lists all bars of the page with a switch, settings and delete.
- **The old “Top spacing” is now the top bar's padding** — four separate values that push the menu's content inward while the bar stays in place and grows taller. Existing settings are kept as the bar's outer margin.
- A notice when the browser still runs an older copy of Mega Dashboard, with a *Reload* button.
- *Help* links to [mega-dashboard.eu](https://mega-dashboard.eu/) and to [Buy me a coffee](https://buymeacoffee.com/harryasarz).

### Changed
- The centre takes the width of hidden or deleted columns; with many modules, narrow ones drop to their own row before they get too small, and nothing runs under the neighbouring bars at any screen size.
- On hand-made pages a picture card (such as the 3D map) that grows into a freed column keeps its proportions and stays centred instead of covering the top and bottom bars.
- The bottom bar keeps a sensible maximum height on full-screen pages and scrolls inside.

### Fixed
- Resizing a bar or module no longer stops halfway when the mouse passes over another element.
- A module's own root is labelled with the module's name instead of “Zone m0”.

## 1.8.0 — 2026-10-02

### Added
- **Every element is editable on its own.** Tap a module and tap again to go inside: buttons, texts, icons, nested cards, `custom_fields` and pop-up contents can each be selected, moved, resized, styled, hidden or locked. Your changes are kept as personal edits on top of what the module generates, keyed by a stable ID — they survive a new device in the module, a title or theme change, and a *Reset* per property, per element or for the whole module brings back the original. A duplicated module is fully independent.
- **Element panel with tabs** — *Content*, *Layout*, *Style*, *Actions*, *Visibility*, *Code*: size (auto/fixed/min/max, aspect ratio), spacing, offset and layer; containers as column, row, grid or free positioning over an image, with gap, alignment and wrapping; background, text and icon colours, opacity, border, radius, shadow, font; hover, press and keyboard focus without moving neighbours, colours by state, reduced motion respected. Explicit colours are kept when the accent changes. Any size or style can apply to *all screens* or only phone, tablet or desktop.
- **Breadcrumbs, Layers tree and multi-select**: page › zone › module › element; Shift-click to select several, then align, distribute, group (Ctrl+G), ungroup, duplicate (Ctrl+D), copy and paste the look (Ctrl+Alt+C / V), delete. Free elements move with drag (snap and guides, can be turned off) or the arrow keys.
- **New elements**: heading, text, description, divider, value from a device (attribute, decimals, unit, text when there is no data), button, icon, image, device, groups, grid, free area, clock, tabs and a button with a pop-up.
- **The top bar clock** is now two elements — time and date — each with position, size, font, colour, alignment, 12/24 h, seconds and date format. It ticks by itself and never reloads the dashboard.
- **Menu editor** in *Top bar*: order of the parts, tabs in any order, links and groups (sub-menus), labels, size, alignment, capital letters, the colour of the current tab, top or left (vertical) position and what happens when they don't fit — scroll, wrap to more rows, or the first ones plus *More*.
- **Pop-ups** open in an editing stage with the same tools, plus title, size, width, max height, radius, background, padding, closing on outside click and auto-close. *Try* opens the real browser_mod pop-up; without browser_mod the Studio says so.
- **Device preview** (phone 360, tablet portrait and landscape, desktop) with the live draft, and a **Test** mode where taps really work.
- **Page address** can be changed in *Pages*; the menu, groups and buttons that open the page follow.
- **Arrange automatically** in *Layout*: small modules two or three per row, large ones full width, order kept — with a preview and Ctrl+Z.

### Changed
- Overview pages with many modules in the centre now scroll inside the centre instead of running under the bottom bar; bars with more than four modules wrap.
- On a phone the clock keeps its width next to the weather, and the weather shrinks instead of overlapping.

### Fixed
- The Studio finds the current page when Home Assistant opens it by number (`/dashboard/0`).

## 1.7.0 — 2026-10-02

### Added
- **The Studio edits hand-made dashboards in place.** It now opens instead of the old editor on every dashboard. On your own pages you can select any card right on the dashboard: a second tap goes one level deeper, and a double-click opens its settings. The toolbar has settings, the parent card, up/down (left/right in a row), duplicate, delete, open the page a button leads to, and drag and drop between zones. The **+** and the *Library* add ready modules into your own columns and bars. Your cards stay as they are; only what you change is saved. *Advanced* still opens the full editor on the selected card.
- **Card settings** in the Studio use the same forms as the full editor, including the top menu parts and **pop-ups**: open a pop-up from *Inside*, edit what is in it, or put a ready module into it with *Put a module in the popup*.
- **Top spacing** in the *Top bar* panel: the gap between the top of the screen and the dashboard, for Studio pages and hand-made ones.
- **Card colour** in *Style*: *Glass*, *Solid* or *See-through*, any colour and an opacity slider — so cards stay readable on a photo background.
- **AI assistant instructions** in the wizard are now a step-by-step guide in English (models follow it best) built from what you chose: your rooms and their devices, the whole-house devices of the pages you picked, and your favourites as the default. The assistant still answers in your language. Locks, the gate, the alarm and any script or scene that opens or unlocks are listed apart and always need a clear "yes" first.

### Changed
- Locks, doors and windows, the gate, status, lights, cameras, room lights, climate rows and people get a glass panel when they sit in a wide zone, so they don't float on the background.
- The Studio clock shows the date in the dashboard language (e.g. *Петък, 2 окт 2026*).
- The bottom of a hand-made page is no longer hidden behind the Studio bar while editing.

## 1.6.1 — 2026-10-02

### Fixed
- **The Studio no longer replaces a dashboard it did not make.** Opening a hand-made dashboard in the Studio and saving used to turn every page with a known address (Overview, Cameras, Climate…) into ready modules and overwrite the shared styles and the top menu, so custom 3D maps and cards were lost. Now every page of such a dashboard stays exactly as it is, your styles and top menu are kept, and the Studio only adds the styles it is missing. A page changes only when you press *Turn into modules* on it, which now asks first.

## 1.6.0 — 2026-10-02

### Added
- **Module width** in the Studio: drag the handle on the right of a selected module to make it narrower or wider (¾, ⅔, ½, ⅓, ¼ or any twelfth). Narrow modules sit side by side; on a phone they always take a full row. Double-click the handle, or *Full width* in the module settings, to go back. The **+** between two modules on the same row works too.
- **Hints** at the bottom of the Studio that say what you can do right now (nothing selected, a module selected, Library, Layout, Look, unsaved changes). Close them with ×, turn them back on in *Help*.
- **Language** is asked on first open (English or Bulgarian, the Home Assistant language is preselected), in the first wizard screen, and can be changed any time in the Studio's *Help*.
- **Full screen** in the Studio's *Top bar* panel: hide the Home Assistant header and the sidebar separately. Turning one on also adds the *HA menu* button so administrators can always get back.
- The **accent colour** now has a live example with numbered markers (selected tab, heading bar, switches that are on, selected modes) in the wizard and in *Look*, and it also tints glass card borders and switches.

### Changed
- **Cameras page**: the big viewer and the camera list fit the screen; the list scrolls inside its column and shows as many cameras as you choose; *Recent snapshots* is one row that scrolls sideways.
- *Full screen* now hides the Home Assistant sidebar too. Dashboards made by earlier versions with full screen get it on the next save.
- On a phone the page tabs in the top bar share the width evenly and long names wrap, so they never run out of the bar.

### Fixed
- *Configuration error* on the cameras page with newer Advanced Camera Card versions (`live.auto_unmute`). Open the dashboard in the Studio and save once to fix an existing one.

## 1.5.0 — 2026-10-02

### Added
- **Studio**: edit the dashboard right on the dashboard. Pages are made of zones (columns, a bottom bar, a slide-out side panel) and zones hold **modules** — 36 ready blocks (rooms, lights, scenes, cameras, climate, radiators, media, energy, locks, doors and windows, people, weather, to-do, vacuum, system and more) that fill themselves with your devices.
  - Select a module to get a toolbar: settings, up/down, duplicate, hide, delete, and *Advanced* for the full editor.
  - **+** between modules, a **Library** with a live preview of every module, and drag and drop with mouse and touch.
  - **Layout** presets (Like Overview, Cameras, One column, Two columns), zones on and off, and **Pages**, **Top menu** and **Look** panels.
  - Simple settings for each module (title, devices, rooms, options) and *Default settings*. A module changed by hand in Advanced mode is kept as it is.
  - Nothing is saved until *Save*; undo and redo for every step. On a phone the panels open as bottom sheets.
- **Wizard** with ten screens: where the dashboard will be viewed, the devices you use most (from the last 14 days of the logbook, only actions by a person), rooms in your order, pages and modules, a picture of your home with a guide and a ready AI image prompt, the look, an AI assistant, a home check and add-ons. *See it on the dashboard* shows the result before saving, and a three-step tour follows.
- **AI assistant** (optional): ChatGPT, Claude, Gemini or Ollama with your own key. The wizard writes instructions for your home (rooms, devices, most used), connects the provider in Home Assistant, creates the assistant and, if you want, makes it the main Assist pipeline.
- **Home check**: batteries below 20%, devices that don't respond, lights without a room (put them in rooms in one go) and tips.
- **HA menu** button in the dashboard's top bar (administrators only): with kiosk-mode it brings back the Home Assistant header for the current page, otherwise it toggles the sidebar.
- New guide where every step has *Show me*.

### Changed
- The *Settings* button follows the sidebar in all four states (docked, collapsed, hidden, phone drawer) and hides when the dashboard's top bar has its own ⚙️, which opens the Studio.
- The previous editor is now **Advanced mode**, with a *Studio* button to go back.

## 1.4.0 — 2026-10-01

### Added
- **Starter dashboard**: a wizard that builds a complete dashboard in the Mega Dashboard style from your areas and devices — a top bar with clock, page tabs, energy, system, voice and weather; *Overview* with rooms and their lights (or a 3D map of your home), status, people and a bottom bar; and *Cameras*, *Climate*, *Media*, *Energy* and *System* pages. It asks which pages and rooms you want, an optional picture of your home, and full screen. Works on desktop and phone.
- The starter installs missing add-ons (button-card, layout-card, card-mod and kiosk-mode) through HACS after you confirm, then saves and reloads.
- It opens by itself on an empty dashboard, and is in *Help* and the first guide step.

### Changed
- A new or automatically generated dashboard now opens in the editor (with the starter) instead of showing an error.

## 1.3.2 — 2026-10-01

### Fixed
- The *Settings* button was hard to see once the guide had been seen, and sat on top of the Home Assistant sidebar (profile and notifications). It is now clearly visible and moves next to the docked sidebar.

## 1.3.1 — 2026-10-01

### Changed
- *Help* shows the author and website ([homenetcloud.eu](https://homenetcloud.eu)) next to the version.
- New README with *Open in HACS* buttons, getting started, settings and troubleshooting, a full Bulgarian README, and issue templates.

## 1.3.0 — 2026-10-01

### Added
- **Step-by-step guide** for new users. It opens the first time you open the editor and is always available from *Help* and `Ctrl+K`. Nine short steps: how the editor works, which add-ons are installed, pages, a menu between pages, cards, *Pick on the page*, the 3D map, phone/tablet layout and saving. Each step has a button that does it for you.
- Card gallery: **3D map / floor plan** — upload a picture of your home and get an empty map with an *Edit* button, ready for the map editor.
- Until the guide has been seen, the *Settings* button on the dashboard is shown with its label, so it is easy to find.

### Fixed
- *Top bar* in the tree can be collapsed again.
- *Pick on the page*: the hint, the highlight and the name label lost their colours (they were transparent over the dashboard). They are readable again, the highlight is stronger, and the hint moves to the bottom when you point at something near the top.
- *Show on the page* lost its colours the same way.
- Live preview on *Phone*, *Tablet* and *Laptop* also applies the chosen width to styles that cards create while they run (for example from JavaScript templates), so e.g. the weather row in the top bar is laid out like on a real phone.

## 1.2.2 — 2026-10-01

### Fixed
- Live preview on *Phone*, *Tablet* and *Laptop* now shows cards as they really look on that screen. `@media` rules (in `extra_styles` / `card_mod`) and layout-card `mediaquery` used to follow the browser window instead of the chosen preview width.
- *Top menu* preview uses the real top bar from the open page, including its own `card_mod`, so the phone layout (clock and buttons, tabs, weather on separate rows) shows up correctly.
- *Tablet* and *Laptop* preview are scaled down when the preview area is narrower than the chosen width, instead of squeezing the card.

## 1.2.1 — 2026-10-01

### Fixed
- If an old manual copy (1.1.0 or earlier) is still added as a resource next to the HACS one, only one copy runs now — no more two settings buttons. The console tells you which resource to remove.

## 1.2.0 — 2026-10-01

### Added
- **Editor look** (*General settings → Editor look*) — glass, solid, black (OLED), light or *Like HA* theme; ten accent colours or any custom colour; background opacity; four text/button sizes. Stored in your HA user and applied instantly to both editors and all dialogs. Text on the accent colour switches between white and dark automatically so it stays readable.
- Map editor: **redo** (`Ctrl+Y` / `Ctrl+Shift+Z` and a toolbar button), `Backspace` removes the selected point, `Ctrl+S` saves.
- Conditional cards show what they depend on in the tree (e.g. *Only on Phone*, *Only for 2 users*).

### Fixed
- Undo/redo restored the selection and page incorrectly after some changes; a failed change is now rolled back with a message instead of leaving a half-applied state.
- Saving twice quickly no longer writes twice; edits made while a save is in progress are kept as unsaved instead of being marked saved.
- History is written only after the dashboard itself has been saved, and a failed history write no longer blocks saving.
- Move / duplicate / remove now work on cards wrapped in a `conditional` card.
- Restoring a hidden card whose place no longer exists puts it at the end of the page instead of failing.
- *New card* on panel and strategy pages, and on sections without a card list.
- Visibility: switching screens no longer drops users that are currently inactive.
- Pick on the page now works with touch; clicks that were lost while a text field was being committed are delivered.
- Keyboard shortcuts work with a Cyrillic layout and no longer fire while typing in a field.
- Map editor: moving a point no longer drags the light/AC effects of another point with the same device; X/Y fields ignore invalid numbers; sliders create one undo step per drag; the map image error state, saving state and late-loading history are handled.
- Map editor: saving checks that the map was not moved to another place in the meantime, and adds `entity: sun.sun` when day/night images need it.
- Map editor: the point filter keeps the keyboard open on phones.
- Tablets: the toolbar title no longer overlaps the buttons.
- Phones: text fields use 16px so iOS no longer zooms the page when you tap one.
- Larger text sizes: the layout adapts to the space actually available, dialogs fit the screen and dragging stays under the finger.
- The preferences loaded from HA no longer overwrite a change made in the first seconds after opening the page; the language follows a change of the HA profile language.
- The file is ignored if it is loaded twice (e.g. a manual resource and a HACS one).

### Changed
- The source is split into ES modules (`src/core`, `src/dash`, `src/map`, `src/icons`) and bundled with esbuild; ESLint, unit tests and a translation check run in CI.
- English texts moved to `src/i18n/en.json`.

## 1.1.0 — 2026-10-01

### Added
- **Card gallery** — *New card* opens 24 ready-made cards built only from Home Assistant's own cards: tile (with brightness / cover / fan / HVAC features), thermostat, alarm, scenes, scripts, room (heading + sensors + every device in an area), pages menu, phone-only menu, who is home, people map, weather, sensor with graph, history, gauge, energy, to-do, calendar, media, camera, heading, text, grid, column and web page. Cards whose devices you don't have are greyed out. *Like the cards next to it* is still there.
- **Where it shows** — every card (and section) gets phone / tablet / laptop / large-screen switches and a user list. Uses HA `visibility` (same breakpoints as the HA editor); inside add-on containers that ignore it, the card is wrapped in a `conditional` card, and unwrapped again when everything is switched back on.
- **Preview by device** — phone (390px), tablet (820px) and laptop (1180px) widths in the preview, with a notice when the card is hidden at that size.
- **Icon library** in both editors — 13 curated groups, search across all 7000+ MDI icons by name and keywords (Bulgarian words too), recently used icons first. The map editor shows icons that fit the device plus *More icons…*.
- **Sections views** — max columns and dense section placement.
- **Kiosk mode on phones only** — separate switches written to `kiosk_mode.mobile_settings`.
- Text fields for heading, URL and Markdown content.

### Fixed
- Map editor: the right panel could not scroll, so the bottom settings of a point were cut off. The whole panel now scrolls with a sticky list header.
- Map editor: proper layout on tablets and phones (map on top, settings below, icon-only toolbar).
- *New card* on a page of a sections view no longer tries to insert into the page list; it goes into the last section (or a new one).

## 1.0.0 — 2026-10-01

First public release as a HACS dashboard plugin.

### Added
- **Command palette (Ctrl+K)** — search cards, pages, devices and actions from one box.
- **Redo** (Ctrl+Y / Ctrl+Shift+Z) next to undo.
- **Card toolbar** — move up/down, add a card by device, duplicate, hide, remove, and *Show on the page* (jumps to the card and outlines it).
- **Add card by device** — copies the look of a neighbouring card for the same kind of device, otherwise adds a standard tile.
- **Tabbed card settings** — Content, Actions, Style and Code (JSON with copy / format / apply).
- **General settings** — dashboard title, one theme for all pages, kiosk-mode switches, device check, cleanup of unused shared styles, backup download / restore, editor preferences.
- **Page settings** — theme, subview, and *Who sees it* (per-user visibility).
- **Any map** — every `picture-elements` card with points can be opened in the map editor, not only the original 3D map; supports `sections` views and image-upload media images.
- **English and Bulgarian UI** — follows the Home Assistant language or a manual choice.
- **Responsive layout** — works from wide desktops down to phones.
- **Help & shortcuts** dialog (`?`).

### Fixed
- The live preview no longer freezes on the state from when the editor was opened.
- The default dashboard and YAML dashboards are detected correctly (YAML opens read-only; auto-generated dashboards explain how to take control).
- Map history is shared between the map pencil and the settings editor.
- Animation images use a relative path, so they work both locally and through a remote URL.
