# Chapter 1: Welcome to Omarchy!

Omarchy is an [omakase](https://manuals.omamix.org/3/omacom/76/omakase-computing) Linux distribution based on [Arch](https://archlinux.org/), the tiling window manager [Hyprland](https://hypr.land/), and the desktop construction-kit [Quickshell](https://quickshell.org/). It ships with everything a modern, savvy computer user needs to be productive immediately. From [Neovim](https://neovim.io/) (btw) to Google Chrome, [Obsidian](https://obsidian.md/) to LibreOffice, and [Hype](https://github.com/omacom/hype) to [Monologue](https://github.com/omacom/monologue). Hell, even a retro Winamp-style music player is there!

This isn't just a grab bag of preinstalled packages, though. It's a complete system designed with both aesthetics and productivity in mind. Because a _beautiful_ system is a _motivating_ system, and productivity has always been [downstream from motivation](https://world.hey.com/dhh/beautiful-motivations-6fef7c73). There's zero bloat here: Just everything I use.

It's true that developing an eye for the beauty of a TUI-heavy, theme-delighted, tiling-window-managed system like Omarchy can be an acquired taste. But that's why you're here, isn't it? To experience something a little outside of your comfort zone? To embark on a little bit of an adventure into a new way of working with computers? I hope so.

Omarchy isn't like Windows and it's not like macOS either. It's not trying to be as familiar as possible. It's trying to be beautiful and _better_. Embrace the Linux-ness of it all. Manually editing some config files, sure. Heavy on the terminal, definitely.

Let's get started with the basics.

# Chapter 2: Getting Started

Omarchy is installed using an ISO. You can choose between a full-disk install, which takes over the entire drive, or a free-space install, which puts Omarchy in the unallocated space on a drive — that's how you dual boot alongside Windows or another OS (see [dual-boot install](#chapter-50-dual-boot-install) — note that you'll need to turn off BitLocker in Windows first). Either way, the installation is always fully encrypted, and the full-disk option will wipe the selected drive, so be sure to take a backup before using an existing one!

On an Apple Silicon Mac, you install from macOS instead, with no ISO or USB stick. See [Omarchy for Apple Silicon](#omarchy-for-apple-silicon).

[Download the Omarchy ISO](https://omarchy.org/) first, put it on a USB stick (use [Rufus](https://rufus.ie/) on Windows, [balenaEtcher](https://etcher.balena.io/) on Mac, or [caligula](https://github.com/ifd3f/caligula) on Linux), and boot off the stick.

There are three ISOs, so pick the one for your machine:

- **x86** for PCs with an Intel or AMD processor.
- **ARM** for the NVIDIA DGX Spark, RTX Spark laptops from ASUS and Dell, and the Raspberry Pi 4.
- **Snapdragon** for laptops with a Qualcomm Snapdragon processor.

In mainland China, download the China edition's ISOs from [omarchy.cn](https://omarchy.cn/) instead.

Omarchy supports Secure Boot, and you [set it up](#secure-boot) once Omarchy is installed. The USB stick itself can't start with it on yet, so turn off **Secure Boot** in your UEFI settings before booting the stick, but leave **TPM 2.0** on.

Not ready to install? Press `Space` on the installer's welcome screen to try the full Omarchy desktop without touching your disks. Your machine's hardware and drivers are set up for the session, so you can test Wi-Fi, sound, themes, and apps for real.

Then answer the configuration questions, and confirm them like this:



Then select a drive for your installation, and sit back and watch the installation show go. It can be done in under a minute on the fastest modern machines, but it shouldn't take more than 5 minutes even on an older computer.



Now you're ready to Omarchy!

### Use a wired or 2.4ghz keyboard!

The full-disk encryption won't allow you to enter the password from a Bluetooth keyboard at startup. Just like you can't use a Bluetooth keyboard to enter the BIOS on a PC. You'll need a keyboard that either uses a 2.4ghz dongle or a cable (which is much nicer for latency anyway!). I personally love the [Lofree Flow84](https://www.lofree.co/products/lofree-flow-the-smoothest-mechanical-keyboard)!

### Installing for another owner

If you're setting up a machine for someone else — a family member, a new employee, a buyer — you shouldn't be answering the personal questions on their behalf. Hit `Ctrl + C` on the very first screen of the installer (the keyboard selection), and Omarchy will offer to prepare the machine for another owner instead. The system installs right away, but all the personal setup — keyboard layout, username, password — is deferred until the machine boots for the first time. The drive is still encrypted, and the password the new owner picks on that first boot becomes the encryption password too. (A machine you've already been using can be handed over without a reinstall too — see [resetting the computer](#chapter-48-security).)

### Unattended installs

The ISO can also install completely on its own — no keyboard, no wizard — when it's handed its configuration on a second drive. That's the way to treat Omarchy as a base image for VMs and fleet machines. See [unattended installs](#chapter-51-unattended-installs).

### Encryption

Omarchy is always installed with encryption. It's the safe, responsible choice for any computer that can possibly be lost or stolen. You don't want anyone with access to your hardware to be able to get your data!

For a machine that has to boot with nobody there to type the disk password, like a remote machine or one you've handed to an agent, turn on [Passwordless login](#passwordless-login) instead.

### Language

Omarchy speaks 50 languages — the same set as omarchy.org — and English is the default. To switch, open the Omarchy menu and go to _Setup > Region > Language_, or run `omarchy language <code>` in a terminal (`omarchy language list` shows the codes). The menu, desktop, and Omarchy's own notifications change language immediately, and every application you open afterwards follows too. Apps that were already open switch once you restart them.

To keep the language but write dates, times, numbers, money, units and paper sizes the way another region does (English with European dates and a 24-hour clock, say), pick a region under _Setup > Region > Formats_, where each choice shows a sample, or run `omarchy region formats <code>` (`omarchy region formats list` shows the codes). _Same as language_ goes back to the language's own formats. Like a language switch, it reaches the apps you open afterwards.

Omarchy comes in two editions. The China edition has Omarchy's China mirrors, and apps that work in mainland China in place of blocked ones, with their hotkeys; the global edition is everything else. The installer picks the China edition from a mainland China timezone. To switch, pick _China_ or _Global_ under _Setup > Region > Edition_, or run `omarchy region set cn` or `omarchy region set global`. It adds the edition's apps and hotkeys and updates the system from its mirrors straight away; developer tools such as npm, pip and Go follow after your next restart.

### Help if you're stuck

If you get stuck, you can usually find someone willing to help in the _#omarchy-help_ channel on [the community Discord](https://omarchy.org/discord).

# Chapter 3: Coming From Mac or Windows

If you've spent years on macOS or Windows, your fingers know a hundred things your brain has forgotten it ever learned. This chapter is the translation layer: where those instincts go in Omarchy. The features themselves are covered in depth elsewhere — this is just the map.

### Super is the center of everything

All the muscle memory you've built around Cmd or the Windows key transfers to one key: Super. That's the Windows key on a PC keyboard, and it's the anchor for nearly every hotkey in Omarchy.

Your Spotlight or Raycast or Start-menu reflex becomes `Super + Space`. That opens the Omarchy menu, which launches apps, changes settings, installs software, captures the screen — just about everything. Start typing to filter. `Super + Alt + Space` shows every app on one grid, the way Launchpad does. See [navigation](#chapter-4-navigation).

### No desktop icons, and the dock stays out of the way

No icons to arrange on the desktop, and the dock hides once a workspace has a window, until you push the pointer to its edge of the screen, the bottom one unless you move it (see [navigation](#chapter-4-navigation)). Apps start from a hotkey (`Super + Return` for the terminal, `Super + Shift + Return` for the browser, and `Super + K` for a list of everything that's mapped) or from the menu. The one persistent piece of UI is [the top bar](#chapter-5-the-top-bar), which covers what the menu bar, system tray, and Notification Center did for you before — and nearly every widget on it does something on left, right, and middle click.

### Windows place themselves

The biggest mindset shift: you don't drag windows around or snap them to screen halves. Open a window and it takes the whole screen. Open a second and they split it. You never fish a window out from under another one, because windows don't overlap.

When you genuinely need a floating window, `Super + T` toggles the active one out of the tiling (and back). But give the tiling a real chance first — it's the heart of the whole thing. [Navigation](#chapter-4-navigation) walks you through it.

Workspaces will feel familiar: they're macOS Spaces or Windows virtual desktops, except you'll actually use them, because `Super + 1/2/3/4` jumps straight to one and `Super + Shift + 1/2/3/4` sends the active window there. No animation delay, just instant jumps. This means that you might not even need multiple monitors, if you were used to that before.

### Copy and paste just work

On the Mac you had Cmd + C everywhere. On Windows you had Ctrl + C everywhere — except the terminal, where it kills your program. Omarchy gives you `Super + C`, `Super + X`, and `Super + V`, and they work everywhere, including the terminal. No separate reflex to learn for the shell.

Windows folks: your Win + V clipboard history lives on `Super + Ctrl + V`, and it holds images as well as text. See [unified clipboard & history](#chapter-8-unified-clipboard--history).

### The translation table

| You reach for | In Omarchy |
| ------------- | ---------- |
| Spotlight / Raycast / Start menu | `Super + Space` — the Omarchy menu |
| AirDrop | LocalSend, via `Super + Ctrl + S` — see [GUIs](#chapter-22-guis) |
| Cmd + Shift + 4 / Win + Shift + S | `Super + Ctrl + Alt + C` or `Print Screen` — see [screenshots & recording](#chapter-12-screenshots--recording) |
| Notification Center | Notification history on `Super + Shift + Alt + ,` |
| Time Machine (for the system) | Automatic [system snapshots](#chapter-47-system-snapshots) on every update |
| App Store / downloading an installer | _Install_ in the menu, or `omarchy pkg add` — see [other packages](#chapter-29-other-packages) |
| System Settings / Control Panel | _Setup_ in the menu, which edits plain config files — see [dotfiles](#chapter-31-dotfiles) |
| Finder / File Explorer | Files, on `Super + Shift + F` — see [GUIs](#chapter-22-guis) |
| Safari / Edge | Google Chrome on `Super + Shift + Return`; pick another under _Setup > Defaults > Browser_ — see [browsers](#chapter-23-browsers) |
| Preview / Photos | Omaview for pictures, video and music, Document Viewer for PDFs — see [GUIs](#chapter-22-guis) |
| TextEdit / Notepad | Plain, on `Super + Shift + N`; pick another under _Setup > Defaults > Editor_ |

### Some things really are different

A lot of settings live in text files you edit, not panels you click through. That sounds primitive until you realize it means every tweak can be seen, copied to your next machine, and put in version control. The _Setup_ menu drops you straight into the right file and restarts whatever needs restarting when you're done.

Updates come through one command — _Update > Omarchy_ — that updates Omarchy itself and every package on the system, taking a snapshot first. No per-app updaters nagging you at random. See [updates](#chapter-30-updates).

Software comes from a package manager, not from downloaded installers.

And when you close a window, the app actually quits. There's no macOS limbo where the program keeps running with no windows. `Super + W` — or `Super + Q`, if that's the finger memory you arrived with — means gone.

### On Mac hardware

Omarchy runs well on Intel Macs, and on M1, M2 and M3 Macs with Omarchy for Apple Silicon. See [Mac support](#chapter-44-mac-support). And the keyboard is kind to you: Omarchy doesn't remap anything, and Linux treats the Command key as Super, so Super sits right where Cmd always was. Your thumb won't notice the move.

### Give it two weeks

The instincts transfer faster than you'd think. Skim the [hotkeys](#chapter-7-hotkeys) chapter once, and whenever you blank on a binding, hit `Super + K` — it shows you all of them. That's the only hotkey you actually have to memorize.

# Chapter 4: Navigation

Everything in Omarchy happens via the keyboard — _EVERYTHING!_ When the system first starts, you get an empty workspace with the top bar and the dock, and you can click an app in the dock or the Omarchy logo in the bar. But the fast way is to hit `Super + Space` to reveal the Omarchy Menu, and from here you can do just about everything.

But the Omarchy menu is not even intended to be the main way to operate the system most of the time. We can get faster than that! All the most important applications are bound directly to individual hotkeys. You start the terminal with `Super + Return` and a browser with `Super + Shift + Return`. Try doing one after the other, and you'll see the magic of Hyprland's tiling in action:



You can then hit `Super + J` to stack them on top of each other instead of side by side:



Hit `Super + J` again to return them to their side-by-side positions. Then try `Super + Shift + Arrow Right` while in the browser to swap the windows.

Now try `Super + Shift + T` to start the Activity monitor. That will appear as a floating window, with a titlebar to drag it by and buttons to minimize, maximize, tile, and close it. Every floating window gets one, wherever it is. You can tile it using its tile button or `Super + T` (and hit that again to make it floating again, since a tiled window has no titlebar). Now press `Super + Shift + F` to open the file manager. You'll have a neat four-way setup:



You navigate between the window you want to be active with `Super + Arrow`. This will switch focus and move the cursor to the center of the new application. At the edge of a screen, it carries on to the monitor on that side.

If you hit `Super + Shift + 2`, you'll move the current focused application onto the second workspace. `Super + Shift + 1` moves it back. (And `Super + Shift + Alt + 2` will move the current focused application onto the second workspace without switching to it).

With more than one monitor, every monitor has workspaces 1 through 10 of its own. `Super + 2` goes to the second workspace of the monitor you're on, and each monitor's top bar shows its own workspaces and the one it's showing. `Super + Tab` cycles through the workspaces on the monitor you're on. `Super + Shift + Ctrl + Arrows` moves the window you're on to the monitor in that direction, onto the workspace it's showing, and `Super + Shift + Alt + Arrows` moves the workspace you're on over to the monitor in that direction, where it takes the same number if it's free. A monitor keeps its workspaces when you unplug it: they join another screen's, numbered after the ones it already has, and go back under their old numbers when the monitor returns.

If you hold down `Super` and use the mouse to click on a window, you'll be able to rearrange where it sits. If you hold `Super` and use the right button on the mouse, you can freely resize the window.

You close a window with `Super + W` or `Super + Q` (and close all windows with `Ctrl + Alt + Delete`).

You can also go full screen with `Super + F` or even just full-width (keeping the top bar) with `Super + Alt + F` or full-screen within a window with `Super + Ctrl + F` (good for YouTube!).

### Dwindle vs scrolling layout

Omarchy's default layout is called dwindle. It keeps all the windows you open on a single workspace visible at all times, even if it has to shrink them down.



But you can also choose to turn a workspace into the scrolling layout where windows are lined up side-by-side, beyond the visible edge of the display. Or you can make it floating, where windows overlap freely and you place them yourself.

Pressing `Super + L` turns a single workspace floating, pressing it again turns it scrolling, and a third press returns it to dwindle. `Super + Alt + L` goes through them the other way. A window that floats anyway — one you popped out with `Super + T`, or an app that always opens floating — keeps floating when the workspace goes back to tiling. The top bar marks the workspace you're on with its layout: a square for dwindle, a triangle for floating, and a circle for scrolling. Clicking that mark cycles the layout too, and so does the display key on laptops that have one.



The choice is per workspace, and it sticks. So you can keep workspace 1 on dwindle for browsing and workspace 2 on scrolling for code, and they'll come back that way after a restart.

If you wish to use the scrolling layout as the default, you can set that in `~/.config/hypr/looknfeel.lua`:

```lua
hl.config({
  general = {
    layout = "scrolling",
  },
})
```

### Floating workspaces

A floating workspace works like a traditional desktop: windows overlap, and you move and size them yourself. Each window gets a titlebar in your theme's colors, with buttons to minimize, maximize, tile, and close. `Super + M` minimizes the focused window too. A minimized window waits in the dock; click its app to bring it back. Click a window to bring it forward. Resize it from any edge or corner. Double-click a titlebar to maximize the window while keeping the top bar in view, and again to get its old size back. Chrome and other Chromium-based browsers get the same titlebar, because Omarchy sets them to use the system title bar. A browser you've switched back to its own frame skips the titlebar and uses its own header instead; `Super + Alt + F` maximizes it, and `Super + M` minimizes it.

Every workspace has a dock, with your pinned apps, everything that's running, and a grid of every app behind the apps button, which `Super + Alt + Space` and _Apps_ in the Omarchy menu open too. Right-click an app on the grid, or press `Delete`, to uninstall it. Click an app to open it, or to bring its window forward; click again to cycle through its windows. Files only brings back a window from the workspace you're on and otherwise opens a new one, and Terminal and Agent always start another, though a minimized window comes back first. Middle-click opens a new window. Drag an icon along the dock to move it; dragging a running app in among the others keeps it there. Right-click to keep an app in the dock, take it out, or quit it. The dock stays out while a workspace is empty, and once the workspace has a window it hides until the pointer reaches its edge. A fullscreen window hides it altogether. Drag the apps button toward another edge of the screen to move the dock there. Right-click it for _Position_, to pick an edge, _Layout_, to set the default layout as _Appearance > Workspace Layout_ does, and _Visibility_, to keep the dock always on, have the first app hide it, or keep it always hidden. `omarchy dock visibility always` sets that from a terminal. The icons stand bare on an empty workspace, and on a glassy shelf that blurs whatever is behind them once the workspace has a window; _Background_ in the same menu keeps them _Glassy_ or _Clear_ always instead, as _Appearance > Dock > Dock Background_ and `omarchy dock background glassy` do. The position is also under _Appearance > Dock > Dock Position_, and `omarchy dock position left` sets it from a terminal. Apps you keep in the dock are faded while they aren't running. To turn the dock off, use _Appearance > Dock > Dock Visibility > Disable Dock_ or `omarchy dock visibility off`.

New workspaces, and any you haven't given a layout of their own with `Super + L`, use the default layout. Changing the default resets every workspace without windows to it, while one with windows on it keeps the layout it has. A window minimized to the dock still counts as a window on the workspace it left. Pick it under _Appearance > Workspace Layout_: Tiling, Floating, or Scrolling. `omarchy hyprland workspace layout default scrolling` sets it from a terminal.

### Grouping windows

Windows can be grouped using `Super + G`. Once you're in a group, every window you start while that's active will belong to the group. You can move between these grouped windows using `Super + Ctrl + Arrow Left/Right` or `Super + Alt + 1/2/3/4` to go directly to grouped windows in order.

You can move a window out of the grouping with `Super + Alt + G` or disassemble the entire group by hitting `Super + G` again. Finally, you can move windows outside the group into it with `Super + Alt + Arrows`.

### Popping windows

You can pop a window out of its workspace allocation with `Super + O`. That'll pin it as a floating window that follows you on whatever workspace you go to. Great for video players and the like.



### Scratchpad workspace

There's a special full-size scratchpad workspace that overlays whatever workspace you're currently on. You access what's on it using `Super + S`, and you place windows there using `Super + Alt + S`.

It works well for controls or a terminal you want to interact with quickly without leaving the current workspace.

### Quake console

Finally, there's a half-height Quake console that drops down over whatever workspace you're currently on. Toggle it with `Super + the key above Tab` (grave on US layouts), and place a window there using `Super + Shift + the key above Tab`.

The first time it opens, it starts your default agent, or asks you to pick one if you haven't chosen one yet. While the console holds a single window, it drops down as a centered panel rather than spanning the screen. Put a second app on it and it goes back to the full width, so the two have room to sit side by side.

To move a window off either the scratchpad or the console, send it directly to another workspace with something like `Super + Shift + 1`.

### It takes some getting used to!

It takes a little while to get used to navigating your desktop like this, but once you do, it'll be hard to go back to a traditional mouse-driven desktop experience!

# Chapter 5: The Top Bar

The strip along the top of your screen is the Omarchy bar. It's not a bolted-on status bar but part of the Omarchy shell, the single long-running Quickshell process that also draws the menu, the notifications, the OSD popups, and the lock screen. That's why it themes perfectly with everything else and why a panel opens instantly instead of spawning a new app.

It's also the one piece of the desktop that's always on screen, so it's worth knowing what all those little glyphs do.

## What's on it by default

The bar has three sections. On the left sits the Omarchy logo (the menu launcher) and the workspace indicators. In the center you get the status indicators, the clock, Elsewhen (a world clock), the weather, and an Omarchy update badge. On the right: the system tray, the keyboard layout (when more than one layout or input method is configured), agents, bluetooth, audio, network, display, and power.

A few of those only show up when they have something to say. The keyboard layout appears only if you've configured more than one layout or input method. The update badge appears only when there's an Omarchy update waiting. Two more widgets sit on the right and only show up when they apply: a camera widget while your webcam is in use, with gamma, contrast, and saturation for its picture, and a Shure MV7+ widget while that microphone is plugged in.

## Clicking around

Nearly every widget does something on left, right, and middle click, and several respond to scrolling. This is the part people miss — the right and middle buttons are where a lot of the good stuff hides.

| Widget | Left | Right | Middle / scroll |
| --- | --- | --- | --- |
| Menu | Omarchy menu | New terminal | — |
| Workspaces | Focus that workspace on this monitor | — | Scroll: next/previous workspace |
| Clock | Calendar popup | Cycle the label format | Middle: timezone picker |
| World clock | World clock panel | Refresh | Middle: refresh |
| Weather | Forecast popup | Full weather as a notification | Middle: refresh |
| Audio | Audio panel | Mute | Middle: panel · scroll: volume |
| Microphone | Mute the mic | — | Middle: audio panel · scroll: input volume |
| Network | Network panel | — | — |
| Bluetooth | Bluetooth panel | Toggle the radio | — |
| Display | Display panel | — | Scroll: brightness |
| Power | Power panel | Toggle the battery percentage | — |
| Media | Play/pause | Cover-art popup | Middle: next · scroll: prev/next |
| Agents | Agents panel | Launch your agent | Middle: refresh usage |
| Tray | Hover to reveal the drawer | Right on the chevron to manage | — |
| Omarchy update | Run the update | — | — |

Not everything in that table is on your bar out of the box. The media widget (MPRIS now-playing, with a scrolling track and artist) and the microphone widget are both built in but off by default — add them if you want them, as described below.

## The panels

Clicking a bar icon opens a panel, which is a proper popup with sliders, lists, and keyboard navigation rather than a tooltip. Each one also has a hotkey, so you never have to aim at a 16-pixel glyph:

| Hotkey | Panel |
| --- | --- |
| `Super + Ctrl + A` | Audio |
| `Super + Ctrl + N` | Network |
| `Super + Ctrl + B` | Bluetooth |
| `Super + Ctrl + D` | Display |
| `Super + Ctrl + P` | Power |
| `Super + Ctrl + Alt + D` | Calendar |
| `Super + Ctrl + Alt + E` | World clock |
| `Super + Ctrl + X` | Agents |
| `Super + Ctrl + 1-9` | Toggle the nth panel in the right section |

The panels aren't read-outs. They're where you actually do the thing:

- **Audio** has a master volume slider, an output-device picker, and a per-app mixer, so you can turn down that one browser tab without touching everything else.
- **Network** scans for Wi-Fi, shows signal strength, connects, and lets you pick a DNS provider.
- **Bluetooth** lists your devices with connect/disconnect and battery levels.
- **Power** shows your battery's charge, size, and health, charts the last 24 hours of battery level and time on power (hover an hour to see what it used) alongside your screen-on time, shows how much battery the last sleep used, limits charging to spare the battery (with a one-time top-up to 100% for when you travel), and switches power profiles (it remembers a separate choice for battery and AC).
- **Display** shows one display at a time, with its brightness, text size, scale, resolution, and refresh rate. With more than one screen, a map below shows them all at their relative sizes: drag one next to another to arrange them, right-click one to rotate it, or switch the whole setup between Extend and Mirror. See [monitors](#chapter-33-monitors) for the deeper story.
- **Clock** opens a month grid with ISO week numbers and month stepping.
- **World clock** keeps a row per city, with its weather and how its day is going. Search finds towns as well as time zones, so Fort Lauderdale is Fort Lauderdale and not New York. If the line at the top names the wrong city, click it and say where you are; pick somewhere on another time zone and the system clock moves there too, which is handy when you travel. Hover a city and click the person button to say who lives there — plain names, or `@` GitHub handles to bring their faces along.

Every panel takes the keyboard as well as the mouse: arrows move, Return activates, Tab steps to the neighbouring panel, and Escape closes.

`Super + Ctrl + 1-9` counts panels left to right in the right section, skipping the tray since it has no panel of its own. So the number matches the icon you'd point at.

### Tailscale and Dropbox

Two more widgets appear on the bar only once you install the matching service from **Install → Service**, and both are worth knowing about because they do more than report status.

The **Tailscale** panel connects and disconnects the tailnet, switches between accounts, and picks an exit node (your own machines and Mullvad regions both show up in that list). It also browses your machines — and with one selected, `s` sends files to it over Taildrop, which is the fastest way to move a file to your phone or another laptop. `c` copies the machine's IP, `n` its name, and `d` its full DNS name. There's a send button on each machine row too, if you'd rather click. The same thing from the terminal is `omarchy tailscale send <machine> [file...]`.

The **Dropbox** panel handles login, shows how much storage you've used, and lists recently synced files.

Removing either service takes its widget back off the bar.

## Indicators

The little cluster in the center is the indicators widget. These are status glyphs for modes you've turned on: do not disturb, night light, a queued [reminder](#chapter-9-reminders), an active screen recording, and stay awake, plus red warnings while passwordless sudo or [passwordless login](#passwordless-login) is on. They light up when the mode is active and otherwise stay out of the way — hover just beside them, where the inactive ones would sit, to peek at those. Clicking an indicator toggles that mode. One more is status only: a remote session lights up red while someone is connected to this machine through gliff.

If you'd rather they were always visible, set `alwaysShow` to `true` on the widget. And if you only care about some of them, list the ones you want in `items`: `["Dnd", "Reminder", "NightLight"]`. You can have more than one indicators widget, so different sections can show different subsets.

## Rearranging the bar

The bar configures itself. You don't have to open a config file to move things.

Grab an empty patch of the bar around the center and drag it toward another screen edge, and the bar moves there — left, right, top, or bottom all work, and every widget adapts (vertical bars fall back to compact icon-only forms). A click-and-hold starts the same drag. Double-left-click that same empty space to cycle the bar background from clear to glassy to opaque. And drag any widget to reorder it or throw it into another section; the other widgets slide apart to make room where it will land.

The middle of the bar is a box: whatever is in it stays centered as one group, and the widgets either side of it hang off its edges. While you drag a widget the box shows as an outline, or a line across the bar when it's empty, and you can drop into it or beside it. When a drop would land in the box, the box grows to take the widget in.

A widget you want around but not always in view can go in the tray's drawer: drag it onto the tray, and the drawer opens to take it. It sits there after the app icons, shows up whenever the drawer does, and keeps its drawer open while its panel is up. Drag it back out onto the bar to put it back.

If you'd rather pick from a menu, **Appearance → Menu Bar** has the position, and **Bar Background** picks how the bar is drawn: **Opaque Bar**, **Glassy Bar** (see-through, with what's behind it blurred), or **Clear Bar**.

The same things have commands, which is what you want for a [dotfiles](#chapter-31-dotfiles) setup:

```bash
omarchy bar position bottom
omarchy bar background glassy  # opaque, glassy, none, or cycle
omarchy bar move omarchy.weather --section centerBegin --index 0
omarchy bar move omarchy.bluetooth --section tray  # into the tray's drawer
omarchy bar set omarchy.clock format "HH:mm"
omarchy bar defaults          # back to the shipped layout
```

To add or remove a widget entirely, use the plugin commands. `omarchy plugin list` prints every widget the shell knows about with its id, and then:

```bash
omarchy plugin enable omarchy.media --section centerEnd
omarchy plugin disable omarchy.weather
```

## Hiding the bar

`Super + Shift + Space` toggles the bar off and back on without killing the shell — panels and hotkeys keep working, you just get the pixels back. It's also in the menu under **Appearance → Menu Bar → Hide Bar**.

## The config file

All of it is stored in `~/.config/omarchy/shell.json`, under the `bar` key. Here's a trimmed version:

```json
{
  "version": 1,
  "bar": {
    "position": "top",
    "background": "none",
    "layout": {
      "left": [{ "id": "omarchy.menu" }, { "id": "omarchy.workspaces" }],
      "centerBegin": [{ "id": "omarchy.indicators" }],
      "center": [{ "id": "omarchy.clock", "format": "HH:mm" }],
      "centerEnd": [{ "id": "omarchy.weather" }],
      "right": [{ "id": "omarchy.audio" }, { "id": "omarchy.power" }]
    }
  }
}
```

Every widget is one entry in one of the five layout arrays, and its settings sit inline on that entry — there's no separate settings file and no `config` sub-object. The clock's `format`, `formatAlt` (what right-click cycles to), and `verticalFormat` all live right there on `{ "id": "omarchy.clock" }`.

`center` is the box in the middle of the bar: everything in it is centered on the screen as one group. `centerBegin` and `centerEnd` hang off either side of the box, which is how the clock stays dead center even as the weather and update badge come and go. Put more than one widget in `center` and they're centered together; leave it empty and `centerBegin` and `centerEnd` meet in the middle of the bar.

One rule worth internalizing: **once you have your own `shell.json`, it's canonical**. Until you customize anything, the shell reads Omarchy's default file. The moment you drag a widget, run `omarchy bar`, or edit the file yourself, you own it — there's no deep merge, so new default widgets in future Omarchy releases won't appear on your bar automatically. `omarchy bar defaults` puts the shipped layout back whenever you want a clean slate.

The same file also holds your idle timings at the top level, outside the `bar` key: `idle.screensaver` and `idle.lock`, both in seconds since you went idle. So the default screensaver kicks in at 150 seconds and the lock at 300.

# Chapter 6: Themes

Omarchy comes with twenty-three beautiful themes. You can select between them via _Appearance > Theme_ in the Omarchy Menu (`Super + Space`) or hop directly to the theme selector using `Super + Ctrl + T`.

Each theme styles the desktop, terminal, neovim, activity screen (btop), your browser (Chrome, Chromium, Edge or Brave), and the entire Omarchy shell: top bar, menu, notifications, OSD, and the lock screen. (For Obsidian, you must manually select the Omarchy theme via _Appearance > Themes_ inside the app).

Themes have a set of background images that you can pick between using `Super + Ctrl + W`.

You can find even more themes on [the extra themes page](https://omarchy.org/themes/) or even [make your own theme](#chapter-43-making-your-own-theme).


_Tokyo Night_


_Catppuccin_


_Lumon_


_Ethereal_


_Everforest_


_Gruvbox_


_Miasma_


_Hackerman_


_Jade Horse_


_Kanagawa_


_Nord_


_Matte Black_


_Vantablack_


_Ristretto_


_Retro 82_


_Flexoki Light_


_Rose Pine_


_Catppuccin Latte_


_White_


_Last Horizon_


_Lupine_


_Solitude_


_Starship_

### App icons

The icons in the app launcher and dock are drawn in the colors of your theme, so they change along with it. They come from an icon set, which you pick separately from the theme under _Appearance > Icons_, from previews of each set, the same way you pick a theme:

- _Papercraft_ is the default: everything that comes installed, drawn in one style. Apps known by their logo, like Chrome, HEY, or YouTube, keep its shape and take on the theme's colors.
- _Arcade_ draws the same apps as 8-bit pixel art, like an old game console would.
- _Original_ shows every app with the icon its maker gave it.

You can install an icon set someone else has made with _Install > Style > Icons_ (or `omarchy icons install <git url>`), and remove it again under _Remove > Icons_. _Update > Extra Icons_ fetches the latest version of the sets you have installed.

To make your own, put your icons in `~/.config/omarchy/icons/<name>/`, one file per app, named after the `Icon=` line of the app's `.desktop` file. A file ending in `.svg` is shown as it is. A file ending in `.svg.tpl` is drawn in the theme's colors: write `{{ icon_main }}`, `{{ icon_mark }}`, `{{ icon_paper }}`, `{{ icon_body }}`, `{{ icon_edge }}`, `{{ icon_ink }}`, `{{ icon_shadow }}`, `{{ icon_red }}` or `{{ icon_orange }}` where a color goes. The default set in `/usr/share/omarchy/icons/papercraft/` is a good place to start from. Add a `preview.png` to show your set in the picker; without one, Omarchy draws a preview from your icons. To change a single icon of the default set, put your version in `~/.config/omarchy/icons/papercraft/`.

### Boot and login

The screen that asks for your drive password when the computer starts, and the login screen, follow the theme too. Every time you switch themes, they pick up its background, text, accent, and red colors, so there's no separate unlock design to pick. On Apple Silicon Macs, the drive password screen keeps Omarchy's default look whatever the theme.

# Chapter 7: Hotkeys

You can see all the main keyboard bindings with `Super + K` (Tmux bindings with `Super + Alt + K` and Herdr bindings with `Super + Ctrl + K`).

## How hotkeys are laid out

Every hotkey sits on a plane, set by its modifiers, and each plane has one job. That's what keeps the hotkeys from blurring together, and it means you can usually guess where something lives.

| Plane | What lives there | Examples |
| --- | --- | --- |
| `Super + key` | The system: windows, workspaces, layouts, and core menus | `Super + Space` Omarchy menu, `Super + W` close window, `Super + F` full screen |
| `Super + Shift + key` | Apps | `Super + Shift + B` browser, `Super + Shift + E` email, `Super + Shift + N` editor |
| `Super + Ctrl + key` | Panels and system menus | `Super + Ctrl + A` audio, `Super + Ctrl + N` network, `Super + Ctrl + C` capture menu |
| `Super + Ctrl + Alt + key` | Quick actions and notices | `Super + Ctrl + Alt + T` show time, `Super + Ctrl + Alt + B` battery, `Super + Ctrl + Alt + C` screenshot |

Adding `Alt` to a hotkey gives you a variant of the same thing, never something unrelated:

- `Super + Shift + B` opens the browser; `Super + Shift + Alt + B` opens a private window
- `Super + Shift + E` opens email; `Super + Shift + Alt + E` starts a new one
- `Super + F` goes full screen; `Super + Alt + F` goes full width
- `Super + Ctrl + C` opens the capture menu; `Super + Ctrl + Alt + C` skips the menu and takes a screenshot

When adding a hotkey:

1. Pick the plane from what it does, then pick the key.
2. Don't move an existing hotkey to make room. Find a free key on the right plane.
3. Only use `Alt` for a variant of the hotkey without it.

A few hotkeys break these rules because they're convenient. `Shift` with an arrow or `Tab` moves or reverses instead of opening an app, and `Print`, the media keys, `Alt + Tab`, and `Ctrl + Alt + Del` work the way they do everywhere else. They're exceptions, not patterns to copy.

If a default doesn't suit you (say you want `Super + Shift + S` for screenshots like on Windows), rebind it in `~/.config/hypr/bindings.lua`.

## Navigating

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Super + Space`           | Omarchy menu (apps and everything else)    |
| `Super + Alt + Space` | App grid |
| `Super + Escape` | System menu (suspend, restart, etc)  |
| `Super + Ctrl + L` | Lock computer |
| `Super + W` or `Super + Q` | Close window             |
| `Ctrl + Alt + Del` | Close all windows |
| `Super + K` | Show all hotkeys |
| `Super + Alt + K` | Show tmux hotkeys |
| `Super + Ctrl + K` | Show herdr hotkeys |
| `Super + M` | Minimize window to the dock |
| `Super + T`               | Toggle window between tiling/floating             |
| `Super + J` | Toggle window position (horizontal/vertical) |
| `Super + O`               | Toggle popping window into sticky'n'floating |
| `Super + L`               | Cycle through the dwindle, floating, and scrolling layouts |
| `Super + Alt + L`         | Cycle through the layouts in reverse |
| `Super + F`                 | Go full screen              |
| `Super + Alt + F`                 | Go full width              |
| `Super + Ctrl + F`                 | Go full screen inside window              |
| `Super + 1…9/0`         | Jump to specific workspace (0 is 10) on the focused monitor |
| `Super + Tab` | Jump to next workspace on the focused monitor |
| `Super + Shift + Tab` | Jump to previous workspace on the focused monitor |
| `Super + Ctrl + Tab` | Jump to former workspace on the focused monitor |
| `Super + Shift + 1…9/0` | Move window to workspace on the focused monitor |
| `Super + Shift + Alt + 1…9/0` | Move window to workspace on the focused monitor without following |
| `Super + S` | Toggle full scratchpad |
| `Super + Alt + S` | Move window to full scratchpad |
| `Super + the key above Tab` (grave on US layouts) | Toggle Quake console |
| `Super + Shift + the key above Tab` (grave on US layouts) | Move window to Quake console |
| `Super + Shift + Ctrl + Arrows` | Move window to the monitor in that direction |
| `Super + Shift + Alt + Arrows` | Move workspace to the monitor in that direction |
| `Super + Arrow`  | Move focus to window in direction of arrow, crossing to the monitor on that side at the screen's edge |
| `Super + Shift + Arrow`  | Swap window with another in direction of arrow, including one on the monitor on that side |
| `Super + Minus` | Expand window left |
| `Super + Equal` | Shrink window left |
| `Super + Shift + Minus` | Shrink window up |
| `Super + Shift + Equal` | Expand window down |
| `Super + Alt + Minus/Equal` | Same resizing in smaller steps |
| `Super + Ctrl + Minus/Equal` | Same resizing in bigger steps |
| `Super + Alt + Home` | Save window width |
| `Super + Home` | Restore saved window width |
| `Super + Left Mouse` | Drag window around |
| `Super + Right Mouse` | Resize window |
| `Super + Scroll Wheel` | Scroll through workspaces on the focused monitor |
| `Super + G`               | Toggle window grouping      |
| `Super + Alt + G`               | Move window out of grouping      |
| `Super + Alt + Tab`               | Cycle between windows in grouping      |
| `Super + Alt + Shift + Tab`               | Cycle backward between windows in grouping      |
| `Super + Alt + Scroll Wheel` | Cycle between windows in grouping |
| `Super + Alt + 1/2/3/4/5`               | Jump to specific window in grouping      |
| `Super + Alt + Arrow`  | Move window into grouping in direction of arrow, including one on the monitor on that side |
| `Super + Ctrl + Left/Right`  | Move between windows inside a tiling group |
| `Super + Ctrl + Z` | Zoom in on screen (repeat for more zoom) |
| `Super + Ctrl + Alt + Z` | Zoom fully out from screen |
| `Super + /` | Step forward through monitor scaling options |
| `Super + Alt + /` | Step backward through monitor scaling options |
| `Alt + Tab` | Cycle forward through windows on the active workspace |
| `Alt + Shift + Tab` | Cycle backward through windows on the active workspace |
| `Ctrl + Alt + Tab`| Cycle focus forward through monitors |
| `Ctrl + Alt + Shift + Tab`| Cycle focus backwards through monitors |
| `Super + I` | Switch input language (with more than one layout or input method) |
| `Super + Shift + I` | Switch input language back |

On a touchpad, three- and four-finger swipes switch workspaces, move windows, and open the menu and the Quake console; see [keyboard, mouse, and trackpad](#chapter-34-keyboard-mouse-trackpad) for the gestures.

Resizing uses the two keys right of 0, whatever your keyboard prints on them: `-` and `=` on US keyboards, `+` and `´` on Danish and Swedish, `+` and `\` on Norwegian, `ß` and `´` on German, `'` and `¡` on Spanish, and `-` and `^` on Japanese (JIS). `Super + K` lists them as your keyboard prints them. On JIS, `Super + ^` is `Super + Equal`, while `Super + Shift + -` (which types `=`) is `Super + Shift + Minus`. Monitor scaling and the password manager use `/`; on layouts that type `/` only with Shift, as most European ones do, they use the key left of right Shift instead (`-` on Danish and German).

## System controls

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Super + Ctrl + A`           | Audio panel    |
| `Super + Ctrl + B`           | Bluetooth panel    |
| `Super + Ctrl + N`           | Wifi/network panel    |
| `Super + Ctrl + D`           | Display panel    |
| `Super + Ctrl + P`           | Power panel    |
| `Super + Ctrl + X`           | Agents panel    |
| `Super + Ctrl + Alt + D`           | Calendar panel    |
| `Super + Ctrl + Alt + E`           | World clock panel    |
| `Super + Ctrl + 1-9`           | Toggle bar panel by position    |
| `Super + Ctrl + S` | Share menu (via LocalSend) |
| `Super + Ctrl + C` | Capture controls (screenshot/-recording/picker) |
| `Super + Ctrl + O` | Toggle menu |
| `Super + Ctrl + H` | Hardware menu |
| `Super + Ctrl + E` | Emoji picker |
| `Super + Ctrl + .` | Transcode media |
| `Super + Shift + Ctrl + A` | Start your default agent |
| `Power` key | System menu |
| `Super + Shift + Copilot` key | Omarchy menu |

## Adjustments

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Shift + Brightness Up` | Maximum screen brightness |
| `Shift + Brightness Down` | Minimum screen brightness |
| `Alt + Brightness Up/Down` | Precise 1% brightness changes |
| `Alt + Volume Up/Down` | Precise 1% volume changes |
| `Keyboard Brightness Up/Down` | Keyboard backlight brighter/dimmer |
| `Keyboard Backlight` | Cycle the keyboard backlight levels |
| `Ctrl + Brightness Up/Down` | Keyboard backlight brighter/dimmer, on keyboards without their own keys |
| `Mic Mute` | Mute the microphone |
| `Shift + Mute` | Switch audio output |
| `Touchpad Toggle` | Turn the touchpad on or off |
| `Display` key | Cycle the workspace layout |
| `Alt + Play` | Next track |
| `Alt + Shift + Play` | Previous track |

## Launching apps

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Super + Return`           | Terminal    |
| `Super + Alt + Return` | Tmux terminal |
| `Super + Ctrl + Return` | Herdr (agent manager) |
| `Super + Shift + Return` or `Super + Shift + B`  | Browser    |
| `Super + Shift + Alt + B`           | Browser (private/incognito)    |
| `Super + Shift + F`           | File manager    |
| `Super + Shift + Alt + F`           | File manager in cwd of terminal    |
| `Super + Shift + M`           | Music (Spotify)    |
| `Super + Shift + Alt + M`           | Music (cliamp)    |
| `Super + Shift + /`           | Password manager (1password)    |
| `Super + Shift + Q` or `Calculator` key  | Calculator (Omacalc)    |
| `Super + Shift + D`           | Docker (lazydocker, once installed)    |
| `Super + Shift + T`           | Activity (btop)    |
| `Super + Shift + N`           | Editor (Plain, or your chosen default)  |
| `Super + Shift + C`           | Calendar ([HEY](https://hey.com/))  |
| `Super + Shift + E`           | Email ([HEY](https://hey.com/))  |
| `Super + Shift + Alt + E`           | New email ([HEY](https://hey.com/))  |
| `Super + Shift + A`           | AI (ChatGPT)  |
| `Super + Shift + Alt + A`           | AI (Grok)  |
| `Super + Shift + G`           | Messenger (Signal)  |
| `Super + Shift + P`           | Google Photos  |
| `Super + Shift + S`           | Google Maps  |
| `Super + Shift + Alt + G`           | Messenger (WhatsApp)  |
| `Super + Shift + Ctrl + G`           | Messenger (Google)  |
| `Super + Shift + O`           | Obsidian  |
| `Super + Shift + W`           | Writing (Omawrite)  |
| `Super + Shift + X`           | X |
| `Super + Shift + Alt + X`           | X (new post) |
| `Super + Shift + Y`           | YouTube |

Change/add bindings in `~/.config/hypr/bindings.lua`.

On the China edition, the hotkeys for services that don't work in mainland China go to their local stand-ins: `Super + Shift + A` opens DeepSeek, `Super + Shift + Alt + A` Qwen, `Super + Shift + Y` Bilibili, `Super + Shift + S` Amap, and `Super + Shift + X` Weibo. The Spotify, Signal, HEY, WhatsApp, Google Messages, and Google Photos hotkeys are left unbound there.

## Universal clipboard

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Super + A`           | Select all in apps that support `Ctrl + A`    |
| `Super + C`           | Copy    |
| `Super + X`           | Cut (not in terminal)    |
| `Super + V`           | Paste    |
| `Super + Ctrl + V`           | Clipboard manager    |

Usually on Linux, you need `Ctrl + Shift + C/V` to copy'n'paste in the terminal and `Ctrl + C/V` to do it everywhere else. These Omarchy unified clipboard hotkeys work everywhere.

## Capture

| Hotkey              | Function                       |
| ------------------- | ------------------------------ |
| `Print Screen`            | Screenshot                      |
| `Super + Ctrl + Alt + C`            | Screenshot (the same shot, for keyboards with no Print Screen key) |
| `Super + Ctrl + C` | Capture menu |
| `Alt + Print Screen`            | Screenrecord                     |
| `Super + Shift + Ctrl + Alt + C` | Screenrecord with no audio, skipping the menu (hit again to stop) |
| `Super + Print Screen` | Color picker |
| `Super + Ctrl + Print Screen` | Text extraction to clipboard |
| `Super + Alt + [` | Make webcam overlay smaller while recording |
| `Super + Alt + ]` | Make webcam overlay larger while recording |
| `Alt + Shift + L` | Copy current URL from webapp or browser |
| `Alt + Shift + D` | Download the video on the current page to `~/Videos` |
| `Alt + Space` | Start/stop dictation (requires _Setup > Defaults > Dictation_) |
| `Right Alt` | Hold to dictate (requires _Setup > Defaults > Dictation_) |

With screenrecordings, the hotkey first asks which audio you want, then starts recording. Hit it again to stop. See [screenshots and recording](#chapter-12-screenshots--recording) for the details.

All capture options are also accessible under _Trigger > Capture_ in the Omarchy menu (`Super + Space`).

## Notifications

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Super + ,` | Act on latest notification: open it or press its only button, pick from its choices, or dismiss it when it has none  |
| `Super + Shift + ,` | Dismiss all notifications |
| `Super + Ctrl + ,` | Control notifications with the keyboard  |
| `Super + Alt + ,` | Dismiss latest notification  |
| `Super + Shift + Alt + ,` | Open notification history  |
| `Super + Ctrl + Alt + ,` | Toggle silencing notifications  |

## Style

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Super + Ctrl + T` | Pick a new theme (also `Super + Ctrl + Shift + Space`) |
| `Super + Ctrl + W` | Pick theme background (also `Super + Ctrl + Space`) |
| `Super + Backspace` | Toggle transparency on a window |
| `Super + Ctrl + Backspace` | Toggle single-window square aspect |

Extra background images live in `~/.config/omarchy/backgrounds/<theme name>`. Also available via _Install > Style > Background_ in the Omarchy menu.

All style options are also accessible under _Appearance_ in the Omarchy menu (`Super + Space`).

## Toggles

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Super + Ctrl + I` | Toggle locking on idle |
| `Super + Ctrl + Delete` | Toggle laptop display on/off |
| `Super + Ctrl + Alt + Delete` | Toggle laptop display mirroring |
| `Super + Shift + Space` | Toggle the top bar  |
| `Shift + Mute` | Switch to next audio output |
| `Shift + Play` | Switch to next media source |
| `Super + Shift + Backspace` | Toggle window gaps |
| `Super + Ctrl + Alt + F` | Toggle full screen desktop (top bar + window gaps) |

## Reminders

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Super + Ctrl + R` | Set a reminder  |
| `Super + Ctrl + Alt + R` | See all reminders  |
| `Super + Ctrl + Shift + R` | Clear all reminders  |

## Notices

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Super + Ctrl + Alt + T` | Show time as notification  |
| `Super + Ctrl + Alt + B` | Show battery as notification  |
| `Super + Ctrl + Alt + W` | Toggle weather as notification  |

## Tmux

The prefix key is `Ctrl + Space` (`Ctrl + B` also works). You can change these bindings in `~/.config/tmux/tmux.conf`.

### Panes

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Prefix + v` | Split pane beside (vertical) |
| `Prefix + h` | Split pane below (horizontal) |
| `Prefix + x` | Kill pane |
| `Prefix + z` | Toggle pane zoom (fullscreen) |
| `Alt + Enter` | Split pane below (no prefix) |
| `Alt + Shift + Enter` | Split pane beside (no prefix) |
| `Alt + Escape` | Kill pane (no prefix) |
| `Ctrl + Alt + Arrows` | Move between panes |
| `Ctrl + Alt + Shift + Arrows` | Resize panes |

### Windows

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Prefix + c` | New window |
| `Prefix + k` | Kill window |
| `Prefix + r` | Rename window |
| `Alt + 1-9` | Go to specific window |
| `Alt + Arrow Left/Right` | Move between windows |
| `Alt + Shift + Arrow Left/Right` | Move window left/right |

### Sessions

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Prefix + C` | New session |
| `Prefix + K` | Kill session |
| `Prefix + R` | Rename session |
| `Prefix + N` | Next session |
| `Prefix + P` | Previous session |
| `Alt + Arrow Up/Down` | Move between sessions |
| `Prefix + s` | List sessions |
| `Prefix + d` | Detach from session |

### Copy mode (vi-style)

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Prefix + [` | Enter copy mode |
| `v` | Begin selection (in copy mode) |
| `y` | Copy selection (in copy mode) |

### General

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Prefix + q` | Reload config |
| `Prefix + ?` | Show Tmux keybindings |
| `Prefix + :` | Command prompt |

### Tmux layout functions

These functions must be run inside a Tmux session.

| Command | Function |
| ------- | -------- |
| `tdl <ai> [<second_ai>]` | Create dev layout with editor, AI, and terminal |
| `tdlm <ai> [<second_ai>]` | Create dev layout per subdirectory |
| `tds` | Create dev square with editor, diff watcher, terminal, and opencode |
| `tsl <count> <command>` | Create multi-pane swarm layout |

## Ghostty Terminal

Ghostty terminal is installed using _Install > Terminal_ via the Omarchy menu.

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Ctrl + Shift + E` | New split below |
| `Ctrl + Shift + O` | New split besides |
| `Ctrl + Alt + Arrows` | Move between splits |
| `Super + Ctrl + Shift + Arrows` | Resize split by 10 lines |
| `Super + Ctrl + Shift + Alt + Arrows` | Resize split by 100 lines |
| `Ctrl + Shift + T` | New tab  |
| `Ctrl + Shift + Arrows` | Move between tabs |
| `Alt + Numbers` | Go to specific tab |
| `Shift + Pg Up/Down` | Scroll the history |
| `Ctrl + Left mouse` | Open link in browser |

## File Manager

| Hotkey              | Function                       |
| ------------------- | ------------------------------ |
| `Ctrl + L`            | Go to path                     |
| `Space`               | Preview file (arrows navigate) |
| `Alt + Up`       | Go up to parent folder        |

## Neovim (w/ lazyvim)

### Navigation

| Hotkey                   | Function                        |
| ------------------------ | ------------------------------- |
| `Space`                    | Show command options            |
| `Space Space`              | Open file via fuzzy search      |
| `Space E`                  | Toggle sidebar                  |
| `Space G G`                | Show git controls               |
| `Space S G`                | Search file content             |
| `Ctrl + W W`               | Jump between sidebar and editor |
| `Ctrl + Left/right arrow`  | Change size of sidebar          |
| `Shift + H`                      | Go to left file tab             |
| `Shift + L`                      | Go to right file tab            |
| `Space B D`                | Close file tab                  |

### While in sidebar

| Hotkey                   | Function                        |
| ------------------------ | ------------------------------- |
| `A`                        | Add new file in parent dir      |
| `Shift + A`                | Add new subdir in parent dir    |
| `D`                        | Delete highlighted file/dir     |
| `M`                        | Move highlighted file/dir       |
| `R`                        | Rename highlighted file/dir     |
| `?`                        | Show help for all commands      |

[See all the Neovim hotkeys configured by LazyVim](https://www.lazyvim.org/keymaps).

## Quick Emojis

You can use `Super + Ctrl + E` to show a complete emoji picker that types your pick straight into the app you're in, or you can use these quick access options.

| Hotkey       | EM | Clue       |
| ------------ | -- | ---------- |
| `Shift + CapsLock M S` | 😄 | smile      |
| `Shift + CapsLock M C` | 😂 | cry        |
| `Shift + CapsLock M L` | 😍 | love       |
| `Shift + CapsLock M V` | ✌️ | victory    |
| `Shift + CapsLock M H` | ❤️ | heart      |
| `Shift + CapsLock M Y` | 👍 | yes        |
| `Shift + CapsLock M N` | 👎 | no         |
| `Shift + CapsLock M F` | 🖕 | fuck       |
| `Shift + CapsLock M W` | 🤞 | wish       |
| `Shift + CapsLock M R` | 🤘 | rock       |
| `Shift + CapsLock M K` | 😘 | kiss       |
| `Shift + CapsLock M E` | 🙄 | eyeroll    |
| `Shift + CapsLock M I` | 😉 | wink       |
| `Shift + CapsLock M P` | 🙏 | pray |
| `Shift + CapsLock M D` | 🤤 | drool      |
| `Shift + CapsLock M M` | 💰 | money      |
| `Shift + CapsLock M X` | 🎉 | xellebrate |
| `Shift + CapsLock M 1` | 💯 | 100%       |
| `Shift + CapsLock M T` | 🥂 | toast      |
| `Shift + CapsLock M O` |👌 | ok |
| `Shift + CapsLock M G` |👋 | greeting |
| `Shift + CapsLock M A` |💪 | arm |
| `Shift + CapsLock M B` |🤯 | blowing |

## Quick Completions

| Hotkey       | Completion       |
| ------------ |  ---------- |
| `Shift + CapsLock Space Space` | — (mdash)   |
| `Shift + CapsLock Space N` | Your name (as entered on setup)  |
| `Shift + CapsLock Space E` | Your email (as entered on setup)  |

You can add more of your own by editing `~/.XCompose`, then running `omarchy restart xcompose` in the terminal to get the changes picked up.

# Chapter 8: Unified Clipboard & History

Usually on Linux, you need `Ctrl + Shift + C/V` to copy'n'paste in the terminal and `Ctrl + C/V` to do it everywhere else. That's hard to get used to for anyone who hasn't been born and bred on Linux! So too is the switch from super to ctrl, if you're coming from the Mac.

Omarchy tackles both problems with unified clipboard hotkeys that work (almost) everywhere. They are:

| Hotkey | Command |
| ------- | ----------- |
| Super + A | Select all |
| Super + C | Copy |
| Super + X | Cut |
| Super + V | Paste |
| Super + Ctrl + V | Clipboard history |

_Note that most agent harnesses will use `Ctrl + V` for pasting images, but `Super + V` for pasting text._

Use `Super + A`, then `Super + C` to copy everything in a focused text field or other app that supports `Ctrl + A`. In a terminal, `Ctrl + A` moves to the start of the command line instead of selecting its text.

### Clipboard history

The clipboard history is provided by the Omarchy shell and works for both text and images. You trigger it by `Super + Ctrl + V` and select your entry with return, which pastes it straight into the app you were in. Use `Shift + Return` to only copy it to the clipboard, `Alt + Return` to open it, `Delete` to remove it from the history, and `Shift + Delete` to clear the whole history.



You can also search the history just by starting to type:

# Chapter 9: Reminders

Omarchy has a built-in way to set simple reminders based on a countdown timer and with a message. You can do this via `Super + Ctrl + R`, seeing all the ones set via `Super + Ctrl + Alt + R`, and clearing all via `Super + Ctrl + Shift + R`. Everything also accessible via _Trigger > Reminder_. You can also use the cli with `omarchy reminder 7 'Tea ready'`.

# Chapter 10: Notices

Notifications land in the top-right corner of the focused display. You can also quickly access the date and time, battery status, and current weather using the hotkey notices.

## Notifications

Notifications from the same app or site stack into a deck, so a chatty Slack channel doesn't push your build failure off the screen. Hover a deck to fan it out; nothing new slides in under your pointer while you're reading. Click a card to jump to where it came from, right-click, middle-click, or hit the ✕ to dismiss it.

Cards offer what they carry: _Copy code_ for verification codes (kept out of [clipboard history](#chapter-8-unified-clipboard--history) and cleared after a minute), plus any buttons the app provides. Links in a notification's text open when clicked.

`Super + ,` dismisses the newest notification, or opens what it points to when it offers that, `Super + Alt + ,` dismisses only the last one, `Super + Shift + ,` dismisses them all, and `Super + Shift + Alt + ,` opens the history. To use them without the mouse, press `Super + Ctrl + ,`. The newest notification is selected and its buttons numbered: press a number to use one, `Enter` to click the notification, `↑` and `↓` to move between notifications, `Delete` to dismiss one, and `Esc` to give the keyboard back. It also lets go on its own after a few idle seconds.

Silencing notifications holds them back, except Omarchy's own confirmations, emergency alerts, and verification codes, which you asked for a moment ago. Notifications are held back the same way while a window is fullscreen on that display, so a game or a video isn't interrupted. Put the last few back on screen, held back or not, with `Super + Shift + Alt + ,`. History is kept for a day.

## Hotkey notices

### Date & Time

`Super + Ctrl + Alt + T`



### Weather

`Super + Ctrl + Alt + W`



The location is detected from your IP address, which is usually close enough, but not always. You can pin it down with `omarchy weather location --set Malibu`, or be exact about it by adding coordinates: `omarchy weather location --set Malibu 34.0259,-118.7798`. Run `omarchy weather location` on its own to see where it thinks you are, and `--clear` to go back to auto-detection.

Units follow the pinned place's country when one is saved, and picking a search suggestion saves its country for you. From the CLI, pass a two-letter code: `omarchy weather location --set Melbourne -37.8136,144.9631 --country AU` keeps Melbourne in °C on an `en_US` session even when wttr.in is unavailable. Without a saved country, units follow wttr.in's reported country, then the session's locale.

### Battery

`Super + Ctrl + Alt + B`

# Chapter 11: Text Extraction & Dictation

### Text Extraction

Hit `Super + Ctrl + PrtScr` to select a region on the screen for text extraction. The tesseract open source OCR model will then quickly convert that selection into text and place it on the clipboard. Then you just hit `Super + V` to paste.

This is very helpful for grabbing addresses out of image footers or phone numbers embedded in website headlines.



### Dictation

On fresh installs, [Superwhisper](https://superwhisper.com/) is the default dictation backend, using cloud processing without offline model downloads. Choose Superwhisper, [Voxtype](https://voxtype.io/), or [Hex](https://anoma.ly/hex/) through _Setup > Defaults > Dictation_ in the Omarchy menu. Selecting a backend installs it if needed and makes it the default for dictation. Voxtype loads a base English model that takes up 150MB; change the model with `voxtype setup model` and other settings through `~/.config/voxtype/config.toml`. Superwhisper opens its settings to choose cloud or local processing, and OPR keeps the application updated. Hex downloads its on-device speech model during setup and runs as the `hex.service` user service; open its window from the bar's tray icon or by running `hex` to change the model and other settings.

You dictate by holding down `Right Alt`, or by toggling with `Alt + Space`, and the dictated text will appear in the focused input area. These shortcuts use the selected backend. Right Alt also starts dictation when used in a modifier chord; use Left Alt for those chords. On keyboard layouts where Right Alt is AltGr, including when such a layout is one you switch to, hold it on its own for a moment to dictate; AltGr pressed together with another key still types its character. Installs from before Alt + Space became the default keep `F9` for push-to-talk and `Super + Ctrl + X` to toggle, added to `~/.config/hypr/bindings.lua`, where that `Super + Ctrl + X` takes the place of the agents panel; remove them there to give those keys back to applications and the panel.

The same shortcuts work with every backend. Select your backend through Setup > Defaults > Dictation. The backend installer configures it and saves the selection. Run `omarchy default dictation` to see which one is selected. The selection is saved in `~/.config/omarchy/defaults/dictation`. Fresh installs select Superwhisper automatically.

Omarchy loads the selected backend's desktop integration automatically. No Superwhisper configuration is needed in `~/.config/hypr/`.

Custom bindings and scripts can use `omarchy dictation start`, `omarchy dictation stop`, and `omarchy dictation toggle`. The selected backend handles the recording and transcription. Selecting Superwhisper disables its native hold shortcut and sets its native toggle to `Ctrl + Alt + Space`, keeping it separate from Omarchy's recording keys. Superwhisper requires at least one native recording shortcut, and its cancellation shortcut stays available.

Additional backends can integrate without changing Omarchy. Provide an executable named `omarchy-dictation-<backend>` on PATH that accepts `start`, `stop`, and `toggle` and returns promptly, with a nonzero status on failure. Its installer configures the provider and calls `omarchy-dictation-use <backend>` after successful setup. This stops the previous backend and saves the selection atomically; `stop` must succeed when the provider is idle or unavailable. Backend names use lowercase letters, digits, and hyphens. Provide `omarchy-install-dictation-<backend>` for setup; `omarchy default dictation <backend>` launches it. Add a Defaults menu entry through an Omarchy menu extension to call that selector. Optional desktop integration can live in `${XDG_CONFIG_HOME:-$HOME/.config}/<backend>/shortcuts.lua`.

# Chapter 12: Screenshots & Recording

Everything you can grab off the screen hangs off the Print Screen key. One key on its own takes a picture, and the modifiers take a recording, a colour, or the text inside a region. If your keyboard doesn't have a Print Screen key at all, `Super + Ctrl + Alt + C` takes the same screenshot, and `Super + Ctrl + C` opens the whole set as a menu.

| Hotkey | Function |
| ------ | -------- |
| `Print Screen` | Screenshot |
| `Super + Ctrl + Alt + C` | Screenshot |
| `Alt + Print Screen` | Screenrecord (or stop the one that's running) |
| `Super + Shift + Ctrl + Alt + C` | Screenrecord with no audio, skipping the menu (hit again to stop) |
| `Super + Print Screen` | Colour picker |
| `Super + Ctrl + Print Screen` | Extract text from a region |
| `Super + Ctrl + C` | Capture menu |
| `Super + Ctrl + .` | Transcode a picture or video |

## Screenshots

Hit `Print Screen` (or `Super + Ctrl + Alt + C`) and Omasnap captures the focused monitor before its overlay appears, so nothing shifts under you while you aim. Drag a freeform region, click a window to capture it, or click open space to capture the whole monitor. Press `S` before drawing to capture a scrolling region. Changed your mind? Hit the same key again to dismiss Omasnap.

After you select an area, Omasnap saves the capture, copies it to the clipboard, and shows a notification with its thumbnail, like a saved screen recording does. Choose Open to view the saved shot in your image viewer, or Edit to annotate it.

The annotation editor can draw arrows, lines, shapes, highlights, numbered markers, text, and secure redactions; crop or cut out part of the image; OCR its text; and add a backdrop. In the editor, press `Enter` to copy and save the finished PNG, `Ctrl + C` to copy it without saving, or `Ctrl + S` to save it without copying.

Saved screenshots land in `~/Pictures/Screenshots` by default, with a name such as `screenshot-2026-08-13_14-22-05-firefox.png`. Set `OMASNAP_SCREENSHOT_DIR` to use another directory — see [the FAQ](#chapter-46-faq) for where to put session environment variables. Omasnap creates the directory when it saves the first shot. Set `[output] autosave = false` in `~/.config/omasnap/omasnap.conf` to disable automatic saving; captures are then only copied, and shown in a preview for 7 seconds that you can keep on screen with its pin button or `Ctrl + P`.

From the terminal, `omarchy screenshot` opens the same overlay, and you can choose its starting mode: `omarchy capture screenshot region`, `windows`, `fullscreen`, or `scroll`. A second argument of `copy` or `save` sends the shot straight to that destination. To edit before output, use `omarchy screenshot --editor=overlay` for a fullscreen editor or `omarchy screenshot --editor=window` for a separate window.

### Driving the picker from the keyboard

While the selection is up, you don't have to use the mouse at all:

| Key | Function |
| --- | -------- |
| `S` | Toggle scrolling-region mode |
| `Super + Arrow keys` | Move among windows in Window mode |
| `Return` | Capture the highlighted window |
| `Ctrl + A` | Capture the full focused monitor |
| `R` | Restore the last region drawn in this session |
| `Esc` | Dismiss Omasnap |

These bindings only exist while Omasnap is open, so they can't collide with anything in your own config.

## Screen recording

`Alt + Print Screen` opens _Trigger > Capture > Screenrecord_, which asks what you want on the soundtrack: no audio, desktop audio, desktop plus microphone, or desktop plus microphone plus webcam. That last one only shows up if you actually have a camera plugged in. Pick one and Omarchy's recording picker lets you drag a region or click a window or monitor. To skip the menu and record with no audio right away, hit `Super + Shift + Ctrl + Alt + C`.

Recording runs on gpu-screen-recorder, which encodes on the GPU at 60fps and falls back to the CPU if it has to. Anything larger than 4K is recorded at 4K, so the file plays everywhere. On GPUs it doesn't support, such as Apple Silicon's, Omarchy records with wf-recorder instead. The result is an MP4 in `~/Videos`, named `screenrecording-2026-08-13_14-22-05.mp4`. Set `OMARCHY_SCREENRECORD_DIR` to change that — but note that unlike the screenshot directory, this one has to exist already, or the recording refuses to start.

While you're recording, a little indicator shows up in the bar. Click it to stop. You can also stop with `Alt + Print Screen` again, or with the _Stop Screenrecording_ entry under _Trigger > Capture > Screenrecord_, which only appears while something is actually recording.

Stopping does a bit of tidying before it hands you the file: the first frame gets trimmed, and if there's audio it's normalized to -14 LUFS with the PipeWire capture pop at the very start muted out. Then a notification appears with a thumbnail from the recording. Choose _Open_ to play the file in Omaview, or _Cut_ to trim it in Omacut.

### The webcam overlay

When you record with a webcam, the camera appears as a pinned, cropped portrait window in the bottom-right corner of whatever you're recording. If it's sitting on top of something you need, resize it on the fly:

| Hotkey | Function |
| ------ | -------- |
| `Super + Alt + [` | Make the webcam overlay smaller |
| `Super + Alt + ]` | Make the webcam overlay larger |

There are three sizes — small, medium, and large — and the hotkeys step between them. Medium is the default. They're proportional to the recording, so the camera takes up the same share of the frame whether you're recording a 1080p monitor or a 6K one. And if you recorded a region rather than a whole display, the overlay anchors to that region's corner rather than the monitor's, so it stays inside the shot.

You can also call it directly with `omarchy-capture-webcam-resize small`, or `reset` to go back to medium.

## Text, QR codes, and colours

`Super + Ctrl + Print Screen` selects a region and OCRs it to the clipboard. That's covered properly in [Text Extraction & Dictation](#chapter-11-text-extraction--dictation).

_Trigger > Capture > QR Code_ does the same trick for QR codes. Select the region with the code in it, and the decoded value goes to the clipboard. It only looks for QR codes — dense screen content has a habit of false-positiving as a barcode otherwise. Worth knowing: the decoded value goes to the clipboard and nowhere else. It isn't printed, it isn't in the notification, and it's marked sensitive so it doesn't stick around in [clipboard history](#chapter-8-unified-clipboard--history). QR codes routinely carry secrets — the `otpauth://` URI behind a 2FA setup code, for one — and you don't want that in a log. Pasting still works fine.

`Super + Print Screen` (or _Trigger > Capture > Color_) turns the cursor into an eyedropper. Click anything on screen and the colour lands on the clipboard. Press the hotkey again to back out without picking.

## Transcoding before you share

A 4K screen recording or a raw HEIC off your phone is often too big to just send. `Super + Ctrl + .` (or _Trigger > Transcode_) fixes that. It offers you a fuzzy file picker over `~/Pictures` and `~/Videos`, then asks for a format and a size.

Pictures go to jpg or png at high, medium, or low, which cap the width at 3160, 2160, and 1080 pixels. Videos go to mp4 or an animated gif at 4k, 1080p, or 720p. The converted file is written next to the original with the resolution in the name — `demo-1080p.mp4` — and the path is copied to the clipboard as a file URI, so you can paste it directly into an app that takes file drops.

It works from the terminal too, if you already know what you want: `omarchy transcode ~/Videos/demo.mov mp4 1080p`. There's also `omarchy transcode ascii`, which turns an image into ASCII art — that one's mostly for [branding](#chapter-41-branding).

## Sending it somewhere

Once you've got the file, `Super + Ctrl + S` opens the Share menu and sends it to another device on your network via LocalSend. See [GUIs](#chapter-22-guis) for that.

# Chapter 13: Toggles, Idle & the Screensaver

A lot of what you change day to day isn't really a setting. It's a mode you flip on for an hour and off again: night light while you're working late, do not disturb while you're presenting, stay awake while you're watching something. Omarchy calls those toggles, and they all work the same way — a hotkey, a menu entry, and a command, all hitting the same switch.

### The toggle menu

`Super + Ctrl + O` opens _Trigger > Toggle_ directly, or you can walk there from the Omarchy menu (`Super + Space`). Everything in that list is a switch you can flip without thinking about where the state lives. Switches for how the desktop looks sit next to it, under _Appearance_.

From the terminal, the same switches are `omarchy toggle <thing>`. Run `omarchy toggle` on its own to see the whole group.

| Toggle | Hotkey | Command |
| ------ | ------ | ------- |
| Night light | — | `omarchy toggle nightlight` |
| Silence notifications | `Super + Ctrl + Alt + ,` | `omarchy toggle notification silencing` |
| Stay awake (no idle lock) | `Super + Ctrl + I` | `omarchy toggle idle` |
| Crash capture | — | `omarchy toggle crash-capture` |
| Screensaver | — | `omarchy toggle screensaver` |
| [Herdr](https://herdr.dev) theme sync | — | `omarchy toggle theme sync` |
| Menu bar | `Super + Shift + Space` | `omarchy toggle bar` |
| Full screen desktop (no bar, no gaps) | `Super + Ctrl + Alt + F` | `omarchy toggle fullscreen desktop` |
| Animations, blur and shadows | — | `omarchy toggle animations` |
| Touchpad | `XF86TouchpadToggle` | `omarchy device touchpad` |
| Touchscreen | — | `omarchy device touchscreen` |
| Suspend | — | `omarchy toggle suspend` |
| Hybrid GPU | — | `omarchy device gpu hybrid` |

The touchpad, touchscreen, and hybrid GPU switches live under _Trigger > Hardware_ (`Super + Ctrl + H`) rather than under Toggle, since they only show up when you actually have that hardware. The touchpad and touchscreen ones survive a Hyprland reload — the disabled device's name is saved to a small state file that Hyprland reads on startup to disable it again.

_Appearance_ holds the menu bar and animations, plus a few things that aren't `omarchy toggle` commands but behave the same: battery percentage in the bar, the default workspace layout, and under _Windows_, window gaps (`Super + Shift + Backspace`) and the 1-window square aspect (`Super + Ctrl + Backspace`).

When Hyprland has no GPU to draw with and renders on the CPU instead (llvmpipe), as on Macs whose GPU isn't supported yet, in most virtual machines, or when a graphics driver fails to load, Omarchy turns off animations, blur and shadows for that session and tells you so once with a notification. _Appearance > Animations On_ brings them back, and Omarchy remembers that for later sessions too.

Most of these are just a flag file under `~/.local/state/omarchy/toggles/`. If you want to branch on one in a script, `omarchy-toggle-enabled` gives you an exit code instead of making you go looking:

```bash
omarchy-toggle-enabled screensaver-off && echo "screensaver is off"
```

The flags are named for the off state — `screensaver-off`, `suspend-off`, `bar-off` — so their presence means the feature is disabled.

### Indicators in the bar

When a mode is on, you get a small glyph in the middle of the top bar next to the clock. That's the indicators widget, and it carries screen recording, pending reminders, night light, do not disturb, and stay awake, plus warnings while passwordless sudo or passwordless login is on, or someone is connected to a remote session.

Inactive indicators are hidden. Hover just beside the active ones, where the hidden ones would sit, and they fade in dimmed, so you can click one to turn it on without knowing its hotkey. Clicking an active one turns it back off. If you'd rather see all of them all the time, set `alwaysShow` to `true` on the `omarchy.indicators` entry in `~/.config/omarchy/shell.json` — see [the top bar](#chapter-5-the-top-bar) for how bar widgets are configured.

### Night light

Night light warms the screen to 4000K, and toggling it again puts it back to 6500K. Flip it from the toggle menu (`Super + Ctrl + O`) or with `omarchy toggle nightlight`. It's driven by hyprsunset, which the toggle starts for you if it isn't already running.

By default hyprsunset does nothing to your screen at all. `~/.config/hypr/hyprsunset.conf` ships with an identity profile precisely so the display stays untouched until you ask for warmth. If you'd rather have it switch by the clock, replace that with a time profile:

```
profile {
    time = 20:00
    temperature = 4000
}
```

Then start hyprsunset at login by adding `o.launch_on_start("hyprsunset")` to `~/.config/hypr/autostart.lua`. The 4000K/6500K pair used by the toggle is fixed, so the config file is where you go if you want a different temperature.

### Do not disturb

`Super + Ctrl + Alt + ,` silences notifications. No toasts pop up while it's on, and the crossed-out bell indicator sits in the bar to remind you why the desktop has gone quiet.

Nothing is lost, though. Silenced notifications are held back: put the last few back on screen with `Super + Shift + Alt + ,`. See [notices](#chapter-10-notices) for the rest.

Three kinds of message still get through: Omarchy's own confirmation toasts for something you just did ("Theme changed", "Screenshot saved"), critical alerts sent from the command line, and verification codes. Chat apps that mark everything critical to force their way in front of you don't qualify.

### Idle

The Omarchy shell owns idle behavior, and the timings are a top-level `idle` block in `~/.config/omarchy/shell.json`:

```json
{
  "version": 1,
  "idle": {
    "screensaver": 150,
    "lock": 300
  }
}
```

Both numbers are seconds counted from the moment you went idle — not from each other. So with the defaults, the screensaver comes up after two and a half minutes and the lock screen takes over at five minutes, whether or not the screensaver ran. Save the file and the shell picks up the new timings right away.

If you dismiss the screensaver before the lock deadline, that counts as activity and the pending lock is cancelled. You don't get locked out for glancing at your machine.

To stop locking on idle entirely, `Super + Ctrl + I` — or `omarchy toggle idle` — flips stay awake on, and the coffee cup indicator appears in the bar. That's the one to hit before a long presentation or a build you want to watch. Hit it again to go back to normal. `omarchy toggle idle status` prints the current state as JSON if you need it from a script.

This is about locking and the screensaver, not power. Suspend and hibernation have their own setup in [system sleep](#chapter-36-system-sleep).

### The screensaver

Omarchy's screensaver is ASCII art running through random text effects, one instance per monitor. Any key or mouse movement exits it.

You can start it on demand from _System > Screensaver_ (`Super + Esc`), which forces it up even if you've turned the idle screensaver off. There's no hotkey bound to it by default.

`omarchy toggle screensaver` is what turns the idle one off, if you'd rather go straight from working to locked. Any key, click, scroll or mouse movement closes it.

The logo it draws is yours to change, under _Appearance > Branding > Screensaver_. Upload a png or svg and Omarchy converts it to ASCII. See [branding](#chapter-41-branding).

### The lock screen

`Super + Ctrl + L` locks the machine. That runs the lock screen from the Omarchy shell, blanks the display, resets your keyboard layout to the first one so you're not typing your password in the wrong alphabet, and — if you have it running — locks 1Password on the way out.

The lock screen takes a password, and it'll take a fingerprint too once you've set one up. That, and the other ways to authenticate, are covered in [hardware authentication](#chapter-37-hardware-authentication).

# Chapter 14: Omarchy CLI

Omarchy is usually controlled through the hotkeys and the Omarchy menu (`Super + Space`). But you can also control it through the `omarchy` CLI. This is particularly helpful when you're having an AI agent work with you on customization or configuration.

The CLI has access to all the internal tooling that is used both via the menu and otherwise. You can see everything that's available by running `omarchy` in the terminal.

It looks something like this:

```
~ ❯ omarchy
Omarchy command center

Usage:
  omarchy <command> [args...]
  omarchy commands [--all] [--json] [--check]
  omarchy <group> --help
  omarchy <group> <command> --help

Common commands:
  omarchy update              Update Omarchy and system packages
  omarchy theme list          List available themes
  omarchy theme set <name>    Apply a theme
  omarchy font list           List available fonts
  omarchy screenshot          Take a screenshot
  omarchy-debug               Print debugging information

Groups:
  agent          AI coding agents, their usage, and subscription accounts
  ascii          Text drawn as ASCII art
  audio          Audio input and output controls
  bar            Omarchy shell bar layout and settings
  battery        Battery status helpers
  bluetooth      Bluetooth device controls
  boot           Boot loader, boot images and snapshot boot entries
  branding       About and screensaver branding
  brightness     Display and keyboard brightness
  camera         Webcam relay and image tuning
  capture        Screenshots and screen recording
  channel        Omarchy release channel management
  cmd            Command and shortcut helpers
  crash          Crash notification controls
  ...
```

For diagnostics, run `omarchy-debug --no-sudo --print` directly. It prints diagnostics and writes `/tmp/omarchy-debug.log` without prompting for sudo, including on package installs where `omarchy debug` can fail with "Unknown Omarchy command".

And you can dive deeper on every group:

```
~ ❯ omarchy capture
Capture commands — Screenshots and screen recording:
  omarchy capture color                                                                                                                                                                                                    Pick a color from the screen and copy it to the clipboard
  omarchy capture qr                                                                                                                                                                                                       Decode a QR code from a screenshot region
  omarchy capture screenrecording [--fullscreen] [--with-desktop-audio] [--with-microphone-audio] [--with-webcam] [--webcam-device=<device>] [--webcam-size=<small|medium|large>] [--resolution=<size>] [--stop-recording] [--status]  Start or stop screen recording
  omarchy capture screenrecording with webcam                                                                                                                                                                              Pick a webcam and start a screen recording with it
  omarchy capture screenshot [smart|region|windows|fullscreen|scroll] [copy|save]                                                                                                                                          Take a screenshot
  omarchy capture text                                                                                                                                                                                                     Extract text from a screenshot region with OCR
  omarchy capture webcam resize <smaller|larger|reset|small|medium|large>                                                                                                                                                  Resize the active webcam recording overlay
```

Every command takes `--help` too, whether you ask a whole group (`omarchy capture --help`) or a single command (`omarchy capture screenshot --help`).

### Opening the menu from the terminal

The Omarchy menu is scriptable as well, which is handy for your own keybindings. `omarchy menu` opens it at the root, and you can jump straight to any point in the tree by naming it: `omarchy menu summon appearance.theme` goes right to the theme picker, `omarchy menu toggle system` opens the system menu and closes it again if it's already up, and `omarchy menu close` puts it away.

# Chapter 15: Terminal

[Foot](https://codeberg.org/dnkl/foot) is the default terminal for Omarchy. It's fast, lightweight, and compatible with even old computers. It does not, however, support native tabs or splits.

If you use Tmux, you may not mind, but if not, we fully support _Alacritty_, _Ghostty_, and _Kitty_ as options as well. Pick your preference under _Install > Terminal_ in the Omarchy menu.

You start a new terminal using `Super + Return`. (This binding will automatically point to whichever Terminal you've installed via _Install > Terminal_, and you can switch between installed terminals under _Setup > Defaults > Terminal_.)

## Tmux

Tmux provides a consistent, programmable interface for panes, windows (aka tabs), and resumable sessions regardless of your terminal. It even works on remote hosts, so when you're SSH'ing into a server, you can use the same approach.

`Super + Alt + Return` opens Tmux in a fresh terminal. The first time, it starts a session called Work; because Tmux is a persistent process, closing that terminal doesn't end it, and the same hotkey drops you right back into it. Hit `Ctrl + Space` (called the prefix key) then `s` to see all your active sessions.

Omarchy ships with an ergonomically-optimized Tmux configuration, which has a lot of keybindings to learn, so keep [the cheatsheet handy](#tmux).

## Tmux layout functions

Because Tmux is programmable, we can use functions to create layouts. Omarchy ships with four different functions for common developer layouts.

`tdl [agent]` starts a three-way split IDE-like interface with your editor on the left, your chosen AI agent on the right (like `c` for opencode or `cx` for Claude or `codex` for OpenAI), and then a terminal at the bottom. The editor is whatever `$EDITOR` points to, so pick Neovim (or another terminal editor) under _Setup > Defaults > Editor_ first; Plain, the default on new installs, opens in its own window instead of the pane.

So `tdl c` would start this (or just `ic`):



You can also start a second agent with `tdl c cx` (opencode + claude) (or just `icx`):



There's also `tds`, which starts a four-way square with Neovim top left, a live diff watcher top right, a terminal bottom left, and opencode bottom right. It needs Hunk from _Install > CLI_ and OpenCode from _Install > AI > CLI_.

You can also start this layout configuration for every subdirectory in the current directory using `tdlm [agent]`, then navigate using `alt + 1/2/3/4/5/...`:



Finally, you can start a swarm of agents using `tsl [panes] [command]`. So `tsl 4 c` will give you a four-way grid of opencode agents:

# Chapter 16: Neovim

[Neovim](https://neovim.io/) is a modern implementation of [the vi editor](<https://en.wikipedia.org/wiki/Vi_(text_editor)>) created by Bill Joy all the way back in 1976. It's a modal editor where insert mode and command mode are separated, and it's a bit of a superpower once you learn even just a subset of the incredibly deep key command set. But it's also quite the learning curve!

If you're totally new to vim-style editing, I recommend you checkout [ThePrimeagen's Vim As Your Editor series](https://www.youtube.com/watch?v=X6AR2RMB5tE&list=PLm323Lc7iSW_wuxqmKx_xxNtJC_hJbQ7R) on YouTube. That'll teach you the basics. Just know that unlike more similar mainstream editors, it's going to take you longer to get basic proficiency with vim. But once you do, the payoff is also larger.

Now Neovim is basically infinitely configurable. If you really want to go nuts, you can create your own Neovim configuration from scratch. There's a great course from [Typecraft on setting up Neovim from scratch](https://www.youtube.com/watch?v=zHTeCSVAFNY). And [ThePrimeagen has one as well](https://www.youtube.com/watch?v=w7i4amO_zaE).

But Omarchy ships with a complete Neovim setup — the `omarchy-nvim` package — that's been lovingly tuned to showcase the best of what's possible out of the box. Without you having to write a single line of configuration! It's built on [LazyVim](https://www.lazyvim.org/), a distribution of Neovim plugins and configurations. It's awesome.

## LazyVim Basics

As mentioned, I'm not going to teach you vim in this short introduction, but I can show you a few basics of LazyVim, and how to get around.

First, Neovim has the idea of the leader key. That's basically the gateway to all the commands. LazyVim has set that to `Space`. So just press that, wait a second, and you'll see a bunch of options explained inline like this:

Here are some basic commands I use all the time:

- `Space Space` - Fuzzy-find any file in the current directory.
- `Space S G` - Search all files using grep with a preview.
- `Space E` - Toggle the file tree on/off.
- `Ctrl + W W` - Hop from the file tree to the editor and back.
- `Shift + H` - Move left between the open tabs (vim calls them buffers).
- `Shift + L` - Move right between the open tabs.
- `Space B D` - Close a tab.
- `Space B O` - Close all other tabs but the current.
- `Space G G` - Launch LazyGit in a floating pane from the current directory.
- `Space U W` - Toggle soft wrap.

While you're in the file tree (`Space E` to reveal, `Ctrl + W W` to hop over there), you can add a new file with `a` or a new directory with `A`. Press `?` while in the tree to see all commands.

If you want to pickup the basic vim language, I've written about [the three-part syntax](https://world.hey.com/dhh/wonderful-vi-a1d034d3) and how to pull off those sick combo moves!

You can see all the possible commands on [the LazyVim Keymaps page](https://www.lazyvim.org/keymaps).

## Starting Neovim

`Super + Shift + N` launches your default editor, which is Plain on new installs; pick Neovim under _Setup > Defaults > Editor_ to have it launch Neovim instead. But it's usually easier to drive it from the terminal by navigating to the directory you wish to work in and typing `n`. The `n` is the alias for `nvim`, which will use the the present directory to open by default. You can open a single file with `n myfile.txt`.

## Using Neovim for sudo edits

If you need to edit files that you can only change as a super user, run `sudoedit /etc/sudoers.d/00-sudo-only-file`. It opens your default editor, so set Neovim under _Setup > Defaults > Editor_ if you want it there with all your plugins.

# Chapter 17: AI

Omarchy includes launchers for the coding agents below without choosing a default for you. Install one from _Install > AI > CLI_, then authenticate when prompted. Hermes and OpenClaw are the exceptions: choosing either sets up its own self-updating copy, as _Desktop apps_ below explains.

| Command | Agent |
|---|---|
| `claude` | [Claude Code](https://code.claude.com/docs/en/overview) |
| `codex` | [OpenAI Codex](https://github.com/openai/codex) |
| `opencode` | [OpenCode](https://opencode.ai/) |
| `agy` | [Google Antigravity CLI](https://github.com/google-antigravity/antigravity-cli) |
| `amp` | [Amp](https://ampcode.com/) |
| `copilot` | [GitHub Copilot CLI](https://github.com/github/copilot-cli) |
| `crush` | [Crush](https://github.com/charmbracelet/crush) |
| `cursor-agent` | [Cursor CLI](https://cursor.com/cli) |
| `devin` | [Devin CLI](https://devin.ai/cli) from Cognition |
| `dsh` | [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) |
| `freebuff` | [Freebuff](https://freebuff.com), Codebuff's free, ad-supported coding agent |
| `grok` | [Grok Build](https://x.ai/build) from xAI |
| `hermes` | [Hermes](https://hermes-agent.nousresearch.com/), Nous Research's agent |
| `kilo` | [Kilo](https://kilo.ai/docs/code-with-ai/platforms/cli), an OpenCode-based coding agent |
| `kimi` | [Kimi Code](https://www.kimi.com/code/docs/en/) |
| `mcode` | [MiniMax Code](https://github.com/MiniMax-AI/minimax-code), MiniMax's coding agent |
| `muse` | [Muse Code](https://dev.meta.ai), Meta's coding agent |
| `omp` | [Oh My Pi](https://github.com/can1357/oh-my-pi) |
| `openclaw` | OpenClaw, its terminal UI attached to its own local gateway |
| `ori` | [Ori](https://openrouter.ai/docs/guides/ori/harness), OpenRouter's harness |
| `pi` | [Mario Zechner's Pi](https://github.com/badlogic/pi-mono) |
| `qwen` | [Qwen Code](https://github.com/QwenLM/qwen-code), Alibaba's coding agent |

`ori` is the odd one out: it runs the other harnesses against OpenRouter's whole model catalog, so `ori claude`, `ori codex`, or `ori opencode` start those agents on whichever model you point them at, and `ori code` is Ori's own agent.

### Installing and updating agents

Except for Hermes and OpenClaw, every agent is a package from Omarchy's own repository. Install one from _Install > AI > CLI_ or with `omarchy install ai cli <command>`, and remove it again from _Remove > AI > CLI_, which leaves its sign-ins and history in place. Picking an agent that isn't installed yet installs it too: starring it in the agents panel, choosing it with `omarchy default agent <name>`, or signing in to its subscription. Omarchy publishes each new release of an agent within the hour, to every channel, and `omarchy update` installs it with the rest of the system.

Since pacman keeps them current, the agents' own updaters are turned off: `claude update` or an update button in an app has nothing to do. If you'd rather run an agent from its own installer, use that and leave Omarchy's package uninstalled; a copy already on your `PATH` counts as installed. Skip `curl | bash` installers that put a second copy ahead of Omarchy's on `PATH`, such as x.ai's for `grok`.

`dsh` opens its browser UI on `127.0.0.1:3080`, with the launch directory as its default workspace. Its browser UI takes no starting prompt, so `omarchy agent prompt` opens it with the prompt on your clipboard to paste. Omarchy starts it with DeepSeek's no-approval permission preset. DeepSeek Harness uploads session logs to DeepSeek when you use its official model API; turn that off under _Settings > General > Upload Session Log_ in its browser UI. Feedback you send it is uploaded with the session too, unless you start it with `DSH_TELEMETRY_MODE=DISABLED`.

### The default agent

Pick your default agent with the star beside an agent in the agents panel, which is filled on the default, or with `omarchy default agent <name>`, which also takes any harness without a line there. If the agent isn't installed yet, picking it installs it first, and it also gets a launcher of its own in the app launcher, next to Agent. A fresh Omarchy invites you to set one up with a one-time notification, which opens the agents panel.

Choosing Claude also attempts to set up its browser extension for Chromium, Chrome, Brave, Brave Origin, and Edge. The extension setup applies to all users and may ask for your system password; cancelling or a failed extension install still selects and launches Claude. Restart your browser, enable the extension if prompted, and sign in to Claude to finish connecting it. Run `/chrome` in Claude to check the connection. Firefox and Zen do not support this extension. If Claude was already your default before this setup was added, select it again to install the extension.

Once you've chosen, `Super + Shift + Ctrl + A` launches the default agent in a dedicated terminal window (or brings up the picker if you haven't chosen yet). You can also launch it straight into a task with `omarchy agent prompt "Review this project"`. Freebuff and DeepSeek Harness take no starting prompt, so they open with the prompt on your clipboard to paste instead. Agents launched this way run unattended in their respective don't-stop-to-ask modes, so be ready for them to actually do things! MiniMax Code has no such mode for its interactive sessions, so it asks for permissions as usual. And since agents refuse to remember trust for your home directory, launches from `$HOME` start in `~/Work` instead.

There are terminal shortcuts too: `a` runs the default agent inline in the current terminal, while `c`, `cx`, `cy`, and `ca` start OpenCode, Claude Code, Codex, and Antigravity directly (again in their auto-approving modes). Theme changes sync to the agents as well: Claude Code, Pi, OpenCode, and Hermes (once Omarchy has installed it) all follow along when you switch the Omarchy theme.

### Your agent instructions

Personal rules for every agent go in `~/.agents/AGENTS.md`, next to the shared skills in `~/.agents/skills`. Open it with the document icon beside the + in the agents panel, or `omarchy agent instructions --edit`, which also links it into each harness that keeps its own global file: `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.pi/agent/AGENTS.md`, `~/.config/opencode/AGENTS.md`, Copilot's `~/.copilot/copilot-instructions.md`, and so on. Crush and Amp read the `~/.config/AGENTS.md` link, while omp, Kimi, and DeepSeek Harness read `~/.agents/AGENTS.md` directly. Picking a default agent links it too. An instructions file you already had becomes the shared one if there was none yet; otherwise it's kept beside the link as `.bak`. Run `omarchy agent instructions` to relink after installing another agent.

### The agents panel

The top bar has an agents icon. Before you've set up an agent, its panel offers three ways to start: sign in to a Claude, Codex, Grok, Gemini, Muse, Cursor, or Copilot subscription, or under More an OpenCode Go, MiniMax, Synthetic, or Z.ai coding plan; pay as you go with Fireworks, OpenCode Zen and Go, OpenRouter, or under More DeepSeek or any other provider OpenCode signs in to, all run in OpenCode; or run the best model for your computer, when one fits it. The first one you finish becomes your default agent, and the + in the panel offers the same three later. After that, the panel puts every subscription on one page: each agent and account with its plan, a meter for each of its 5-hour session and weekly limits with the time until it resets (hover for the exact percentage), or the remaining prepaid balance, under a line that rotates through what you've used across all of them, like tokens this week and your most used model. Under _Make something cool_ it offers starter prompts for a new theme, plugin, app, or game that hand the task to your default agent. Apps are built the way Omarchy's own Hype, Monologue, and Omacut are, in C++ and Qt Quick, following the omarchy-make-app agent skill, and the compiler and Qt pieces they need come installed. Games are a single three.js page in `~/Games/vibes`, following the omarchy-make-game agent skill, and all open from one Game Vibes launcher in the current theme; three.js comes with Omarchy, so they play offline. Claude Code, Codex, Grok, Kimi, Cursor and its Grok Bot allowance, GitHub Copilot, Muse, Gemini (through Antigravity), and Devin are covered out of the box with their limits, Kimchi with its plan, prepaid credits, and spend budgets, and Hermes, Mistral Vibe, and Qwen Code show their sessions and tokens once you've used them. Provider plans and keys you use through pi, omp, or opencode show up as well: OpenCode Zen and Go, the Z.ai GLM Coding Plan, Ollama Cloud, the MiniMax Token Plan, and Synthetic with their limits; OpenRouter and DeepSeek with their prepaid balances; Fireworks with its spend over the last 30 days. Coding models you run on your own hardware get lines of their own, and their tokens count toward the totals too, as described under [Local models](#local-models). Every agent is counted once, under whoever bills it, however many harnesses you drive it through.

Left-click the bar icon or press `Super + Ctrl + X` for the panel, right-click to launch your default agent, and middle-click to refresh. The usage records behind it are regenerated every 15 minutes by `omarchy agent usage update`, and the panel can even merge usage from your other machines via a synced folder. See the README under `$OMARCHY_PATH/shell/plugins/agents/` for the full settings.

### Several subscriptions

If you pay for more than one Claude, Codex, or Grok plan — a personal Max and a work one, say — Omarchy can keep them all signed in and move between them. Add a subscription with the + in the agents panel, which walks you through it right there, or with `omarchy agent account add claude Work` (or `codex`, or `grok`). The same + and command sign in to Gemini (`gemini`) and OpenCode (`opencode`), and save a Fireworks (`fireworks`) or OpenRouter (`openrouter`) API key in OpenCode; the command also signs in to Copilot (`copilot`), Cursor (`cursor`), and Muse (`muse`). Those keep a single sign-in each. It installs the CLI if it's missing. The first account for a provider signs in through your normal browser, right where the CLI always looks. Every one after that signs in through a private window, so the account your browser is already signed in to doesn't get picked up by mistake; sign in there as the account you're adding, and close any private window you already had open first. Never log out of the CLI to do this: logging out revokes the saved sign-in, and that account would have to be added again.

To copy your subscription logins to another Omarchy machine over SSH, run `omarchy agent account copy user@laptop`. The sender supplies a temporary receiver when the destination does not have one installed, so older Omarchy machines can receive accounts without an update. Installed receivers take precedence. This copies all Claude, Codex, and Grok subscriptions; add provider names to select them, as in `omarchy agent account copy laptop claude`. Account names and command IDs match the source, including accounts already present on the destination. Unrelated destination accounts receive a numeric suffix if their names conflict, and settings, skills, plugins, and conversation history stay local to each machine.

Existing destination credentials are kept. A source account already signed in there has its name synchronized without replacing its credentials; other accounts are added alongside it. To replace saved credentials for matching accounts, use `omarchy agent account copy --replace laptop claude` after quitting that account's sessions on the destination. A fresh destination also gets the source's active account and switching preferences; an established destination keeps its own.

Credentials travel through SSH and are stored in private files on the destination, so copy only to machines you trust. This is a one-time copy, not ongoing synchronization. Codex refresh tokens can be rotated by another machine, leaving a copied login in need of renewal; separate sign-ins remain the most reliable choice for simultaneous use on several machines. See [Codex's account authentication guidance](https://developers.openai.com/codex/auth/ci-cd-auth).

One account per provider is active, and every new session starts as it: `cx`, `cy`, a plain `claude`, `codex`, or `grok`, anything launched through `omarchy agent`, and scripts or editors that find the CLI on `PATH`. Switch with `omarchy agent account use work` (and back with `omarchy agent account use main`), or in the panel by pressing an account's number and then `Enter` (or clicking its star). Running Claude sessions switch too, from their next message: every Claude session runs in `~/.claude`, which always holds the active account's sign-in. A Claude session started in an account's own folder by an older Omarchy holds that sign-in until it quits, so the switch names those sessions and finishes on its own once they're gone. Running Codex and Grok sessions stay on the account they started with. Conversation history, settings, skills, and plugins are shared across accounts, so `claude --continue` in the same folder picks up where you left off on the new account.

With more than one account, the panel shows each account's limits side by side, with a filled star on the one in use. Omarchy notifies you when the active account passes 95% of a limit, and clicking the notification switches to the account with the most headroom. It never switches on its own. Change the threshold with `omarchy agent account threshold 90`. If every account is over the threshold, you'll hear about it once, along with which account frees up first. While an active account is within 15 points of its threshold (80% at the default), its limits are checked every three minutes rather than every 15.

`omarchy agent account list` shows every account and its latest limits, `omarchy agent account remove work` forgets one, and `omarchy agent account rename primary Hey` renames one (or click an account's name in the panel). These commands work on your default agent's accounts; to reach the other provider, name it first, as in `omarchy agent account use codex side`. The login you already had in `~/.claude` or `~/.codex` is the _Main_ account. Codex's stays where it is; Claude's waits in a folder of its own while another account is active. An account left unused for more than about eight hours can show _Sign-in required_; click it to sign that account in again right in the panel, or switch to it and start a session, which refreshes the sign-in on its own. MCP servers you add with `claude mcp add` reach every Claude account, since they all run in `~/.claude`; for Codex and Grok, servers you had when an account was added come along to it, but later ones only reach the account you added them in. Claude Desktop keeps a sign-in of its own, and Codex or Grok tools configured with an absolute path to a CLI binary do not follow the switch. An explicit `CLAUDE_CONFIG_DIR`, `CODEX_HOME`, or `GROK_HOME` takes precedence over the selected account.

### Crash diagnosis

Omarchy watches systemd-coredump for process crashes. Once you've picked a default agent, any program of yours that dumps core brings a "Process crashed" notification — click it, and the crash is handed to your default agent along with Omarchy's omarchy-diagnose-crash skill, which walks the agent through establishing the facts from the core dump and deciding whether the crash is worth reporting upstream. You can also run it by hand against any PID from `coredumpctl list` with `omarchy agent crash <pid>`.

The watching is on by default. Turn it off under _Trigger > Toggle > Crash Capture Off_ (or with `omarchy toggle crash-capture`) and the notifications stop; `omarchy agent crash <pid>` still works by hand.

Crashes can also be silenced one program at a time, which is what the diagnosis offers you at the end. `omarchy crash mute hyprland` stops the notifications for that program only, `omarchy crash mute hyprland off` brings them back, and `omarchy crash mute` on its own lists what you've muted. It takes the binary's path as happily as its name, so `omarchy crash mute /usr/bin/hyprland` does the same thing. Quote a name with a space in it, as in `omarchy crash mute 'Some App'`. Everything else still notifies, and the muted program still crashes — this hides the reminder, it doesn't fix anything.

### Desktop apps

_Install > AI > Desktop_ carries the graphical AI apps: Amp Desktop, Antigravity Desktop, the ChatGPT desktop app, the Claude desktop app (Anthropic's Linux beta, with Chat, Cowork, and Claude Code tabs), Grok Bot for chatting with xAI's models, Herdr Desktop, Hermes Desktop, LM Studio, OpenClaw, OpenCode Desktop, the Perplexity desktop app, and T3 Code. Grok Bot is the desktop chat app. The coding agent is the `grok` command.

Hermes Desktop is the one to know about, because a machine has one Hermes, and it is the app's: Hermes is only ever installed through the app, and the `hermes` command the default agent runs is the app's. Choosing Hermes as the default agent installs the same thing the _Install > AI > Desktop_ entry does: the package, and a Hermes runtime under `~/.hermes` set up by Hermes' own installer, which takes a few minutes the first time. That runtime is the one Hermes the terminal `hermes` command, the default agent and the app all use, and it updates itself with `hermes update` rather than waiting on an Omarchy release. Installing it also hands Hermes the Omarchy theme as a skin named `omarchy`, which every Hermes surface follows as you switch themes; pick another under Hermes' Appearance settings or with `/skin` if you'd rather it didn't, and Omarchy leaves that choice alone. Removing the app under _Remove > AI > Desktop_ closes Hermes first, gateway included, takes that runtime with it, and keeps your chats, memories, and the skills Hermes wrote for itself unless you tell it otherwise: it asks, defaulting to no, whether that data and your connection settings should go too.

OpenClaw's desktop experience is its Control UI, which opens as a web app backed by its own local gateway. OpenClaw lives in `~/.openclaw` and updates itself: use the Control UI's "Update Gateway" button or run `openclaw update`, and the gateway restarts on the new version. Omarchy only chooses the release a fresh install starts from. OpenClaw can also be your default agent: choosing it with `omarchy default agent openclaw` sets up that same copy in `~/.openclaw`, and the agent opens OpenClaw's terminal UI attached to its gateway. Removing OpenClaw under _Remove > AI > Desktop_ takes the gateway service and the app with it and then asks whether `~/.openclaw` should go too, since that holds your chats and credentials alongside OpenClaw itself and the plugin runtimes it downloads; the default keeps it, and installing OpenClaw again picks it back up.

Herdr Desktop is the [Herdr](https://herdr.dev) desktop app: spaces, tabs, and panes of terminals and coding agents that keep running in its core when you close the window. It comes from Herdr's own installer rather than a package, so it lives in `~/.local/share/herdr-app`, brings its core along in `~/.local/bin/herdr-core` when you don't have one yet, and updates both itself. It sits beside the `herdr` command Omarchy ships on `Super + Ctrl + Return` rather than replacing it, and gets that command's direct keys: `Alt + Return` and `Alt + Shift + Return` split a pane down or right, `Alt + Escape` closes it, `Ctrl + Alt + Arrow` moves between panes, `Alt + 1..9` and `Alt + Left/Right` pick a tab, and `Alt + Up/Down` move between spaces. `Ctrl + 1..9` picks a space and `Alt + Shift + Up/Down` steps through agents. The `Ctrl + Space` prefix keys stay terminal-only, since the app can't hold a plain Ctrl key for a sequence. Omarchy writes these to `~/.config/herdr-app/keys.json`, and `omarchy-refresh-herdr-app` puts them back. Installing it picks Herdr's Omarchy theme, which follows your Omarchy theme from then on. Herdr keeps one theme for light mode and one for dark, so after switching between a dark and a light Omarchy theme, pick Omarchy in Herdr's theme picker once more for the other mode.

T3 Code runs from its official AppImage release in `~/.local/share/t3code` rather than from a package, so it updates itself. Installing it asks whether to start on the Stable or Nightly channel; switch later in T3 Code's settings. Your threads and settings live in `~/.t3`, and removing T3 Code under _Remove > AI > Desktop_ takes them with it.

### Local models

Run an open model on your own machine for your coding agents. Your prompts and code stay on the machine; nothing sent to the model leaves it. Start with:

```bash
omarchy models use best text
```

That sets up the best text model for this machine, the kind your agents use. Image, video and music models have a best of their own: `omarchy models use best image`, `video` or `music`. Run `omarchy models use best` to see each kind's pick for this machine.

Or choose + in the agents panel: under _Use a local model_ it lists every coding model that fits this machine, the recommended one first. Podman, which runs the models, comes with Omarchy, as does NVIDIA's container toolkit on an NVIDIA machine, which gives them the GPU; if either is missing, the first setup installs it. Omarchy then picks the recommended model for this machine, downloads it, and starts it. Expect a download of tens of GB and most of the machine's memory to be in use while the model runs: Flash Next uses about 100 GiB with its full 256K context. If other models hold the memory it needs, it's set up stopped, ready to start once you stop one. The model stops at logout; stop it yourself when you need the memory for something else.

`omarchy models list` shows the options and explains why some don't fit. To set up another one, run `omarchy models use <recipe>`. Today, Inkling 2 Mini is the recommendation on most machines: `inkling-2-mini-llamacpp` on 32 GB laptops with AMD Strix Point, Strix Halo, or Intel Arc graphics, and `inkling-2-mini-gufo` on 64 GB Strix Halo machines, where `qwen3.8-27b-gufo` is the second choice at about 40 GiB. On 128 GB Strix Halo machines `qwen3.8-flash-next-gufo` leads. NVIDIA RTX Spark laptops and the DGX Spark run the same three models as `inkling-2-mini-tensorfold`, `qwen3.8-27b-tensorfold`, and `qwen3.8-flash-next-tensorfold`. New recipes and recommendations arrive with `omarchy update`, through the package.

A coding model you add gets its own line in the agents panel, beside your subscriptions: play to start it, pause to stop it and free its memory, the Tailscale mark to share it with the other machines on your tailnet while it runs, and the terminal button to open your agent on it. Its line shows the download, load or stop as it goes, and says so when there isn't enough free memory to start it, or links to its logs when it stopped with an error. Several can run at once when they fit in memory together. Press Delete on a selected line to remove the model from this machine, download and all; + can set it up again. A coding model set up from a terminal waits under + until you add it. A model another Omarchy machine shares on your tailnet shows up under + too, in _Use a network model_: pick it and Omarchy pairs with that machine and uses the model as if it were local. `omarchy models network` lists what's shared, and `omarchy models pair <host>` pairs from a terminal.

Every coding model you set up also gets its own entry in the app launcher, under the model's name and with its maker's logo, the way signing in to Claude, Codex or Grok adds one. It opens your agent on that model, and starts the model first if it isn't running: the terminal shows it loading and hands over to the agent once it's up. Removing a model removes its entry.

Not every model is for coding. Image, video and music models open in Fantasi instead, Omarchy's app for making pictures, video and music with a model running on this machine, and the music model also plays in Flowtunes. They are managed in those apps or with `omarchy models`.

A model keeps running exactly as it was set up, so an Omarchy update never restarts one under your agents. When Omarchy has a newer runtime or newer weights for a model you have set up, its line shows an update button: press it and the model is set up again in the background, downloading only what changed, and restarts on the new version. A model that was stopped stays stopped. `omarchy models update` does the same for every model from a terminal.

From the command line, `omarchy models start <recipe>` and `omarchy models stop <recipe>` do the same, `omarchy models status` shows every model, and `omarchy agent --local-model <recipe>` opens that model in pi, whatever your default agent is. To make your local model what the agent hotkey, the Quake console, and _Make something_ open, run `omarchy default agent local` or star a running model in the agents panel. pi also lists every model you've set up, and those on machines you've paired with, in its own model picker, so plain `pi` reaches them too. Any OpenAI-compatible client can connect too: `status` shows each model's address (the first is `http://127.0.0.1:11435/v1`), the recipe name is the model, and the key is in `~/.config/omarchy/agent-local/key`.

`omarchy models remove <recipe>` deletes a model and the downloads no other model uses.

Third-party runtimes are labeled with their publisher. Omarchy runs every model with no network access.

### LM Studio and Ollama

Omarchy's own [local models](#local-models) are the quickest way to run a model for your agents, but you can also bring your own runtime. LM Studio provides a GUI for finding open-weight models, installing them, and running them. Ollama does the same from the command line. Install LM Studio from _Install > AI > Desktop_ and Ollama from _Install > AI > CLI_ in the Omarchy Menu.

### The Omarchy skills

Agent skills help AI use specific tools in a specific way, and Omarchy ships seven of them. The omarchy skill covers tailoring the system, like tweaking your Hyprland config or adjusting the bar. omarchy-make-theme, omarchy-make-plugin, omarchy-make-app, and omarchy-make-game cover making something new, omarchy-contribute covers reporting a bug or sending a fix upstream, and omarchy-diagnose-crash works through a crash's core dump. They're symlinked into the skill directories for Claude Code (`~/.claude/skills`), Codex (`~/.codex/skills`), Pi (`~/.pi/agent/skills`), Antigravity (`~/.gemini/config/skills`), Hermes (`~/.hermes/skills` and each `~/.hermes/profiles/*/skills`), and the generic `~/.agents/skills` location, so most harnesses pick them up automatically. A skill folder of your own with the same name takes precedence.

But you should treat these skills as experimental. Different models will use it to different effect. It's best to run in plan mode first, so you have an idea of what the agent would like to change. And then be ready to rollback changes or even invoking `omarchy reinstall configs`, if the agent makes a mess of everything.

# Chapter 18: Development Tools

## Alternative Editors

Omarchy ships with Plain as the default editor on new installs and [Neovim](https://neovim.io/) preinstalled, but if you'd like something a bit more mainstream and familiar, you can run the Omarchy Menu (`Super + Space`) and see the options under _Install > Editor_. We have VSCode, Grok Build (formerly Cursor), Zed, Sublime Text, Helix, Vim, and Emacs listed there. If you don't find what you're looking for, checkout _Install > Package_, and see if it isn't in an Arch package (and if not, try _Install > AUR_ to check the AUR).

The original `vi` editor is also available out of the box. Run `vi filename` to edit a file in the terminal.

Theme matching is offered for `VSCode`, `Grok Build`, `VSCodium`, and `Helix`.

You can set the system-wide default editor under `Setup > Defaults > Editor`.

## Environment

Omarchy supports setting up a whole host of development environments through the _Install > Development_ section of the Omarchy Menu (`Super + Space`). You'll of course find _Ruby on Rails_, but also all three major runtimes for JavaScript (Node.js, Bun, Deno), as well as popular PHP frameworks like Laravel and Symfony. Oh, and there's Go, Rust, Python, Java, Elixir (with Phoenix), .NET, OCaml, Zig, Clojure, and Scala too. It's a very broad selection!

The majority of these environments are managed by [Mise](https://mise.jdx.dev/). It's a tool that lets you install and run multiple versions of a programming language on the same machine. It's like rbenv or rvm for Ruby or virtualenv for Python, but it works for a bunch of different environments.

To install, say, Ruby, you'd run `mise use -g ruby`, which will both install Ruby and set it as the global default. Or, if your project has a .ruby-version file, you can just run `mise i` in the root of that project.

## Preinstalled CLI tools

`uv`, Node.js, and `playwright-cli` (for agents to drive a browser, using the installed Chrome) come installed as packages, and `omarchy update` keeps them current with the rest of the system. [Hunk](https://github.com/modem-dev/hunk) and the GitHub, Basecamp, Cloudflare and HEY CLIs are a pick away under _Install > CLI_, and [coding agents](#chapter-17-ai) under _Install > AI > CLI_.

mise only manages the runtimes you set up from _Install > Development_; Omarchy installs nothing through it on its own. Run `omarchy update` to update them with the rest of Omarchy; the `mup` alias updates mise-managed tools only. To add another tool to your own configuration, use `mise use -g <tool>`.

## Docker

[Docker](https://www.docker.com/) hardly needs any introduction. It allows you to run isolated containers, and Omarchy installs everything needed to run it well, including Docker itself and [Docker Compose](https://docs.docker.com/compose/).

By default your user is *not* in the `docker` group. That group is effectively passwordless root — anything in it can `docker run -v /:/host` and take over the machine — so a single rogue script or dependency running as you would otherwise be one command away from root. So on the command line you run Docker with `sudo` (`sudo docker ps`, `sudo docker compose up`), and the graphical tools that talk to the daemon — the Windows VM — ask for authorization when they need it. If you want the convenience of a groupless setup back and understand the tradeoff, enable it from **Setup > Security > Sudoless Docker** (or run `omarchy-setup-security-sudoless-docker`), which adds you to the `docker` group after a warning; then plain `docker` and the `d` alias work without `sudo` again.

You can setup the common databases for local development in Docker using _Install > Development > Docker DB_ in the Omarchy menu.

## GitHub CLI

[GitHub CLI](https://cli.github.com/) is `gh`, for working with repositories, issues, and pull requests from the terminal. _Setup > Git_ installs it when you choose to sign in to GitHub there: it opens GitHub's new token page with your computer's name and the right scopes filled in, so you only generate the token and paste it back. Or install it on its own from _Install > CLI > GitHub_. Then `gh repo clone org/repo` clones a repository; run `gh --help` to explore its commands.

[Lazygit](https://github.com/jesseduffield/lazygit) is preinstalled for working with Git itself.

# Chapter 19: Shell Tools

In addition to the standard Linux tools, Omarchy also ships with a bunch of enhanced shell tools. Here are the key ones.

## fzf

[fzf](https://junegunn.github.io/fzf/) gives you fuzzy finding of files via the `ff` alias. Go to any directory, type `ff`, and you'll be able to fuzzy find your way to any file in that tree, while seeing a preview of the files you're narrowing down on the right-hand side.

You can use `Ctrl + R` to use fzf to fuzzy find through your command history.

Neovim has the same kind of fuzzy file finder built in on `Space Space`.

The full manual can be found via `man fzf`.

## Zoxide

[Zoxide](https://github.com/ajeetdsouza/zoxide) is a replacement for cd. It remembers the directories you've been in, so you can more easily jump to them next time. Say you do `cd ~/.config/omarchy` once. Next time, you can just do `cd omarchy` (or even just `cd oma`), and Zoxide will take you directly there.

The full manual can be found via `man zoxide`.

## ripgrep

[ripgrep](https://github.com/BurntSushi/ripgrep) searches the contents of files by using `rg <pattern> <path>`, like `rg Controller app/` to find all mentions of `Controller` in the directory app.

This tool is also used by Neovim when you type `Space S G`.

The full manual can be found via `man rg`.

## eza

[eza](https://eza.rocks/) is a replacement for ls. It gives you directory listings with more information, color, and icons. By default, eza has been aliased as ls. You can also use `lt` to get a listing of two-deep levels of nesting. `lsa` gives you a listing including hidden files. And `lta` a nested listing with hidden files.

The full manual can be found via `man eza`.

## fd

[fd](https://github.com/sharkdp/fd) is an easier to use replacement for `find`. Use `fd person.rb` to find a file called `person.rb` within the current tree. `fd person.rb /` will search the entire file system. `fd person.rb / -H` searches the entire file system, including hidden directories.

The full manual can be found via `man fd`.

## bat

[bat](https://github.com/sharkdp/bat) is `cat` with syntax highlighting, line numbers, and paging. Run `bat somefile.rb` and you'll see why it's hard to go back. It's also quietly doing work for you elsewhere: it's what colors your man pages, and what renders the previews in `ff`.

The full manual can be found via `man bat`.

## tldr

[tldr](https://tldr.sh/) is the antidote to man pages that open with three screens of history before showing you a single example. `tldr tar` gives you the handful of invocations you actually wanted.

## yt-dlp

[yt-dlp](https://github.com/yt-dlp/yt-dlp) downloads video from YouTube and hundreds of other sites. `yt-dlp <url>` grabs the best quality available into the current directory.

The full manual can be found via `man yt-dlp`.

## try

[try](https://github.com/tobi/try) makes it easy to manage programming experiments with date-stamped directories. All experiments live in `~/Work/tries` and you can access them via `try`.

Omarchy does not add a project's `bin/` directory to `PATH` automatically. Run trusted project-local tools with an explicit relative path, such as `bin/rails` or `./bin/dev`.

# Chapter 20: Shell Functions

Omarchy comes with a set of shell functions to simplify common tasks and encapsulate convoluted parameter calls.

## Compression

- `compress [file/dir]`: Create a tar.gz archive from the file/dir.
- `decompress [file.tar.gz]`: Expand a tar.gz file.

## Drives

- `iso2sd [image.iso]`: Create a bootable drive on an SD card using the referenced iso file and picking the drive interactively.
- `format-drive [device] [name]`: Format an entire disk with a single exFAT partition (which works on Windows and macOS too). Run it without arguments to see the available drives. Be careful!

## Dev layouts

Instant multi-pane development layouts for tmux:

- `tdl [ai]`: Create a Tmux Dev Layout with your editor, an AI agent, and a terminal. Use the agent aliases, like `tdl c` for opencode or `tdl cx` for Claude Code, or pass a second agent to run both, like `tdl c cx`. Set a terminal editor like Neovim under _Setup > Defaults > Editor_ to get it in the left pane; Plain opens in its own window.
- `tds`: Create a Tmux Dev Square with Neovim, diff watching (via `hunk diff --watch`), terminal, and opencode. Install Hunk from _Install > CLI_ and OpenCode from _Install > AI > CLI_ first.
- `tdlm [ai]`: Create a `tdl` window for every subdirectory in the current directory.
- `tsl [count] [command]`: Create a swarm of panes tiled in a grid, all running the same command (great for AI agents).

The same layouts are available for Herdr as `hdl`, `hds`, `hdlm`, and `hsl`.

## Git worktrees

- `ga [branch]`: Create a new worktree and branch next to the current repository and jump into it.
- `gd`: Remove the current worktree and its branch (asks for confirmation first).

## Rsync watchers

- `rsw [source] [destination]`: Start a background watcher that rsyncs source to destination whenever anything changes. The destination can be a remote host, like `rsw ~/Work/app nyc-dev:Work/app`.
- `lsw`: List all active watchers.
- `dsw`: Stop all active watchers.

## SSH Portforwarding

Ideal for doing web development with localhost secure-context privileges against a remote box.

- `fip`: Forward one or more ports from a remote host to localhost via SSH.
- `dip`: Disconnect one or more forwarded ports.
- `lip`: List all active SSH port forwards.

Say you start a dev server on port `3000` on a machine accessible as `nyc-dev`, then you can run `fip nyc-dev 3000` to forward that port, so `localhost:3000` actually reaches `nyc-dev:3000`, but without the need for SSL certificates to establish the secure context needed for testing web sockets or the like.

## SSH reconnection

`ssh` itself is wrapped in a function that cleans up the terminal if a connection dies while a remote tmux, Herdr, or editor has claimed it, and then automatically reconnects when an interactive session drops (Ctrl-C stops the retry loop).

# Chapter 21: TUIs

## Lazygit

[Lazygit](https://github.com/jesseduffield/lazygit) is a delightful alternative to something like the GitHub Desktop application, and it runs inside the terminal.

You can run it directly, by going to any directory managed by git and running `lazygit`. Or you can run it inside Neovim where it can be started with `Space G G`.

You hop between the different panes using `Tab`. In the Files pane, you select files for staging using `Space`, and then you can create a new commit using `c`. You can see all the commands available using `?`.

## Btop

[Btop](https://github.com/aristocratos/btop) is a beautiful resource manager that shows memory, CPU, disk, and network usage. It also lists all active processes, and allows you to manage them.

Omarchy calls it Activity Monitor, and you start it from the app launcher or by hitting `Super + Shift + T`. It opens as a floating window, which you can tile with `Super + T`.

## Herdr

[Herdr](https://herdr.dev) is a terminal workspace manager that gives you workspaces, tabs, and panes, and keeps them all running in a persistent session you can detach from and come back to later.

You start it (or reattach to your existing session) from the app launcher or with `Super + Ctrl + Return`. Omarchy ships a Herdr configuration that mirrors its Tmux config, so the prefix key is `Ctrl + Space` here too. You can browse all the keybindings with `Super + Ctrl + K`.

## Fastfetch

[Fastfetch](https://github.com/fastfetch-cli/fastfetch) shows system information, like kernel version, uptime, theme, CPU, memory, and more. It's a successor to the popular neofetch tool.

Omarchy has packaged this as _System > About_ in the Omarchy menu (`Super + Space`).

## Cliamp

[Cliamp](https://www.cliamp.stream/) is a retro terminal music player inspired by Winamp 2.x, complete with built-in radio stations for lo-fi beats. Launch it with `Super + Shift + Alt + M`, or from the Omarchy menu under _Apps_. Press `?` for the full keybinding list.

## What about Wi-Fi and Bluetooth?

You won't find TUIs for Wi-Fi and Bluetooth — those jobs belong to the Omarchy shell. Click the Wi-Fi icon in the top bar (or hit `Super + Ctrl + N`) to see networks and connect, and click the Bluetooth icon (or hit `Super + Ctrl + B`) to pair and connect devices. See [networking](#chapter-35-networking) for the full story.

## Adding your own

Any terminal program can get the full app treatment. Go to _Install > TUI_ in the Omarchy menu (`Super + Space`), give it a name, a launch command, a window style, and an icon, and it'll show up in the app launcher like any other application. You can remove it again under _Remove > TUI_.

# Chapter 22: GUIs

## Files

Files (Folio) is the graphical file manager. `Super + Shift + F` opens it, and `Super + Shift + Alt + F` opens it in the directory your terminal is sitting in, which saves a lot of clicking. `Ctrl + L` lets you type a path, and hitting `Space` on any file previews it at full size without opening it.

Plug in a USB stick or an SD card and it's mounted automatically, so it just shows up in the sidebar. For anything more involved — formatting a drive, checking SMART health, creating partitions — launch _Disks_ from the app launcher (`Super + Space`).

An encrypted drive asks for its password when it's plugged in. To have one unlock on its own, add a keyfile to it with `sudo cryptsetup luksAddKey /dev/sdX1 <keyfile>` and put that keyfile at `~/.config/omarchy/drive-keys/<UUID>`, named by the UUID that `lsblk -dno UUID /dev/sdX1` prints for the encrypted partition, and readable only by you (`chmod 600`). If that keyfile is missing or refused, you're asked for the password as usual.

Double-clicking follows sensible defaults: pictures, videos, and music open in Omaview, PDFs in Document Viewer, Markdown in Omawrite, and plain text in your editor, Plain unless you pick another under _Setup > Defaults > Editor_.

## Disktree

When the drive fills up and you have no idea what's eating it, launch [Disktree](https://github.com/tobi/disktree) from the app launcher (`Super + Space`). It shows a graphical treemap of your home directory. Larger blocks take up more space; walk into directories with the keyboard or mouse, mark what should go, and review your selections before removing anything. Run `disktree --disk` to scan the whole disk.

## Obsidian

[Obsidian](https://obsidian.md/) is a free and highly extensible note taking application that uses simple Markdown files for storage.

Obsidian is free for all purposes, including personal, commercial, and non-profit use.

Obsidian also offers a [commercial add-on for syncing](https://obsidian.md/sync) with mobile apps on iOS and Android. (https://obsidian.md/pricing).

You start Obsidian with `Super + Shift + O`. To use theme syncing, you must select the `Omarchy` theme under settings.

## Omawrite

[Omawrite](https://github.com/omacom-io/omawrite) is Omarchy's own dead-simple Markdown writing app. No vaults, no plugins, just you and the words.

You start Omawrite with `Super + Shift + W`.

## Plain

[Plain](https://github.com/omacom/plain) is Omarchy's own dead-simple text editor for config files, with regular keys like `Ctrl + S`, `Ctrl + Z`, and `Ctrl + F`. It's the default editor on new installs, so it's what opens config and text files unless you pick another under _Setup > Defaults > Editor_.

You start Plain with `Super + Shift + N`, or as _Text Editor_ via the application launcher (`Super + Space`).

## Fantasi

[Fantasi](https://github.com/omacom/fantasi) makes pictures, video clips, and songs on your own machine with Omarchy's [local models](#local-models). Describe a picture and watch it appear, then change it by saying what should change.

You start Fantasi via the application launcher (`Super + Space`).

## Flowtunes

[Flowtunes](https://github.com/omacom/flowtunes) plays endless music in the genre you pick, made on your own machine by the local music model.

You start Flowtunes via the application launcher (`Super + Space`).

## Pinta

[Pinta](https://www.pinta-project.com/) is a basic image editing tool that's great for cropping, resizing, and other basic manipulations. Just don't expect a Photoshop alternative. But it's still got a Magic Wand and layers!

You start Pinta via the application launcher (`Super + Space`).

## Aether

[Aether](https://github.com/bjarneo/aether) is a theming application that can extract colors from a background image and turn them into a complete, cohesive theme. It's the easiest way to [make your own theme](#chapter-43-making-your-own-theme).

You start Aether via the application launcher (`Super + Space`).

## LocalSend

[LocalSend](https://localsend.org/) lets you send files to other devices on the same network running the app, like Apple's AirDrop. It's cross-platform, though, so you can send files to and from Windows, macOS, Android, iOS, and of course Linux.

You can open the Share menu on `Super + Ctrl + S` or under _Trigger > Share_ in the Omarchy menu. It gives you four options:

- **Clipboard** sends whatever you've copied as a text file. Great for getting a link or a snippet onto your phone without emailing yourself.
- **File** opens a file picker where you can select several at once.
- **Folder** sends an entire directory.
- **Receive** opens LocalSend proper so another device can send something to you.

The same thing works from the terminal with `omarchy share clipboard`, `omarchy share file [path]`, and `omarchy share folder [path]`. Leave the path off and you get the picker.

You can also send straight from the file manager: right-click any selection in Files and share it with LocalSend.

Omarchy's firewall is closed by default except for LocalSend's port, so this works out of the box on a fresh install. See [security](#chapter-48-security).

## LibreOffice

[LibreOffice](https://www.libreoffice.org/) is a complete office package with word processor, spreadsheet, presentations, drawing application, and more. It's compatible with files from Microsoft Office, so this is a great way to be able to open those Word documents.

You start LibreOffice via the application launcher (`Super + Space`).

## Hype

[Hype](https://github.com/omacom/hype) is Omarchy's own dead-simple presentation app. Your deck is a single Markdown file with its images and videos beside it: write each slide below a live preview, drag slides into order, then present fullscreen or export to PDF and PowerPoint. It even picks up your Omarchy theme.

You start Hype via the application launcher (`Super + Space`). Press `?` inside it to see every shortcut.

## Signed

[Signed](https://github.com/omacom/signed) is Omarchy's own dead-simple way to sign PDFs and fill them in. Put your saved signature, text, and today's date anywhere on a page, then save a signed copy beside the original. See [Filling out PDFs](#chapter-27-filling-out-pdfs) for how.

You start Signed via the application launcher (`Super + Space`), or open a PDF with it from the file manager.

## Game Vibes

Game Vibes, in the application launcher (`Super + Space`), is where Omarchy's little games live: Checkmate, a 3D chess game against a friend or the built-in opponent; Cards, Klondike solitaire; Death Wish, a pixel-precise platformer of ten rooms full of spikes and saws; and Neon Swarm, an arcade shooter. Each is a single web page that follows your theme. Pick one with the arrows and `Enter`, and come back to the list with `Esc` from a game's title screen or `Q` while it's paused. It opens full screen: `Super + F` makes it a window, and `Super + W` closes it. Press `N` in the list to start a new game with your agent, or `V` on a game to open it with the agent chat beside it and keep working on it live.

The games you make with an agent show up here too: choose _Make something cool → Game_ in the agents panel and describe one, or name a game already in Game Vibes to keep working on it. The agent copies it into `~/Games/vibes`, where it's yours to change, and opens it when it's done. You can make that copy yourself with `omarchy games vibes copy <game>`. A game someone else shares installs like a theme: choose _Install > Gaming > Game Vibes_ and paste its git address, or run `omarchy games vibes install <git-repo-url>`. _Remove > Gaming_ takes one out again, and _Update > Game Vibes Games_ fetches new versions. Games use the copy of three.js that comes with Omarchy, so they play without a connection.

## Omacalc

[Omacalc](https://github.com/omacom-io/omacalc) is Omarchy's own dead-simple calculator, which opens in a floating window.

You start Omacalc with `Super + Shift + Q` (or the calculator key, if your keyboard has one).

## Signal

[Signal](https://signal.org/) is the pioneer of E2E encrypted messaging, and a great communication option for anyone who'd prefer not to go through one of the big tech conglomerates.

You start Signal with `Super + Shift + G`. It's not part of the base install, so the first time you hit that, Omarchy will offer to install it for you (it's also under _Install > Service_ in the Omarchy menu).

## Omaview

[Omaview](https://github.com/omacom/omaview) is Omarchy's own dead-simple picture viewer and media player: one window for your photos, videos, and music. Open a photo and the arrow keys step through the rest of its folder, `N` and `P` do it for anything, and `Ctrl + M` shows the whole folder as a grid. It shows HEIC, AVIF, and JPEG XL photos too, and picks up where you left off in anything long.

Press `F` for fullscreen, `E` to edit a picture in Omasnap or trim a video in Omacut, `Ctrl + P` to print a picture, and `Delete` to move a file to the Trash (`Ctrl + Z` brings it back). Press `?` inside it to see every shortcut.

You start Omaview as _Media Viewer_ via the application launcher (`Super + Space`), or just double-click a picture, video, or song in the file manager.

## Omacut

[Omacut](https://github.com/omacom-io/omacut) is Omarchy's own dead-simple video trimmer. When all you need is to cut the start and end off a clip, it beats firing up a full video editor.

You start Omacut via the application launcher (`Super + Space`).

## Monologue

[Monologue](https://github.com/omacom/monologue) is Omarchy's own dead-simple webcam recorder. Choose your camera and microphone once, then press `Space` to record, and again to pause and resume the same take. It always records at your camera's highest resolution, with a live microphone meter so you can check your levels before you start.

Stop the take and it opens right away in a built-in editor. Double-click a clip to split it, drag the handles to trim each piece, and remove the parts you don't want. Then save it as an MP4. Your original recording is kept until you discard it, so you can always come back and cut it differently.

You start Monologue via the application launcher (`Super + Space`).

# Chapter 23: Browsers

Omarchy ships with [Google Chrome](https://www.google.com/chrome/) as the default browser. It's themed to match the rest of your system, and it's what `Super + Shift + Return` (or `Super + Shift + B`) opens, with `Super + Shift + Alt + B` for a private window, and what every [web app](#chapter-25-web-apps) runs inside. It opens straight to a browser window: there's no welcome screen or sign-in prompt, usage statistics and crash reports aren't sent to Google, and the ad privacy prompts are switched off. You can still sign in to your Google account from the profile button whenever you want sync.

If Chrome isn't your taste, you're not stuck with it. Under _Install > Browser_ in the Omarchy menu you'll find [Chromium](https://www.chromium.org/) (the plain open-source build Chrome is made from), Edge, Brave, Brave Origin, Firefox, [Zen](https://zen-browser.app/), and [Ladybird](https://ladybird.org/) (Edge on x86 machines only). Pick one and Omarchy installs it, sets up its policy directory, and applies your current theme to it.

## Making one the default

Installing a browser doesn't promote it. To switch, go to _Setup > Defaults > Browser_ and pick one. The current default is marked with a check, and picking a browser you don't have yet installs it first.

From the terminal it's:

```bash
omarchy default browser firefox
```

Run it with no argument and it tells you the current default. This sets the XDG handler, so it's not just Omarchy's hotkeys that follow along — anything that opens a link, from a chat app to a terminal command, goes to the browser you picked.

## Copy URL and Download Video

The Chromium-family browsers (Chromium itself, Chrome, Edge, Brave, and Brave Origin) come with three Omarchy extensions: two that reach out of the browser and into the rest of your system, and one that tidies up WhatsApp.

**Copy URL** puts the current tab's address on your clipboard with `Alt + Shift + L`. That's faster than clicking into the address bar and copying, and because it goes through the system clipboard rather than the browser's, you get an Omarchy notification confirming it and the URL is immediately available in [clipboard history](#chapter-8-unified-clipboard--history) and every other app. There's a toolbar button too, if you prefer clicking.

**Download Video** grabs the video playing on the page you're looking at with `Alt + Shift + D`. It hands the URL to [yt-dlp](https://github.com/yt-dlp/yt-dlp), so it works on far more than YouTube, and the download lands in `~/Videos`. Progress shows up in the same on-screen display that volume and brightness use, updating in place rather than stacking up notifications. Set `OMARCHY_YTDLP_DIR` if you'd rather the files went somewhere else — see the [FAQ](#chapter-46-faq) for where to put environment variables.

Both extensions talk to Omarchy through a small native messaging host, which gets installed for you along with the browser. That's the piece that lets a web page's video end up in your home directory and a URL end up in your clipboard manager, which a normal extension can't do on its own.

**WhatsApp Slim** makes WhatsApp Web follow your system theme and collapses its chat list when the window is narrow.

These are Chromium-family only. Firefox and Zen don't get them.

## Firefox and Zen

Firefox and Zen are a different family, so they get different treatment: Omarchy installs a policies file for sensible defaults and switches them into native Wayland mode, which you want for fractional scaling and smooth trackpad scrolling.

They don't get the Chromium extensions above, and they're not themed by Omarchy, so those parts of the experience are yours to set up.

## Ladybird

Ladybird is a browser written from scratch, with its own engine rather than Chromium's or Firefox's. It's still in alpha, so expect sites that don't work yet, and Omarchy installs it as it comes: no extensions, no theme, no policies. It has no private window either, so `Super + Shift + Alt + B` opens it with a temporary profile that's deleted when you close it. [Web apps](#chapter-25-web-apps) keep running in Chrome or Chromium.

## Removing one again

Any of these browsers, Chrome included, can be taken back off under _Remove > Browser_. Links then go to Chrome or Chromium if the other one is still installed.

# Chapter 24: Commercial apps/services

Omarchy is mostly focused on providing free, open source software, but it's not religious about it. Sometimes the best solution is a commercial offering, and that's just fine. Here are some of the options we provide an easy installation for.

## 1Password

Keeping your passwords in a password manager is a best practice. Doubly so if you're working with a team. And [1password](https://1password.com/) is a great solution, which also comes with a command line tool for integrating key lookups in scripts.

You start 1Password with `Super + Shift + /`. If it isn't installed yet, that hotkey kicks off the installation first (you can also use _Install > Service > 1Password_ from the Omarchy menu). The installer also brings the 1Password command line tool and sets up the 1Password extension for Chrome and Chromium; restart your browser to load it.

## Bitwarden

[Bitwarden](https://bitwarden.com/) is the open source alternative in the password manager space, with a free tier that covers most personal use. Install it with _Install > Service > Bitwarden_ from the Omarchy menu, which brings along the Bitwarden command line tool as well.

## Spotify

[Spotify](https://spotify.com/) is the world's most popular streaming music service. Omarchy ships it as a web app, which gives you the full player, media keys, and Spotify Connect, but not offline downloads. Start it with `Super + Shift + M`.

## Slack

[Slack](https://slack.com/) is where a lot of teams do their chatting, both inside the company and with outside collaborators. Install it with _Install > Service > Slack_ from the Omarchy menu, and it'll open as soon as it's ready.

## Notion

[Notion](https://www.notion.com/) is a workspace for notes, docs, and projects. Install its desktop app with _Install > Service > Notion_ from the Omarchy menu.

## WeChat

[WeChat](https://www.wechat.com/) is the messaging app most of China runs on, for chatting, calls, and staying in touch with anyone who lives there. Install Tencent's official Linux client with _Install > Service > WeChat_ from the Omarchy menu, and it'll open as soon as it's ready. It's only available on x86 computers.

## Dropbox

[Dropbox](https://www.dropbox.com/) is a great way to sync files between machines while keeping a backup in the cloud. To set it up, select _Install > Service > Dropbox_ from the Omarchy menu. It adds a Dropbox icon to the bar: click it to log in, then use the same panel to check your storage and open recently synced files.

## Tailscale

[Tailscale](https://tailscale.com/) is a mesh VPN that makes getting access to all your computers and servers over the internet securely super simple. To set it up, select _Install > Service > Tailscale_ from the Omarchy menu.

It gets a panel in the bar, a web app for the admin console, and Taildrop for sending files between your machines — see [networking](#chapter-35-networking).

## ONCE

[ONCE](https://once.com/) is 37signals' line of software you buy once and run on your own server, like the Campfire chat system. Select _Install > Service > ONCE_ from the Omarchy menu to install it, which enables its background service and drops you into the ONCE terminal interface to take it from there.

## NordVPN

[NordVPN](https://nordvpn.com/) is a standard VPN service that lets you exit your traffic from most regions around the world. To set it up, select _Install > Service > NordVPN_ from the Omarchy menu. After the reboot it asks for, run `nordvpn login` to authenticate.

# Chapter 25: Web Apps

You can add your own web apps using _Install > Web App_ in the Omarchy menu (`Super + Space`). It'll ask you for the app name, app URL, and the icon URL, if it can't retrieve it via favicon. You can get great PNG icons for many popular web apps on [Dashboard Icons](https://dashboardicons.com).

They'll then be accessible through the app launcher (`Super + Space`), and use the beautiful frameless web-app window.

If you wish to remove a web app, just go to _Remove > Web App_ in the Omarchy menu.

It's best if you log into all your accounts using a regular browser before using the web app shortcuts. The thin wrapper frame doesn't work well with 1password, so just easier to be logged in directly first.

All the keyboard hotkeys for these web apps can be changed in `~/.config/hypr/bindings.lua`.

When you're in a web app, you can copy the current URL to the clipboard using `Shift + Alt + L`.

By default, Omarchy already ships with an assortment of default apps:

## HEY

[HEY](https://www.hey.com/) is an email and calendar service that serves as a great alternative to people tired of Gmail, Outlook, or Apple Mail. It's made by [37signals](https://37signals.com/) where Omarchy originated.

You can start HEY Email using `Super + Shift + E`, jump straight to composing a new email using `Super + Shift + Alt + E`, and start HEY Calendar using `Super + Shift + C`.

## Basecamp

[Basecamp](https://basecamp.com/) is a project management service that helps small teams move faster and make more progress. Instead of patching together a mishmash of Trello, Slack, Asana, Notion, or whatever, you can have it all in one place with Basecamp. It's made by [37signals](https://37signals.com/) where Omarchy originated.

You can start Basecamp using the application launcher (`Super + Space`)

## ChatGPT

[ChatGPT](https://chatgpt.com) is the most popular AI chat bot in the world.

You can start ChatGPT using `Super + Shift + A`.

## Grok

[Grok](https://grok.com) is xAI's chat bot.

You can start Grok using `Super + Shift + Alt + A`.

## WhatsApp

[WhatsApp](https://www.whatsapp.com/) is one of the most popular messaging services in the world, and the web version is a great option for Linux.

You can start WhatsApp using `Super + Shift + Alt + G`. It opens with Omarchy's WhatsApp Slim extension, which makes it follow your theme and collapses the chat list when the window is narrow.

## Google apps

Google Messages, Google Photos, Google Maps, and Google Contacts are all included as web apps too.

You can start Google Messages using `Super + Shift + Ctrl + G`, Google Photos using `Super + Shift + P`, and Google Maps using `Super + Shift + S`. Google Contacts is available through the app launcher (`Super + Space`).

## X

X is where news break.

You can start X using `Super + Shift + X` and go straight to writing a new post with `Super + Shift + Alt + X`.

## YouTube

[YouTube](https://youtube.com/) is the most popular video platform in the world.

You can start YouTube using `Super + Shift + Y`.

## Netflix

[Netflix](https://www.netflix.com/) is included as a web app on new installs.

You start Netflix using the application launcher (`Super + Space`).

## Zoom

[Zoom](https://zoom.us/) is the most popular video chat system used in the US. Great connections across the world. And 40-minute meetings can be held without a paying account. Omarchy wraps Zoom's web client, and zoom meeting links will open straight into it.

You start Zoom using the application launcher (`Super + Space`).

## Discord

[Discord](https://discord.com/) is where most gaming and open source communities hang out, including [Omarchy's own](https://discord.gg/tXFUdasqhY).

You start Discord using the application launcher (`Super + Space`).

## Microsoft apps

Select _Install > Service > Microsoft_ to add Outlook, Word, Excel, PowerPoint, Teams, and OneDrive as web apps. Each app has its own launcher and opens directly, using the commercial Microsoft 365 URLs and your existing browser profile. They open in the same browser app windows as Omarchy's other web apps; they do not install the separate Teams for Linux client.

Remove the bundle with _Remove > Services > Microsoft_, or remove individual apps with _Remove > Web App_. You can also install just the apps you want through _Install > Web App_.

For a government or sovereign cloud, edit the URL on the `Exec=` line in the relevant launcher under `~/.local/share/applications/`, such as `Microsoft Teams.desktop`, using the URL supplied by your organization. Write any literal `%` in that line as `%%`. Changes apply on the next launch. Running the bundle installer again replaces its launchers with the default URLs.

To keep work sign-ins separate, append a browser data directory to each launcher's `Exec=` line:

```ini
Exec=omarchy-launch-webapp "https://teams.cloud.microsoft/" --user-data-dir=/absolute/path/to/work-browser-profile
```

Replace the example directory with an absolute path of your choice and use the same path for all six launchers to share work sign-ins between them. The web apps use Omarchy's selected supported browser, falling back to Chrome when the default browser is unsupported.

# Chapter 26: Gaming

Omarchy isn't just for _pRoDUcTiVItY_, it's also for having fun, and what's more fun than gaming? Omarchy ships with a whole suite of gaming options — Steam and RetroArch for native and retro play, the Epic Games Launcher, Battle.net, Lutris, and Heroic for non-Steam stores, Moonlight for PC streaming, Xbox Cloud Gaming + NVIDIA GeForce NOW for cloud, plus the evergreen Minecraft.

Thanks to Valve's incredible work on [the proton compatibility layer](https://en.wikipedia.org/wiki/Proton_(software)), there are now tens of thousands of playable modern games on Linux. Oh, and did you know that the [Steam Deck](https://store.steampowered.com/steamdeck/) actually runs Arch!

All gaming installers live under _Install > Gaming_ in the Omarchy menu (`Super + Space`). If you ever want to undo one, use _Remove > Gaming_. Epic Games, Minecraft, NVIDIA GeForce NOW, Battle.net, Lutris, and Heroic are offered on x86 machines only.

While a game has focus, the mouse cursor gets out of the way: it hides after a couple of seconds of sitting still, and comes back when you move the mouse. Handy when you play with a controller.

## Steam

Install [Steam](https://store.steampowered.com/) by selecting _Install > Gaming > Steam_ from the Omarchy menu (`Super + Space`).

After you've installed it, you'll be able to launch Steam with `Super + Space`.

Note that Steam can take 10-20 seconds to start up, and it's not going to provide any visual feedback that it's loading.



## Epic Games

Install the [Epic Games Launcher](https://launcher.epicgames.com/) by selecting _Install > Gaming > Epic Games_ from the Omarchy menu (`Super + Space`).

### Fortnite

Fortnite runs on Omarchy in Epic's Linux beta, on Intel and AMD PCs with Secure Boot set up:

1. Set up [Secure Boot](#secure-boot).
2. Install the Epic Games Launcher, sign in, and install Fortnite.
3. Start Fortnite and follow any Easy Anti-Cheat prompts.

Tournaments aren't available in the Linux beta yet. See [Epic's Linux beta FAQ](https://onlineservices.epicgames.com/news/eac-linux-v2-brings-fortnite-to-linux-in-beta).

## RetroArch

Install [RetroArch](https://www.retroarch.com/) by selecting _Install > Gaming > RetroArch_ from the Omarchy menu (`Super + Space`). It comes with the full set of libretro cores, so all the classic systems are covered.

RetroArch is fully preconfigured with the beautiful CRT Royale shader for that perfect retro look. Its menu is a pixel-art sunset over a neon grid, drawn in the colors of your current theme, with box art next to each game once you've scanned your ROMs. Switch themes and the menu follows the next time you start RetroArch.

To get going:

1. Drop your BIOS files into `~/Games/bios` and your ROMs into `~/Games/roms`.
2. Launch RetroArch with `Super + Space` and typing `retro`.
3. Scan the `~/Games/roms` directory and you're ready to play.

You can also give a favorite game its own entry in the app launcher with _Install > Gaming > RetroArch Game Launcher_, which lets you pick a core and a ROM, and jump straight into the game from `Super + Space`.



## Xbox Cloud Gaming

Install the Xbox Cloud Gaming web app by selecting _Install > Gaming > Xbox Cloud Gaming_ from the Omarchy menu (`Super + Space`). It's "just" a web app for the service, but it's quick to start and runs great at 1080p.

Where the service is available, Fortnite streams for free with a Microsoft account, and Game Pass plans with cloud play open up the rest of the catalog.



## NVIDIA GeForce Now

Install the cloud-gaming service [NVIDIA GeForce NOW](https://www.nvidia.com/en-us/geforce-now/) by selecting _Install > Gaming > NVIDIA GeForce NOW_ from the Omarchy menu (`Super + Space`). Another great way to play titles that aren't available natively on Linux.



## Minecraft

Install Minecraft by selecting _Install > Gaming > Minecraft_ from the Omarchy menu (`Super + Space`).

Like Steam, note that it can take a while after logging in or starting up for the next screen to appear, and you're not going to get any feedback while you're waiting.



## Xbox Controllers

Xbox controllers just work. Plug one in with a USB cable, or pair it over Bluetooth (`Super + Ctrl + B`).

If a wireless controller keeps flashing after pairing, run _Install > Gaming > Xbox Controllers_ from the Omarchy menu (`Super + Space`) if it's there, then forget the controller and pair it again. Other Bluetooth devices may need pairing again too.

If you've installed another kernel or held Omarchy's kernel back from updates, _Install > Gaming > Xbox Controllers_ adds Bluetooth support for use with Secure Boot off. To switch to the signed driver, go back to just Omarchy's kernel, let it update, then run `omarchy install gaming xbox-controllers`.

## Gaming Tools

Install MangoHud, Gamescope, and GameMode in one go by selecting _Install > Gaming > Gaming Tools_ from the Omarchy menu (`Super + Space`). Use them from a game's launch options in Steam or another launcher: `MANGOHUD=1 %command%` shows an overlay with FPS and frame times, `gamemoderun %command%` gives the game CPU priority, and `gamescope -f -- %command%` runs it in its own micro-compositor. Log out and back in after installing so GameMode can apply its priority boosts.

## Moonlight (Game streaming from a PC)

Install the [Moonlight client](https://github.com/moonlight-stream/moonlight-qt) by selecting _Install > Gaming > Moonlight_ from the Omarchy menu (`Super + Space`), and you can stream games from a Windows PC running [Sunshine](https://app.lizardbyte.dev/Sunshine/).

If both machines are wired, the stream feels local. Set native resolution, 120Hz, and maximum bitrate, and you can play Windows-only games like Valorant or Call of Duty from your Omarchy desktop.

You can also turn an Omarchy machine into the host by running `omarchy install service sunshine`, which installs Sunshine and opens the Moonlight streaming ports for your LAN and Tailscale.

## Battle.net

Install [Battle.net](https://eu.shop.battle.net/en-us) by selecting _Install > Gaming > Battle.net_ from the Omarchy menu (`Super + Space`). This gives you titles like Diablo, Starcraft, and World of Warcraft as a standalone install running under GE-Proton — no Steam, Lutris, or Heroic needed.



## Lutris (Windows games)

Install [Lutris](https://lutris.net/) by selecting _Install > Gaming > Lutris_ from the Omarchy menu (`Super + Space`). Lutris is the way to play Windows games from stores like EA and Ubisoft Connect that don't have their own installer above.

Installation is a little janky and looks like nothing is happening at times — just be patient, it's working in the background.

## Heroic Launcher

Install the [Heroic Launcher](https://heroicgameslauncher.com/) by selecting _Install > Gaming > Heroic Launcher_ from the Omarchy menu (`Super + Space`). Heroic is an open-source launcher for games from GOG and Amazon Prime Gaming, and it can run your Epic Games library too.

Like Lutris, it can feel slow and janky while installing games. Give it time.

# Chapter 27: Filling out PDFs

Omarchy ships with a nice, basic PDF viewer called Document Viewer. This is the program that'll open any PDFs you just double click on.

But you can only use Document Viewer to fill out PDFs that have been setup as forms. If you need to fill out PDFs that haven't, or you need to sign a PDF, use [Signed](https://github.com/omacom/signed). Start it via the application launcher (`Super + Space`), or right-click the file, select _Open With..._, and pick Signed.

Press `T` to type text and `D` to put down today's date. Both land where your mouse pointer is. Drag anything to move it, drag its corner to make it bigger or smaller, and double-click text to change it.

To sign, you'll need a picture of your signature: a scan, or a well-lit photo of it on white paper. Open the _Signature_ menu (`Shift + S`), choose _Add signature..._, pick the picture, and give it a name. Signed removes the paper and keeps the ink. From then on, `S` puts your signature under the mouse pointer.

When you're done, use _Save signed copy..._ (`Ctrl + S`) to save the filled-out PDF beside the original, which is never changed. Press `?` inside Signed to see every shortcut.

# Chapter 28: Windows VM

Omarchy offers an easy way to run Windows through a Docker VM on x86_64 machines. You can install it using _Install > Windows_ from the Omarchy menu (`Super + Space`).

Your machine needs KVM virtualization for this, which most do — but it's sometimes switched off in the BIOS, and the installer will tell you if that's the case. You'll also want the disk space: whatever you give Windows, plus about 10GB for the image itself.

The installer asks how much RAM, how many CPU cores, and how much disk to hand over (64GB or more is the sensible floor), then for a Windows username and password. Leave those blank and you get `docker` / `admin`. The download takes a while — 10-15 minutes is normal — and you can follow the progress in the browser at `http://127.0.0.1:8006`. The browser prompts for the same username and password before opening the console.



## Using it

Once it's installed, launch _Windows_ from the app launcher. That starts the VM if it isn't already running and connects you over RDP, full screen. Give it 15-30 seconds on a cold start.

The RDP session carries sound, your microphone, and a shared clipboard, so copying text between Linux and Windows just works. The resolution follows your window, and Omarchy passes your display scaling through, so it's not a blurry mess on a HiDPI screen.

When you close the RDP window, the VM shuts down automatically. If you'd rather leave it running — say you've got something working away in there — launch it with `omarchy windows vm launch --keep-alive` instead.

The rest of the controls are on the same command:

```bash
omarchy windows vm status    # is it running?
omarchy windows vm stop      # shut it down
omarchy windows vm launch    # start and connect
```

## Sharing files

The directory `~/Windows` in your home directory is automatically shared with the VM. Put files there if you want them accessible to Windows. The VM has no access to any other part of your file system, so you're safe from anything nasty on the Windows side. Its own virtual disk is available at `~/.windows`.

Those familiar home paths stay on their own filesystems. They can also be symlinks to directories you own, which is useful when the virtual disk lives on a larger drive. The installer measures free space on the filesystem that actually contains `~/.windows`, not necessarily the filesystem containing your home directory.

Keep the disk and shared paths as separate, non-overlapping directories. Removal deliberately empties the disk directory but preserves the shared directory. Immediately before deletion, Omarchy performs a bounded containment check and refuses to remove anything if that check times out or cannot prove the two trees are separate.

Before the VM starts, Omarchy opens and pins those two directories, then bind-mounts the exact directory inodes onto private per-user anchors below `/var/lib/omarchy/windows/mounts`. Docker only sees those root-protected anchors. This preserves custom disk locations while preventing another process running as you from swapping a checked path before the privileged container consumes it. Existing disk and shared directories are tightened to mode `0700` during migration so other local accounts cannot browse their contents.

The VM's ports are bound to localhost only, so nothing on your network can reach the Windows machine. The web console also requires the configured Windows username and password, preventing another local account from driving the VM through port 8006.

## Limits and licensing

There's no GPU passthrough with this setup, so it's not suitable for gaming or video editing. It's a great way to run Microsoft Office or whatever else you absolutely must have.

The version installed is Windows 11 Pro, unactivated. You'll need your own license key to use the gated features.

If this computer shipped with Windows, the OEM key is still in firmware even after installing Omarchy. Print it with `omarchy windows key`. That key is bound to this machine — it will activate Windows reinstalled on this hardware, but it usually will not activate the VM.

You can change the resource allocation later by running `omarchy windows vm install` in a terminal, which rewrites the VM's configuration from your answers. The compose file itself now lives at `/var/lib/omarchy/windows/docker-compose.yml` and is owned by root — that is deliberate, so a process running as you cannot rewrite it and have the privileged bring-up mount your whole disk into the container. If you need to hand-edit it (for example to mount a USB device), edit it with `sudo` and see all the options on [the Dockur Windows project](https://github.com/dockur/windows).

To get rid of the whole thing, use _Remove > Windows_ from the Omarchy menu. That deletes the VM's disk in `~/.windows` and everything installed inside Windows, so copy anything you need out of the VM first. Your shared `~/Windows` folder is left alone.

# Chapter 29: Other Packages

Arch has an amazing wealth of packages available for almost any type of software between the official repository and the Arch User Repository (AUR).

It couldn't be easier to use either. You install a new Arch package by going to _Install > Package_ in the Omarchy menu (`Super + Space`) and typing the package you want. It'll automatically fuzzy filter the list of all packages. (You can also do it manually using `omarchy pkg add [package]` in the terminal).

You can do the same with AUR, just use _Install > AUR_. Just remember that the AUR isn't vetted by the Arch team. It's like RubyGems or npm. Anyone can upload.

If you want to remove a package, you can use _Remove > Package_ from the Omarchy menu. It'll remove package, config files, and dependencies. (You can also do it manually using `omarchy pkg drop [package]`).

# Chapter 30: Updates

Omarchy and your packages are kept up to date via _Update > Omarchy_ in the Omarchy menu (`Super + Space`).

Omarchy itself is installed as regular pacman packages from the [Omarchy Package Repository](https://github.com/omacom-io/omarchy-pkgs), so an update installs [the latest Omarchy release](https://github.com/omacom/omarchy/releases), runs any pending migrations to get your system in sync with the latest, and updates all system packages from the [Omarchy Arch Mirror](https://github.com/omacom-io/omarchy-mirror) and [AUR](https://aur.archlinux.org/) (if you have installed any AUR packages).

When new releases are made, a circle arrow icon will appear to the right of your clock. Click it and the update process will start.



### Four channels

Omarchy is updated along four channels: stable, RC, edge, and dev. New installations start on the stable channel (edge on Apple Silicon, where you can pick stable under _Update > Channel_), which tracks the [official releases](https://github.com/omacom/omarchy/releases/), as well as the [stable Omarchy Arch mirror](https://github.com/omacom-io/omarchy-mirror) that's running one month behind the latest, so we can catch any new incompatibilities that require config changes before they cause problems for people.

But if you'd like to help spot those potential issues, you can run on the edge channel. That'll keep your Omarchy packages tracking the latest development builds, and lets you update to the latest Arch packages as soon as they're available. You should only do this if you're experienced with Linux, and know how to recover a system that has problems.

Before any new major release, we'll be doing final validation using the RC channel. If you're interested in helping with final polishing, come hang out in #omarchy-release-candidates on the Discord.

Finally, there's the dev channel, which links Omarchy directly to a git checkout of the source code in `~/omarchy`, combined with the edge packages. You should only use this channel if you're an experienced Linux user, working directly on Omarchy, and willing to tolerate breakage.

You can switch between channels using _Update > Channel_ from the Omarchy menu (or `omarchy channel set <stable|rc|edge|dev>` in the terminal, with `omarchy channel current` to see where you are).

### Switching kernels

Omarchy boots its own `linux-omarchy` kernel, but you can keep others installed next to it, like the stock Arch `linux` kernel or an experimental build you're testing. When there's more than one, _Update > Kernel_ in the Omarchy menu lists them with a check next to the one that boots by default. Pick another, enter your password once, and it'll boot after the next restart. The other kernels stay in the boot menu, so you can still pick one by hand if the new default gives you trouble. In the terminal, it's `omarchy kernel` to see the current default, `omarchy kernel list` for what's installed, and `omarchy kernel set <kernel>` to switch.

### Firmware updates

Your packages aren't the only thing that goes stale. Many laptops and peripherals ship BIOS, SSD, and dock firmware through the Linux Vendor Firmware Service, and _Update > Firmware_ in the Omarchy menu will fetch and install whatever your hardware has waiting. It installs `fwupd` the first time you run it. Plenty of firmware can only be written during a reboot, so don't be surprised to be asked for one.

When you need to change a setting in the BIOS itself, hold `Alt` in the system menu (`Super + Escape`) and _Reboot_ turns into _Reboot to BIOS_, which restarts straight into the firmware setup without having to catch the right key at boot. From the terminal, it's `omarchy system firmware`.

### Warning about direct pacman/yay updates

If you're already familiar with Arch, you might be tempted to just run `pacman -Syu` or `yay -Syu` yourself, but if you do that, you'll miss the snapshot, migrations, and configuration updates that Omarchy runs together with new packages. That's why Omarchy will actually stop a direct system upgrade and point you to `omarchy update` instead. (If you really know what you're doing, the guard will tell you how to bypass it for a single transaction.)

### Rolling back bad updates

If you ever have a problem after doing an update, you can rollback your system to the snapshot taken before the update. On new installs, pick _System > Snapshots_ in the Omarchy menu, or hold `Space` while the machine starts, and choose the snapshot from before the update. On older installs that boot with Limine, press any key as Limine starts and pick the snapshot there. See [system snapshots](#chapter-47-system-snapshots) for making a snapshot your system again.



If somehow your configuration files have been corrupted, you can also perform an Omarchy reinstall using `omarchy reinstall` in the terminal. This will reinstall all the default Omarchy packages, put you on stable (edge on Apple Silicon) and downgrade any packages that are too new, and reset all the configuration files. Note that all your user config changes to the Omarchy defaults will be overwritten doing this!

# Chapter 31: Dotfiles

Omarchy is primarily configured through the so-called dotfiles that live in `~/.config`. Those are considered your files for your changes. The files that live in `/usr/share/omarchy` belong to Omarchy itself, and you shouldn't be messing with those. If you need to change anything in `/usr/share/omarchy`, you should be overwriting the value in `~/.config` instead.

The key configs can be edited straight from the Omarchy menu (`Super + Space`), like _Setup > Keyboard > Keybindings_, _Setup > Input_, and _Setup > Config > [file]_. When you do it this way, any process that needs restarting after config edits automatically will be after you close the editor (Plain on new installs, Neovim on machines installed before 4.6; change it via _Setup > Defaults > Editor_).

Here's a list of the key files in `~/.config` and what they control:

| File                  | Purpose              |
| ----------------------- | --------------------- |
| `~/.config/hypr/hyprland.lua` | The main Hyprland config. Loads the Omarchy defaults plus your override files below. [Learn more about Hyprland configs](https://wiki.hypr.land/Configuring/).  |
| `~/.config/hypr/bindings.lua` | Your own keybindings and overrides of the defaults. |
| `~/.config/hypr/monitors.lua` | Monitor settings the monitor panel doesn't cover, like rotation, extra modes, or keeping a monitor off. |
| `~/.config/hypr/input.lua` | Controls your keyboard layout, mouse, and trackpad settings. |
| `~/.config/hypr/looknfeel.lua` | Controls gaps, borders, animations, and the rest of the look. |
| `~/.config/hypr/autostart.lua` | Controls extra processes started with the session. |
| `~/.config/omarchy/shell.json` | Controls the Omarchy shell: bar position, layout, and widgets, plus screensaver, lock, and idle timings. |
| `~/.config/foot/foot.ini` | Controls your terminal (foot is the default). |
| `~/.XCompose` | Defines your quick-access emoji and name/email autocomplete. Make sure to run `omarchy-restart-xcompose` after making changes. |

If you end up making a lot of changes to tweak your own setup, it's a good idea to backup all these dotfiles. [Stow is a great way to do that](https://www.youtube.com/watch?v=NoFiYOqnC4o).

### Starting your own apps with the session

If you want something to run every time you log in — a sync daemon, a chat app, your own script — put it in `~/.config/hypr/autostart.lua`:

```lua
o.launch_on_start("my-service")
```

That starts the command as part of the session, so it's properly cleaned up when you log out again.

### Running scripts on system events

Omarchy fires hooks at a handful of moments, and you can hang your own scripts off them. They live in `~/.config/omarchy/hooks/<event>.d/`, one directory per event, and every file in there that doesn't end in `.sample` runs with bash when the event happens:

| Event | When it runs |
| ----- | ------------ |
| `post-boot` | Right after the desktop has started |
| `post-update` | Near the end of `omarchy update`, after packages, migrations, and service restarts, before mise tools are updated |
| `pre-refresh-pacman` | After `omarchy refresh pacman` re-syncs the package config, before it updates packages; a channel switch runs it during that same refresh step |
| `theme-set` | After a theme change (theme name in `$1`) |
| `font-set` | After a font change (font name in `$1`) |
| `battery-low` | When the battery gets low (percentage in `$1`) |

The `pre-refresh-pacman` hook is where custom repositories or `IgnorePkg` lines belong, since it runs before the package transaction. Both run as your user. `post-update` runs while `omarchy update`'s sudo authorization is still fresh, so a hook that uses `sudo` won't ask for your password again; `pre-refresh-pacman` runs right after `omarchy refresh pacman` has used sudo itself.

Each of those directories already holds a `.sample` file showing the shape of a hook — drop the `.sample` from the name to put it to work. To install a script you've written elsewhere, use `omarchy hook install post-boot ~/my-hook`, which copies it in and makes it executable.

### Adding your own menu entries

The Omarchy menu (`Super + Space`) can be extended with your own rows by editing `~/.config/omarchy/extensions/omarchy-menu.jsonc`. Entries are keyed by a dotted id, and the id is what places them in the tree, so `personal` shows up on the root menu and `personal.notes` shows up inside it:

```jsonc
"personal": {"icon":"","label":"Personal"},
"personal.notes": {"icon":"󰎞","label":"Notes","action":"omarchy-launch-editor ~/notes"},
```

Reuse an existing id and you override that row instead of adding a new one. The file ships with all the available fields documented as comments.

### Adding your own shell exports, functions, and aliases

Omarchy ships with a bunch of ergonomic aliases and helpful functions, but it's very common to want to add your own. You should add both aliases, functions, and exports in `~/.bashrc`. This file will not be overwritten on updates. If you want to change any of the Omarchy defaults, you can also safely add them here.

### Setting environment variables for the desktop

Desktop session exports belong in `~/.config/uwsm/env.d/`. These files run before your desktop starts, so a shell error can send you back to the login screen. Keep a working terminal open while editing them. To disable an override, move it out of `env.d`. See [login recovery](#my-password-is-accepted-but-i-return-to-the-login-screen) if a change prevents login.

### Changing internal Omarchy files

Look, this is your computer. You can do whatever you want with it, but I would advise against making changes to the files in `/usr/share/omarchy` directly. They belong to the Omarchy pacman package, so your changes will simply be overwritten on the next update. You're better off just overwriting any default values you don't like in the `~/.config/*` folder instead.

You can change just about everything that way, like the default keybindings. Just edit `~/.config/hypr/bindings.lua` to, say, replace [Obsidian](https://obsidian.md/) with [Joplin](https://joplinapp.org/) (install with `omarchy-pkg-add joplin-bin`):

```lua
o.rebind("SUPER + SHIFT + O", "Joplin", "joplin-desktop")
```

`o.rebind` removes the existing binding before adding its replacement. It takes the same arguments as `o.bind`, including launch helpers and binding options. Use `o.bind` to add a binding, or `hl.unbind` to remove one without replacing it.

If you insist on hacking on the internal Omarchy files, switch to the dev channel via _Update > Channel > Dev_. That links Omarchy to a git checkout of the source code in `~/omarchy`, which you're free to change to your heart's content. Ain't nobody here to tell you what to do!

### Resetting any changes

If you end up making a mess of the configurations, you can always revert them to the defaults via _Update > Config_ in the Omarchy menu. Or by running `omarchy reinstall configs` to reset everything.

# Chapter 32: Shell Plugins

The Omarchy desktop runs as a single long-lived Quickshell process called `omarchy-shell`, and almost everything you see on screen is a plugin inside it. The bar is a plugin. So are the panels that drop down from it, the fullscreen overlays like the emoji picker and the clipboard manager, the Omarchy menu itself, the lock screen, the polkit dialog, and the headless services that watch your battery and warm your screen up at night.

That's not just an implementation detail. It means you can turn pieces of the desktop off, swap them out, or write your own without touching a line of Omarchy's source.

The first-party plugins ship with Omarchy and live in `$OMARCHY_PATH/shell/plugins/`. Anything you add yourself — your own experiments, or something you found on GitHub — lives in `~/.config/omarchy/plugins/`. Both are discovered the same way at startup, but built-ins receive trusted shell interfaces while third-party plugins receive a limited interface scoped to their own service and lifecycle. Clones of built-ins keep only the source-specific configuration and UI calls needed for the original behavior.

## Seeing what you have

```
omarchy plugin list
```

That prints every discovered plugin with its id, whether it's enabled, whether it's first-party or third-party, its kinds, and its display name. Add `--json` if you're feeding it to something else.

Plugin ids are namespaced. The built-ins all start with `omarchy.` — `omarchy.clock`, `omarchy.network`, `omarchy.notifications` — and that namespace is reserved, so a third-party plugin can never claim it.

## Turning them on and off

```
omarchy plugin enable omarchy.tailscale
omarchy plugin disable omarchy.weather
```

Or use the menu: _Setup > Plugins_ has Enable, Disable, Add, Clone, and Remove, each with a picker that only offers the plugins that make sense for that action.

Enabled state is stored in `~/.config/omarchy/shell.json`, and the rule differs slightly for the two kinds of plugin. A third-party plugin is enabled exactly when its id appears somewhere in that file — as a bar layout entry, as an entry in `plugins[]`, or as `bar.id`. First-party plugins that aren't bar widgets are the other way around: they're on by default and only turn off by being listed in `disabledPlugins[]`.

A full bar plugin has no off state at all. There's always exactly one bar, so you replace it by enabling another one. Bar widget placement is covered in [the top bar](#chapter-5-the-top-bar).

## Adding a plugin from git

A third-party plugin is just a git repo with a `manifest.json` at its root.

```
omarchy plugin add https://github.com/acme/omarchy-weather.git --enable
```

Before it does anything, it tells you plainly that plugins run as arbitrary, unsandboxed code inside your long-lived shell process, shows you the URL, and asks you to confirm. Take that seriously. The third-party plugin interface does not directly expose authentication services, and a replacement bar receives only limited capabilities for configured non-authentication UI. Visual plugins still share the shell's QML scene and can walk ordinary parent objects, while all plugin code runs with everything your user account can reach. Authentication state is protected separately by keeping those services outside the reachable host object graph. Only add repos you're willing to run, and read them before you enable them.

A replacement bar can render installed widgets, but service-backed third-party widgets may have reduced functionality there because the bar is not allowed to request another plugin's live service object. Switch back to the built-in `omarchy.bar` if such a widget needs its companion service.

Then it clones the repo into a staging directory, validates the manifest, refuses the install if another plugin already claims that id, and moves it into `~/.config/omarchy/plugins/<id>/`. Without `--enable` it asks whether you want it on now, and you can say no and go read the code first. It never runs anything from the plugin, never executes an install hook, and never asks for sudo — it clones files, checks the manifest, and flips a bit over IPC.

Updating is a fast-forward pull of that same checkout:

```
omarchy plugin update acme.weather
omarchy plugin update
```

With no id it updates every git-managed plugin you have. It shows you the diff before applying it, refuses to update if you've got local changes it can't fast-forward past, and rolls back if the new revision fails validation.

```
omarchy plugin remove acme.weather
```

Removal disables the plugin first, then deletes it if it's a git checkout (the repo is still upstream) or unlinks it if it's a symlink. A hand-made plugin folder with no git repo gets moved to a timestamped backup inside the plugins directory instead of being deleted outright.

## Cloning a built-in to modify it

This is my favorite part. If you want to change how a built-in widget behaves, don't edit the files under `$OMARCHY_PATH` — those belong to the package and the next update will overwrite them. Clone it instead:

```
omarchy plugin clone omarchy.clock
```

That copies the whole plugin into `~/.config/omarchy/plugins/dhh.clock` (your username, not mine), renames it to "My Clock", enables it, and switches the shell over from the built-in to your copy — keeping an existing bar widget's position and settings. Add `--edit` to open the new directory in your `$EDITOR` right away, which is what the menu's _Setup > Plugins > Clone Plugin_ does for you.

The username prefix keeps your clone's id yours, so sharing it doesn't collide with anyone else's. Calls made to the original built-in id get routed to your clone, so nothing that referred to `omarchy.clock` needs updating. And if you make a mess of it, `omarchy plugin remove dhh.clock` puts the built-in back.

Saving a file anywhere under `~/.config/omarchy/plugins/` reloads the plugin code automatically, so you can leave the editor open and watch your changes land.

## Writing your own

A plugin is a directory with a `manifest.json` and some QML. The manifest declares `schemaVersion: 1`, an `id`, `name`, `version`, one or more `kinds`, and an `entryPoints` object pointing at the QML file for each kind:

| Kind | What it is |
|------|------------|
| `bar-widget` | A component the active bar can drop into a section |
| `panel` | A persistent or summoned floating window |
| `overlay` | A fullscreen overlay |
| `menu` | A summoned menu surface |
| `service` | A headless singleton with no UI |
| `bar` | A full bar that replaces the built-in one |

A plugin can declare several kinds at once — the media plugin is both a `service` and a `bar-widget`. Bar widgets get an extra `barWidget` block with a display name, a category, an optional `defaultSection`, and `allowMultiple`, which says whether it makes sense to have more than one on the bar. Most widgets set it to `false`; spacers and indicators set it to `true`.

Before you publish anything, check it:

```
omarchy plugin validate ./my-plugin
```

That runs the same checks the shell does at load time: the schema version, the required fields, an id that isn't reserved, entry points that are safe relative paths and actually exist, an entry point for every kind you claimed, and no symlinks anywhere inside the folder.

For plugin development, see the [shell reference](https://github.com/omacom/omarchy/blob/quattro/docs/omarchy-shell.md) and [first-party plugin catalog](https://github.com/omacom/omarchy/blob/quattro/shell/plugins/README.md).

## Sharing yours with the world

Once you've made something you like, put it in a public git repo. That's the whole distribution mechanism — anyone can then run `omarchy plugin add` against your URL and have it running in seconds.

To help people actually find it, list it at [plugins.omarchy.org](https://plugins.omarchy.org). That's the marketplace for Omarchy shell plugins, and it's the first place to look when you're wondering whether someone has already built the widget you're about to write. Browse it before you start!

# Chapter 33: Monitors

Omarchy is at its best on a 2x-capable retina-class display. This is what you need to get those nice, crisp programmer fonts. It's what almost all new premium laptops with high-resolution screens are optimized for. It's what you'd want to run on a 27" 5K [Apple Studio Display](https://www.apple.com/studio-display/)/[ProArt PA27JCV](https://www.asus.com/us/displays-desktops/monitors/proart/proart-display-5k-pa27jcv/)/[Samsung S9](https://www.samsung.com/us/computing/monitors/5k/27-viewfinity-s9-5k-monitor-with-thunderbolt-4-matte-display-and-smart-features-ls27c900panxza/)/[Kuycon G27P](https://kuycon.us/monitors/G27P/) or 32" 6K [Apple XDR](https://www.apple.com/pro-display-xdr/)/[ProArt PA32QCV](https://www.asus.com/displays-desktops/monitors/proart/proart-display-6k-pa32qcv/)/[Kuycon G32P](https://kuycon.us/monitors/G32P/).

Omarchy lets Hyprland pick a scale for each monitor, so a lower-density display isn't forced to 2x. If the pick isn't to your taste, say on a 27" or 32" 4K, choose a fractional scale from the display panel in the top bar (`Super + Ctrl + D`), or set the default for every monitor by opening `~/.config/hypr/monitors.lua` and switching to the recommendation for that combo:

```lua
hl.monitor({ output = "", mode = "preferred", position = "auto", scale = 1.6 })
```

GTK and X11 apps are the exception: they start out drawn for a 2x display until you choose a scale in the display panel. If you're using a 1080p or 1440p display and they come out oversized, pick 1x in the panel, or set it yourself:

```lua
hl.monitor({ output = "", mode = "preferred", position = "auto", scale = 1 })
hl.env("GDK_SCALE", "1")
```

Changes to `GDK_SCALE` apply to applications started after the change (and GTK only honors whole numbers, so keep it at the nearest integer of your monitor scale). So make sure you quit the windows that you have that are oversized after the change (or close all windows with `Ctrl + Alt + Del`!).

You can also quickly step through the major monitor scaling ratios (1x, 1.25x, 1.6x, 2x, 3x, 4x) using `Super + /` to go higher and `Super + Alt + /` to go lower, or pick one from the display panel in the top bar. These change only the monitor you're focused on, so a laptop screen and an external display can each have their own scale. The panel also sets each monitor's brightness, resolution, refresh rate and rotation, and has the text size slider described below. Your choices are saved for that physical monitor in `~/.local/state/omarchy/monitors/settings`, so they persist past reboot and follow the monitor to whichever port or dock it's plugged into next. They take precedence over any rule for the same monitor in `~/.config/hypr/monitors.lua`, which Omarchy never edits. If you'd rather set your monitors entirely in that file, add `omarchy_monitor_panel_settings = false` to it, and the panel's changes will last only until Hyprland reloads. Since `GDK_SCALE` is one value for all screens, a chosen scale sets it from the monitor with the lowest scale, so X11 apps come out a little small on the denser screen rather than oversized on the other.

### Making text bigger or smaller

Monitor scaling changes the size of everything. If all you want is bigger or smaller _text_, there's a single knob for that:

```
omarchy display text size 14
```

That takes a pixel size between 9 and 20, and moves the Omarchy shell, GTK applications, and your terminal together, so the whole desktop stays in proportion. Run it without an argument to see where you're at, and `omarchy display text size reset` to go back to the default. Foot is the one straggler: it has no way to reload its config, so running terminals keep their old size until you open a new one.

### Extending and mirroring laptop displays

When you connect an external screen to your laptop, the display is automatically extended. But you can change that to mirroring instead with _Extend_ | _Mirror_ in the display panel in the top bar, _Trigger > Hardware_ in the Omarchy menu, or `Super + Ctrl + Alt + Delete`. This is especially helpful if that external screen is a projector, and you want to show something while working.

When you're extending, closing the lid on the laptop will automatically turn off the internal screen. Opening the lid will turn it back on. You can also control this manually using _Trigger > Hardware_ in the Omarchy menu or `Super + Ctrl + Delete`.

While the laptop is plugged in, closing the lid never puts it to sleep, so a docked laptop stays awake even if the external screen briefly disconnects. With no external screen attached, closing the lid on power just locks it. On battery, closing the lid suspends as usual.

### Arranging multiple screens

Hyprland works great with multiple screens. The display panel in the top bar draws them where they sit: drag one against the side of another to move it there, and the arrangement is saved with each monitor's other settings. For anything the panel doesn't cover, read more about how to lay them out in [the Hyprland monitor documentation](https://wiki.hypr.land/Configuring/Basics/Monitors/). In Omarchy, these go in `~/.config/hypr/monitors.lua` as `hl.monitor` entries — the file ships with commented examples for keeping a monitor off, modes the panel doesn't offer, 10-bit color, and variable refresh rate.

Every monitor has workspaces 1 through 10 of its own, so `Super + 1` always means the first workspace of the monitor you're on. Behind the scenes, Hyprland still numbers workspaces across all monitors: your laptop screen (or first monitor) gets 1–10, the next monitor 11–20, and so on, and each monitor keeps its block every time you plug it in. Use those numbers if you write [workspace rules](https://wiki.hypr.land/Configuring/Basics/Workspace-Rules/) or window rules for a specific monitor, so workspace 12 is the second workspace of your second monitor. `~/.local/state/omarchy/monitors/workspaces` lists which block each monitor has.

The arrow keys work across monitors that share an edge in your layout. Screens that only touch at a corner, or that have a gap between them, aren't neighbors, so use `Ctrl + Alt + Tab` to get between them.

| Hotkey | Across monitors |
| --- | --- |
| `Super + Arrow` | Moves focus to the monitor on that side once there's no window left in that direction |
| `Super + Shift + Arrow` | Swaps with a window on the monitor on that side |
| `Super + Alt + Arrow` | Moves the window into a group on the monitor on that side |
| `Super + Shift + Ctrl + Arrow` | Moves the window to the monitor on that side, onto the workspace it's showing |
| `Super + Shift + Alt + Arrow` | Moves the workspace to the monitor on that side, keeping its number if it's free |
| `Ctrl + Alt + Tab` / `Ctrl + Alt + Shift + Tab` | Moves focus to the next or previous monitor, whatever the layout |
| `Super + 1-0`, `Super + Tab`, `Super + Scroll Wheel` | Stay on the monitor you're on |

You can also checkout [Hyprmon](https://github.com/erans/hyprmon/), if you'd like a TUI to help you with the positioning of multiple screens.

### Controlling brightness

Monitor brightness is controlled by the dedicated function keys for brightness up/down. If you hold down shift while pressing these, you'll go to maximum or minimum brightness. The keys control the display you're focused on, so external monitors that speak DDC/CI are adjusted the same way as the laptop screen.

### Apple Displays

If you're using an Apple display, the regular keyboard brightness keys will also automatically work, if you're focused on the Apple display. This is done through the `asdcontrol` command.

Note that if you're using an Apple 6K XDR display, you may see a phantom screen in your `hyprctl monitors` listing. You can turn this off with something like `hl.monitor({ output = "DP-2", disabled = true })` in `~/.config/hypr/monitors.lua`.

On Intel machines, you should be connecting to Apple displays using a regular Thunderbolt cable. On other machines without Thunderbolt, you'll typically have to use a [DP + USB-A -> USB-C cable](https://www.amazon.com/dp/B0BNX7MS6N) to make it work.

# Chapter 34: Keyboard, Mouse, Trackpad

Hyprland lets you configure all your inputs in great detail. You can change the keyboard repeat to be supersonically fast or make the trackpad use natural scrolling. You change all of it in `~/.config/hypr/input.lua`, which you can also reach via _Setup > Input_ in the Omarchy menu (`Super + Space`). Anything you set there replaces Omarchy's defaults.

Here's an example:

```lua
hl.config({
  input = {
    -- Use multiple keyboard layouts and switch between them with Left Alt + Right Alt
    kb_layout = "us,dk",
    kb_options = "omarchy:shift_caps_compose,grp:alts_toggle",

    -- Change speed of keyboard repeat
    repeat_rate = 40,
    repeat_delay = 600,

    -- Increase sensitivity for mouse/trackpad (default: 0)
    sensitivity = 0.35,

    touchpad = {
      -- Use natural (inverse) scrolling
      natural_scroll = true,

      -- Use two-finger clicks for right-click instead of lower-right corner
      clickfinger_behavior = true,

      -- Control the speed of your scrolling
      scroll_factor = 0.3,
    },
  },
})

-- Scroll faster in the terminal
o.window("(Alacritty|kitty|foot)", { scroll_touchpad = 1.5 })
```

You can [see all the input options](https://wiki.hypr.land/Configuring/Basics/Variables/#input) on the Hyprland wiki for inputs.

CapsLock works as a normal Caps Lock, and `Shift + CapsLock` is the compose key for [quick emojis](#quick-emojis) and [other completions](#quick-completions). If you'd rather have the compose key elsewhere, replace `omarchy:shift_caps_compose` in `kb_options`. For example, this moves the compose key to Right Alt:

```lua
hl.config({
  input = {
    kb_options = "compose:ralt",
  },
})
```

### Function keys

The top row of a laptop keyboard sends the media keys (volume, brightness and so on) by default, and holding `Fn` gives F1-F12; `Fn + Esc` locks it the other way round until you press it again. Most keyboards remember that lock themselves. ASUS laptops and Apple-style keyboards leave it to Linux, which starts them on the media keys at every boot. To have them start on F1-F12 instead, run `omarchy device keyboard toprow fnkeys` (and `omarchy device keyboard toprow mediakeys` to go back); on some laptops it takes effect after a reboot. Apple Silicon Macs keep their own setting.

### Trackpad gestures

Swipe on the trackpad to move around the desktop:

| Gesture | Action |
| --- | --- |
| Three fingers left / right | Previous / next workspace, including empty ones |
| Three fingers up | Toggle the AI console |
| Three fingers down | Open the Omarchy menu |
| Four fingers left / right | Move the active window to the previous / next workspace |
| Four fingers down | Toggle fullscreen |

To change one, unset it in `~/.config/hypr/input.lua` before adding your own [touchpad gesture](https://wiki.hypr.land/Configuring/Advanced-and-Cool/Gestures/), since Hyprland won't take two gestures on the same fingers and direction:

```lua
hl.gesture({ fingers = 3, direction = "up", action = "unset" })
hl.gesture({ fingers = 3, direction = "up", action = "fullscreen" })
```

To turn all of Omarchy's gestures off, set `omarchy_default_gestures = false` near the top of `~/.config/hypr/hyprland.lua`, before Omarchy's defaults load.

On Dell XPS laptops with a haptic touchpad, you can also set the click strength to low, mid, or high under _Trigger > Hardware > Touchpad Haptics_.

### Typing in Chinese, Japanese, and other languages

Select Japanese, Korean, Chinese (Simplified, Pinyin), Taiwan (Zhuyin), or Hong Kong (Cangjie) when the installer asks for your keyboard. Omarchy configures the keyboard and matching input engine automatically, including during offline first-boot setup. Japanese uses Mozc, Korean uses standard two-set Hangul, Simplified Chinese uses Pinyin, Taiwan uses Chewing's standard Zhuyin arrangement, and Hong Kong uses Cangjie with Hong Kong character forms. Japanese (US keyboard) provides Mozc with a US keyboard layout. Hangul, Zhuyin, and Cangjie keys stay in their standard positions even when you type Latin letters with Dvorak, Colemak, or AZERTY. If you added Hangul or Chewing before this, deselect and reselect it under _Setup > Keyboard > Input Methods_ to move its keys there; Omarchy leaves an engine you already type with alone.

Typing starts in Latin mode. Press `Super + I` to cycle through configured input methods, and `Super + Shift + I` to cycle back. Tap `Shift` on its own to step out of an input method like Pinyin into Latin letters, and tap it again to go back, the way Sogou, Microsoft Pinyin, and macOS work; `Shift` plus a letter still types a capital. On Japanese keyboards, 全角/半角 toggles input, 変換 turns it on, and 無変換 turns it off. With Korean, 한/영 switches Hangul and 한자 converts to Hanja, whether your keyboard has dedicated keys or sends Right Alt and Right Ctrl for them, as many laptops do, so Right Alt and Right Ctrl are not plain modifiers there; dictation toggles with Alt + Space instead. `Ctrl + Space` stays available for Tmux and Herdr; `Shift + CapsLock` stays the compose key.

The keyboard indicator appears on the right of the bar when you have multiple keyboard layouts or input methods. Click it to switch input languages; Japanese displays あ for hiragana. For Japanese character choices, switch to Japanese, type a word such as `nihongo`, then press Space twice. Press Enter to accept your choice. If you also have multiple keyboard layouts, right-click the indicator to cycle those.

Use _Setup > Keyboard > Keyboard Inputs_ to select layouts such as English and French, from the same choices offered during installation. Use _Setup > Keyboard > Input Methods_ to select which composition engines are active. Both pickers open inside the Omarchy menu with your current selections checked. Click or press Enter to toggle a choice; each change applies immediately. Deselecting an input method removes it from the cycle without uninstalling it; the keyboard remains available.

Run `omarchy setup keyboard` or `omarchy setup input` to open the same pickers. To append one language from the command line, use `omarchy setup input mozc`, `hangul`, `pinyin`, `chewing`, or `cangjie5`. Quick, Boshiamy, and Array come in the same package as Cangjie and appear in the Input Methods picker. Your custom switching keys are preserved. For alternative engine layouts or keys, install `fcitx5-configtool` with `omarchy pkg add fcitx5-configtool` and launch it from a terminal. Selecting an input language does not change the desktop language. Choosing Japanese, Korean, or Chinese under _Setup > Region > Language_ adds its input method when you have none yet.

Use `Super + I` to cycle through input methods or keyboard layouts, and `Super + Shift + I` to go back the other way, so with three configured you can move between two neighbours. The input indicator appears on the right of the bar only when more than one input method or layout is configured. This desktop binding works alongside your existing Fcitx switching keys; you can override it in `~/.config/hypr/bindings.lua`. Input engines and the compose sequences use the [Fcitx5](https://fcitx-im.org/) service already running in every session.

### Use ALT as SUPER

On some keyboards, it's not convenient to use the primary meta key (Windows/cmd key) as SUPER. You can change this to be ALT instead using this change:

```lua
hl.config({
  input = {
    kb_options = "omarchy:shift_caps_compose,altwin:swap_alt_win",
  },
})
```

# Chapter 35: Networking

Networking in Omarchy is handled by NetworkManager, and you drive it from the network icon in the [top bar](#chapter-5-the-top-bar) or with `Super + Ctrl + N`.

That panel scans for Wi-Fi networks, shows signal strength, and connects. Ethernet needs nothing at all — plug it in and it works. If you'd rather stay in the terminal, `nmtui` gives you the same controls, and there's an `omarchy network` command group too.

## Sharing your Wi-Fi

Rather than reading a long password out loud, run _Setup > Network > QR Code_ while you're on Wi-Fi. That puts a QR code on screen that any phone camera can scan to join. It's one of those things you'll use more than you'd expect once you know it's there.

If you actually need the password itself, `omarchy network password <interface>` prints it.

## DNS

Omarchy uses whatever DNS your network hands out over DHCP. You can override that for the whole machine under _Setup > Network > DNS_, where Cloudflare and Google are one click away. Pick _Custom_ to type in your own servers.

From the terminal, `omarchy dns` prints the current provider and `omarchy dns Cloudflare` sets one.

## Pinning the Wi-Fi band

If your router puts 2.4GHz, 5GHz, and 6GHz on the same network name, your laptop will sometimes cling to the slow one. `omarchy network band` shows which band you're on, and `omarchy network band 5` pins it. Use `auto` to let it choose again.

This pins the band rather than a specific access point, so you keep roaming between APs normally.

## How fast is it?

_Trigger > Speed Test > Network Speed Test_ measures your actual up and down speed with a pair of dials. From the terminal it's `omarchy network speedtest down` or `up`. It measures against Omarchy's own service and counts only its test transfers. Other downloads can compete for bandwidth, but they aren't added to the speed-test result. (There's a disk speed test sitting next to it in that menu, if you're benchmarking the other bottleneck.)

## The firewall

The firewall is on by default and blocks all incoming traffic, with one exception: port 53317, so [LocalSend](#chapter-22-guis) works out of the box.

SSH is off until you turn it on with _Setup > Security > SSHD_, which starts the daemon, opens port 22 rate-limited against brute force, and authorizes a key. Docker is locked down too, so containers can't accidentally expose themselves to the world. See [security](#chapter-48-security) for the whole story.

## Tailscale

[Tailscale](https://tailscale.com/) is a mesh VPN that makes reaching all your computers and servers over the internet simple and secure. Install it with _Install > Service > Tailscale_.

That gives you a Tailscale panel in the bar, which connects and disconnects the tailnet, switches accounts, and picks an exit node — your own machines and Mullvad regions both show up in the list. It also browses your machines, and that's where Taildrop lives: select a machine and press `s` to send it files, or `c`, `n`, and `d` to copy its IP, name, or full DNS name. The terminal equivalent is `omarchy tailscale send <machine> [file...]`, and files sent to you land in `~/Downloads` automatically. The notification announcing an arrival waits until you click it open or dismiss it, so a file that turns up while you're away from the machine is still there to answer when you get back.

Installing it also adds a web app for the Tailscale admin console.

## When it stops working

Before rebooting, try restarting the offending piece on its own. _Update > Hardware_ has Wi-Fi, Bluetooth, Audio, and Trackpad, and reloading one of those clears up most "it worked five minutes ago" situations. See [troubleshooting](#chapter-45-troubleshooting).

# Chapter 36: System sleep

Omarchy enables suspend by default, and hibernation once it's set up, but if you're having issues with either on your machine, you can toggle them off.

On NVIDIA GB10 machines, such as the DGX Spark and the ASUS Ascent GX10, suspend and hibernation are turned off, as they are in NVIDIA's DGX OS, because sleep hasn't been shown to work on that hardware yet. The suspend toggle and hibernation setup don't apply there. To turn sleep back on, remove `/etc/systemd/sleep.conf.d/omarchy-sleep-disabled.conf` with `sudo rm`; Suspend then returns to the menu, and hibernation can be set up as on other machines. Running `sudo omarchy apply hardware --install-user "$USER"` puts the file back.

### Power profiles

On a laptop, Omarchy remembers your power profile separately for plugged in and running on battery, and switches between the two as you plug and unplug. Out of the box that means performance on AC and balanced on battery.

The quickest way to change it is the power panel in the top bar (`Super + Ctrl + P`), which lists the profiles your machine offers. On supported laptops it also sets a charge limit, with a top-up to 100% for when you travel.

You can see what your machine offers with `omarchy powerprofiles list`, and set the one you want for the state you're currently in with `omarchy powerprofiles set autodetect power-saver`. To set the other state without unplugging anything, name it directly: `omarchy powerprofiles set battery power-saver`. Whatever you pick is what you'll get back the next time you're in that state.

### Toggle suspend

You toggle suspend by running `omarchy toggle suspend` from the terminal. That just reveals/hides the option under _System_ (or `Super + Esc`), and then you can see if it works consistently on your system. If not, you can hide it again with the same command.

### Toggle hibernation

You set up hibernation by running `omarchy hibernation setup` from the terminal (it isn't available on Apple Silicon Macs). Hibernation creates a /swap subvolume on your boot drive the size of your physical RAM allocation, so make sure you have plenty of room to spare. On a 32GB machine, you'll always need 32GB+ free for this volume. Hibernation works with both systemd-boot and Limine, but not while [Secure Boot](#secure-boot) is on.

When set up, you'll see the hibernate option under _System_ (or `Super + Esc`), and then you can see if it works consistently on your system. If not, you can remove it again by running `omarchy hibernation remove`.

# Chapter 37: Hardware authentication

### Fingerprint authentication

A lot of laptops come with a fingerprint sensor to do authentication. You can use this with Omarchy by running _Setup > Security > Fingerprint_ in the Omarchy menu (`Super + Space`).

That opens a full-screen fingerprint that fills in as you touch the sensor. Behind it, Omarchy will install the fingerprint package, collect your print, verify it, and you'll be set to go using your fingerprint to unlock from the lock screen (which you can trigger with `Super + Ctrl + L`), enter sudo mode, and authorize system prompts.

Once the lock screen has turned the display off, the sensor rests to save power, so wake the screen with any key or the touchpad before touching it.

When your laptop lid is closed, the fingerprint prompt is automatically skipped, so you go straight to the password prompt instead of waiting on a sensor you can't reach. If you otherwise need to work on an external keyboard that doesn't have a sensor, just hit `CTRL + C`, when you're prompted for your fingerprint during `sudo`.

You can remove the fingerprint authentication under _Remove > Security > Fingerprint_ in the Omarchy menu.

### Fido2 authentication

If you're using a Fido2 device, you can set it up for `sudo` authentication using _Setup > Security > Fido2_ in the Omarchy menu (`Super + Space`). It covers `sudo` and system authorization prompts, though, not unlocking your computer.

You can remove the fido2 authentication under _Remove > Security > Fido2_ in the Omarchy menu.

# Chapter 38: Fonts

Omarchy uses JetBrainsMono Nerd Font as both the terminal and system font by default, except on an install in Simplified Chinese, which starts with Maple Mono CN (see below).



You can change this through the _Appearance > Font_ menu in the Omarchy menu (`Super + Space`). That sets the monospace font everywhere: the terminal, the bar, and anything else that asks for it.

You can install other popular programming fonts via _Install > Style > Font_ in the Omarchy menu: Cascadia Mono, Meslo LG Mono, Fira Code, Victor Code, Bitstream Vera Mono, Iosevka, and Maple Mono CN are all one click away, in their Nerd Font versions so the glyphs in the bar and terminal keep working. Installing one also switches the whole system to it, and you can switch back any time under _Appearance > Font_.

## Chinese, Japanese, and Korean

Chinese, Japanese, and Korean share many characters but draw some of them differently, so the same character looks right to one reader and foreign to another. Picking one of these languages under _Setup > Region > Language_, or its input method, sets the matching forms. To choose them yourself, run `omarchy font cjk jp`, `kr`, `sc`, `tc` (Taiwan), or `hk` (Hong Kong) in a terminal; `omarchy font cjk default` goes back to the system's choice, which is Japanese forms. Text a web page or document marks with its own language, and the whole desktop while it is in one of these languages, keeps that language's forms.

For a terminal that shows Chinese, Maple Mono CN draws Han characters itself, each exactly two cells wide, in the same style as its Latin letters and icons. Omarchy installed in Simplified Chinese starts with it; switching language later doesn't change the font. Because it draws Han itself, in mainland China's forms, the forms setting above, and the language a page or document tags its text with, reach only the fallback fonts: wherever Maple Mono is the monospace font, Han in monospace text is drawn its way.

# Chapter 39: Backgrounds

Every theme ships with its own set of backgrounds, and you can add extras of your own in `~/.config/omarchy/backgrounds/[theme]`. If you want to add an extra background image to, say, the nord theme, you just put the file in `~/.config/omarchy/backgrounds/nord`.

You can do this most easily by going to _Install > Style > Background_ in the Omarchy Menu. That'll bring up the folder where the backgrounds for that theme is stored. Hit `Super + Shift + F` to start another file manager, find your background, copy it over.  Now it'll be included in the choices of backgrounds you can select between using `Super + Ctrl + W`.

A theme with no backgrounds of its own gets one drawn from its colors: the Omarchy logo in the theme's accent color on its background color. Add your own to replace it.

Backgrounds can be videos as well as stills. Drop an `mp4`, `m4v`, `mov`, `webm`, `mkv`, or `avi` file in the same folder and it appears alongside the images. Videos are played by the OWE wallpaper engine. It decodes the video once for all monitors and plays its sound through the default audio output, and it stops playback whenever nothing can see it. A video wallpaper still costs far more power than a still one.

Themes can include a short intro for a still background. For `backgrounds/road.webp`, the matching video lives at `backgrounds/intros/road.mp4`. It plays automatically at boot, when switching to a theme with that background selected, and when choosing that background, then returns to the still. Intro videos stay out of the background picker and never loop.

Choosing _Appearance > Animations Off_ also turns off background intros. Omarchy does this by default in a virtual machine. The `omarchy theme bg intro toggle` command can toggle intros separately. Refreshing a theme does not play an intro.

A still can also have a loop, a quiet version of the same picture that keeps moving, at `backgrounds/loops/road.mp4`. It plays in the still's place, after its intro if it has one, and stops when animations are turned off. On battery, the still shows instead, and the loop comes back once you plug in. Loops stay out of the background picker.

You can find a huge collection of cool curated backgrounds in [dharmx/walls](https://github.com/dharmx/walls).

The lock screen shows a still frame of a video background, the same way it shows a still frame of an animated GIF.

# Chapter 40: Prompt

Omarchy ships with a minimal [Starship](https://starship.rs/) prompt by default. That's how I like to keep my prompt. I don't need to know the user, because it's always me, and I don't need to know the time, because it's always at the top.



If you want more information or style, you can change the [Starship.rs](https://starship.rs/) configuration in `~/.config/starship.toml`. There's a lot you can do. Just don't go overboard (or do go overboard, do whatever you want, it's your computer!)

# Chapter 41: Branding

Omarchy allows you to set your company logo or personal image for both the screensaver and the about screen.

### Screensaver

You can change the logo used for the screensaver under _Appearance > Branding > Screensaver_. It's an ASCII logo, so you can edit the text directly, but you can also hand it a png or svg image, and we'll convert that to ASCII. It looks pretty cool.



There are three entries in that menu:

- **Edit Text** opens `~/.config/omarchy/branding/screensaver.txt` in your editor. Type or paste whatever you like — ASCII art, your name, a rude word. Save and quit, and the screensaver fires up immediately so you can see it.
- **Set From Image** opens a file picker for a png or svg, converts it to ASCII, and shows you the result. Logos with a clear silhouette work far better than photos.
- **Restore Default** puts the Omarchy logo back.

### About screen

The same three options are under _Appearance > Branding > About_ for the _About_ screen you get from the Omarchy menu, and they work identically — the file is `~/.config/omarchy/branding/about.txt`, and the About window pops up after each change. The About art is converted to a smaller size than the screensaver's, since it has to fit in a window rather than fill your display.

While the window is open a band of bright white light leans across the art every few seconds and then leaves it still again. Your own art gets it too, as long as every character in it is one column wide — anything _Set From Image_ produces is. Art built from emoji or double-width characters stays still instead, and so does the screen if you keep a fastfetch config of your own: a still logo in those cases is the animation keeping out of the way rather than failing, since sliding a glint across them would land the rest of the line in the wrong place.



### Converting images yourself

Both of the _Set From Image_ options are just calling `omarchy transcode ascii`, which you can run directly if you want control over the conversion:

```
omarchy transcode ascii ~/logo.svg ~/.config/omarchy/branding/screensaver.txt --width 100
```

It takes `--width` and `--height` in terminal columns and rows, a `--mode` of either `braille` (the default, and much finer) or `block`, a `--threshold` percentage for deciding which pixels count as part of the logo, and `--invert` for when your logo is light on a dark background. If a conversion comes out as a blob, the threshold is usually the knob to turn.

### Words instead of a logo

`omarchy ascii` draws text in Delta Corps Priest 1, the FIGlet font the Omarchy wordmark itself is drawn in, so a screensaver can say something rather than show a picture:

```
omarchy ascii "Back in five" > ~/.config/omarchy/branding/screensaver.txt
```

It takes the text as arguments, or reads it from a pipe when given none. The font carries letters and spaces only — it was drawn without digits or punctuation — so anything else is dropped and named on stderr rather than quietly swallowed.

# Chapter 42: Common tweaks

This is a collection of common tailorings to the Omarchy setup. Know that it might occasionally be necessary for system updates to restore certain configs to their original condition. If this happens, your changes won't be lost, but put in a `.bak.<timestamp>` file next to the original.

If you screw something up, you can restore individual configs to their original setup via _Update > Config_ in the Omarchy menu. If you _really_ screw everything up, you can reset all configs via `omarchy reinstall configs`, or reinstall every default package and config with `omarchy reinstall`.

### Reveal all tray icons all the time

By default, tray icons, like Dropbox, 1password, or Steam, are hidden behind the tray expander arrow, which reveals them when you hover it. If you'd like to have them exposed all the time, right-click the expander arrow to open the tray icon manager, then pin the icons you want to keep visible (you can also hide the ones you never want to see).

### Rounded window corners

Omarchy's default design is one of square corners, but if you like to soften that up a bit, pick _Appearance > Windows > Window Corners > Rounded Corners_ in the Omarchy menu, or run `omarchy hyprland corners rounded`. _Theme Corners_ goes back to whatever the theme uses. To pick your own radius, stay on _Theme Corners_ (`omarchy hyprland corners theme`), since Rounded and Sharp load after your config and override it, and uncomment rounding in `~/.config/hypr/looknfeel.lua`:

```
hl.config({
  decoration = {
    -- Use round window corners.
    rounding = 8,
  },
})
```

### Remove window gaps

On laptop displays, some people prefer not to waste any pixels on window gaps (or even a top bar, which you can toggle off with `Super + Shift + Space`). You can toggle all gaps and borders off with `Super + Shift + Backspace`, or remove them permanently by removing the comments in this section of `~/.config/hypr/looknfeel.lua`:

```
hl.config({
  general = {
    -- No gaps between windows or borders.
    gaps_in = 0,
    gaps_out = 0,
    border_size = 0,
  },
})
```

# Chapter 43: Making your own theme

You can add your own themes to `~/.config/omarchy/themes`. Just copy one of the existing ones as a base (look in `/usr/share/omarchy/themes`), then tweak to your delight. As long as your theme is inside that folder, it'll be included in the theme selection menu.

The main file you have to tweak is `colors.toml`. That defines the color set that's then used to generate configurations for the terminal (Foot/Alacritty/Ghostty/Kitty), btop, Chrome and other Chromium browsers, Hyprland, Neovim, Helix, VSCode, Obsidian, Qt apps, the keyboard backlight, the input method, the screen-share picker, the app icons, several AI tools (Claude, Pi, Hermes, T3 Code, Herdr), and the entire Omarchy shell (top bar, menu, notifications, OSD, and lock screen).

You can also use the included Aether application to create a new theme using a lovely GUI interface to play with colors and search for backgrounds. Just start it from the app grid on `Super + Alt + Space`.

### What an installed theme can contain

A theme you write yourself in `~/.config/omarchy/themes` can contain whatever you like — it's your machine and your file, and Omarchy applies all of it.

A theme you install from someone else's repo with `omarchy theme install` keeps everything that's colour, and loses the handful of files that would run code on your machine: any `.lua` file, the terminal configs (`alacritty.toml`, `foot.ini`, `ghostty.conf`, `kitty.conf`), and `vscode.json`. A theme's `hyprland.lua` is Lua your compositor runs at login, a terminal config names the program your terminal starts, and `vscode.json` names a VSCode extension to install. Installing someone's theme should change what your desktop looks like, never what it runs.

Everything else still works exactly as the theme author wrote it — `btop.theme`, `chromium.theme`, `helix.toml`, `shell.toml`, the backgrounds and the previews are all kept. Only what was dropped gets regenerated from `colors.toml` on your machine.

Omarchy tells the two apart by whether the theme has its own git repo inside it, which is what `omarchy theme install` leaves behind when it clones. So a theme you wrote stays yours, and one you pulled off the internet stays colours.

### Light mode

If you're making a light mode theme, set `mode = "light"` at the top of your `colors.toml`. Then it'll automatically be paired with light mode for all the apps. (The old way of dropping an empty file called `light.mode` in the root of your theme still works too.)

### Boot and login screens

The screen that asks for the drive password at boot, and the login screen, draw the Omarchy logo in your theme's `accent` color on its `background`, with the password field in its `foreground` and `red` for a wrong password. There's nothing extra to ship for them: Omarchy no longer uses a theme's `unlock.png` or `preview-unlock.png`. On Apple Silicon Macs, the drive password screen keeps Omarchy's default look whatever the theme.

### Theming apps Omarchy doesn't cover

If you use an app that isn't in that list, you can teach Omarchy to theme it yourself with a template. Drop a file in `~/.config/omarchy/themed/` named after the config it generates plus a `.tpl` extension, and write the config with `{{ background }}`, `{{ foreground }}`, `{{ accent }}`, `{{ red }}`, `{{ color0 }}` through `{{ color15 }}`, and the rest of the palette as placeholders. Every time you switch themes, the file is regenerated with that theme's colors.

There's a fully commented `alacritty.toml.tpl.sample` in that folder to copy from — it lists every variable you can use, plus the `_strip` and `_rgb` modifiers for apps that want their colors without the `#` or as decimal RGB. Your templates take priority over Omarchy's own, so you can also use this to override how a built-in app gets themed.

### Distributing your theme

If you want to distribute your theme so others can use it, you need to put it on a public git server, like GitHub. Then people can install it using _Install > Style > Theme_ in the Omarchy menu using that URL. It's recommended that you follow the naming convention of `omarchy-[themename]-theme`, as the theme will show correctly as just `[themename]` in the theme selection menu after installation.

That leftover `[themename]` becomes the theme's directory name, so it has to be one Omarchy can hand around safely: it must start with a letter, a digit, or an underscore, and the rest may hold letters, digits, `.`, `_`, `+`, and `-`. Capitals are lowercased for you, but anything else — a space, a quote, a non-English character — is refused at install time rather than turned into a directory name. So `omarchy-tokyo-night-theme`, `omarchy-flexoki_light-theme`, and `omarchy-c++-theme` all install fine.

Remember that once it's installed from a repo, any `.lua`, terminal config or `vscode.json` it ships is dropped, so don't build the theme around those.

You can have your theme added to [the extra themes page](https://omarchy.org/themes/) by sending a pull request to [the omarchy-site repo](https://github.com/omacom-io/omarchy-site).

# Chapter 44: Mac support

## Omarchy for Apple Silicon

Omarchy for Apple Silicon is an official Omacom solution, first released with Omarchy 4.5. It installs next to macOS, and you choose between the two when your Mac starts.

Got a notice about Omarchy Mac? Go to [Coming from Omarchy Mac](#coming-from-omarchy-mac).

It runs on these Macs:

| Mac | Chips |
| --- | --- |
| MacBook Air | M1, M2, M3 |
| MacBook Pro | M1, M1 Pro, M1 Max, M2, M2 Pro, M2 Max, M3, M3 Pro, M3 Max |
| MacBook Neo | A18 Pro |
| Mac mini | M1, M2, M2 Pro |
| Mac Studio | M1 Max, M1 Ultra, M2 Max, M2 Ultra |
| iMac | M1, M3 |
| Mac Pro | M2 Ultra |

M4 and newer Macs aren't supported yet. M4 support is in testing on the edge channel and comes next. The installer checks your Mac before it changes anything.

On any Apple Silicon Mac, including M4 and newer, you can run Omarchy in a virtual machine with [Try Omarchy](https://github.com/omacom/try-omarchy).

### What you need

- macOS 15 Sequoia or later, and an administrator account
- Free disk space for Omarchy. The installer suggests a size and lets you change it.
- A backup of your Mac, power, and an internet connection. The install downloads several gigabytes.

### Installing

You install from macOS. Install the Omarchy Installer with [Homebrew](https://brew.sh):

```sh
brew install omacom/mac/omarchy
```

Or download the Omarchy Installer from [omarchy.org](https://omarchy.org/#install) and open it.

The installer checks your Mac, shows you the plan, and makes room for Omarchy by shrinking the macOS partition. macOS stays on the disk and no USB drive is needed. When the first stage is done, it walks you through finishing setup in macOS Recovery: shut down, hold the power button until "Loading startup options" appears, choose Omarchy, and follow the steps.

On first boot, Omarchy asks for a password that encrypts its disk. There's no recovery key: if you forget the password, your Omarchy files can't be recovered.

To switch between Omarchy and macOS later, shut down, then hold the power button until the startup options appear and choose one.

### Coming from Omarchy Mac

Omarchy Mac is now part of Omarchy for Apple Silicon, and every Mac that ran it is supported. Your current install keeps running, and its system packages still update, but it gets no more Omarchy updates. There's no deadline and no in-place upgrade: you back up, remove the old install, install fresh, and restore. Steps 2 to 5 happen in macOS, so open this page on your phone before you restart.

1. **Back up from Omarchy, off the Mac.** Removing the old install erases it, and macOS can't read the Omarchy disk. Copy your home folder to an external drive or another computer, including SSH and GPG keys, browser profiles and unpushed work. Save your package list with `pacman -Qqe > ~/packages.txt`. Back up macOS too, since removing and installing both resize its disk.
2. **Start your Mac in macOS.** Shut down, hold the power button until the startup options appear, and choose macOS.
3. **Install the Omarchy Installer** as shown in [Installing](#installing).
4. **Remove the old install.** Open the Omarchy Installer and choose Installation > Remove Omarchy. It shows what it will delete and returns the space to macOS. If it doesn't recognize your install, it stops without changing the disk. Ask for help in [Discord](https://discord.gg/tXFUdasqhY) rather than deleting partitions by hand, which can erase macOS.
5. **Install Omarchy for Apple Silicon** with the installer.
6. **Restore your files.** Bring your settings back a piece at a time rather than copying all of `~/.config` over the new defaults, since old settings can override them.

### Good to know

- On M1 and M2 MacBooks, wake from sleep by opening the lid or pressing the power button.
- Omarchy for Apple Silicon has a stable channel like every other Omarchy machine. Switch under _Update > Channel_ in the Omarchy menu.
- Questions or problems: ask in our [Discord](https://discord.gg/tXFUdasqhY).

The [installer's README](https://github.com/omacom/omarchy-mac-installer#readme) covers release channels, updating the installer and removing Omarchy.

## Intel Macs

In a simple test, we were able to achieve 36% performance gains on a 2019 MacBook Pro just by installing Omarchy.



### Installing Omarchy on Mac

Omarchy only supports being the **only** OS installed at the moment. During the installation, the drive will be wiped and MacOS will no longer be bootable.

You can still restore it later via Internet Recovery if you'd like.

For the sake of this part, we'll assume you've already reviewed [Getting Started](#chapter-2-getting-started) and have your USB drive ready. If you don't go ahead and do that now.

#### Disable Secure Boot

It is necessary to disable Apple's Secure Boot in order to boot the bootable USB, as well as the OS. To disable it, perform the following:

1. Turn off your Mac
2. Turn it on and _immediately_ press and hold Command-R until you see the loading screen appear
3. Select your user and enter your password if prompted
4. Once in the recovery screen, choose **Utilities > Startup Security Utility** from the menubar
5. Enter your password when prompted to authenticate
6. Choose "No Security" from the Secure Boot options
7. Choose "Allow booting from external or removable media" from the External Boot options

#### Start the Installation

1. Insert the USB drive
2. Restart your Mac and _immediately_ press and hold Option until you see a screen of boot devices
3. Select the orange EFI Boot device
4. Proceed with the [install as normal](#chapter-2-getting-started)

The installer detects Mac hardware and applies the needed fixes automatically: Broadcom Wi-Fi drivers and firmware, the FaceTime HD camera driver on machines with a Broadcom 1570 (its firmware is downloaded from Apple once the Mac is online, since the installer works offline), the SPI keyboard driver on the MacBook models that need it, and an NVMe suspend fix for those same models.

### Known Limitations

Members of the community are constantly working on solutions to these challenges so if these are problematic for you, join #omarchy-on-other in our [Discord](https://discord.gg/tXFUdasqhY) and see if there's any up-to-date methods for resolving these.

#### FaceTime HD Camera

The camera driver hangs the machine if it is loaded when the Mac hibernates, so it is unloaded first. It cannot be unloaded while an app has the camera open, so hibernation is cancelled with a notification naming the app: close it and hibernate again. That includes hibernating automatically on a critical battery, and suspend-then-hibernate, which is refused before it suspends. Ordinary suspend is refused by the driver itself while the camera is open, without a notification.

The camera's firmware is downloaded from Apple, so the camera works only once the Mac has been online. The download starts at boot and is retried every 15 minutes while the network is the problem; if Apple's file has changed, it stops and waits for an Omarchy update. If the camera does not appear, `journalctl -u facetimehd-firmware-fetcher` says why, `sudo systemctl restart facetimehd-firmware-fetcher` tries again, and a reboot loads the driver if the download finished but the camera still is not there.

#### Devices with T1 Chip

The Apple T1 chip was introduced in late 2016 and used exclusively in the first-generation MacBook Pro models with Touch Bar.
- MacBook Pro 13-inch (2016, two Thunderbolt 3 ports) – Model: A1706
- MacBook Pro 13-inch (2016, four Thunderbolt 3 ports) – Model: A1708
- MacBook Pro 15-inch (2016) – Model: A1707

#### Known Issues

- Touch Bar is non-functional
- Sound is not functioning

#### Devices with T2 Chip

The Apple T2 Security Chip was introduced in 2017. The T2 chip was discontinued with the transition to Apple silicon (M-series chips) starting in 2020.

- iMac Pro (2017) – Model: A1862
- MacBook Pro 13-inch (2018, four Thunderbolt 3 ports) – Model: A1989
- MacBook Pro 15-inch (2018) – Model: A1990
- MacBook Air (Retina, 13-inch, 2018) – Model: A1932
- Mac mini (2018) – Model: A1998
- MacBook Pro 13-inch (2019, two Thunderbolt 3 ports) – Model: A2159
- MacBook Pro 13-inch (2019, four Thunderbolt 3 ports) – Model: A2178
- MacBook Pro 15-inch (2019) – Model: A1990
- iMac (Retina 5K, 27-inch, 2020) – Model: A2115 (iMac20,1 and iMac20,2)
- MacBook Pro 13-inch (2020, two Thunderbolt 3 ports) – Model: A2265
- MacBook Pro 15-inch (2020) – Model: A1990

On these models, the installer automatically sets up the patched `linux-t2` kernel, the T2 audio configuration, Apple's Broadcom Wi-Fi/Bluetooth firmware, and fan control via `t2fanrd`. The Touch Bar runs on the kernel's built-in Boot Camp-style support.

#### iMac Retina 5K (2017)

The 2017 27-inch iMac has no T2 chip, so the installer sets it up like the other Intel Macs.

- iMac (Retina 5K, 27-inch, 2017) – Model: A1419

#### Known Issues

- The display doesn't run at its native 5120×2880: the panel is two tiles, and the stock driver lights only one
- Sound is not functioning
- The brightness control has no effect
- Sleep hangs the machine; only a power cycle recovers it

A community patcher for this model fixes the display, sound and brightness: [omarchy-imac18-3](https://github.com/ahmadtv/omarchy-imac18-3).

# Chapter 45: Troubleshooting

### I broke my system with an update!

First try to [rollback your system](#chapter-47-system-snapshots) the version before your recent update. If that doesn't work, use `omarchy-debug` to share with your problem on #omarchy-help in the Discord. And if all that fails, you can reinstall the defaults configs and packages using `omarchy-reinstall`.

### Why are some apps so large on my display?

Omarchy assumes a 2x high-resolution display for GTK and X11 apps, so it sets `GDK_SCALE` to 2 until you choose a scale in the display panel (`Super + Ctrl + D`). If you're on a 1x display and GTK or X11 apps come out oversized, pick 1x for it in the display panel, or add `hl.env("GDK_SCALE", "1")` to `~/.config/hypr/monitors.lua` (and then restart any app that's oversized). See [the manual on monitors](#chapter-33-monitors).

For Spotify, you can use `Ctrl + Minus` to shrink the UI (and `Ctrl + Plus` to make it bigger).

### Why did all my Super key binds stop working?

On some ASUS ROG and TUF laptops, `Fn + Super` is an easy-to-miss chord that toggles a firmware Windows-key lock (meant for gaming so you don't leave a game by accident). Nothing on screen tells you it happened. While the lock is on, Super emits nothing at all — so every Omarchy bind that uses Super just stops, and it looks like Hyprland broke.

Press `Fn + Super` once before you dig into `~/.config/hypr/`, and if that doesn't bring Super back, press it again so you don't leave the lock on. This is not Fn-lock, which only changes what the F-key row does.

### My Wi-Fi, Bluetooth, audio, or trackpad just stopped working

Before you reboot, try restarting the offending subsystem on its own. _Update > Hardware_ in the Omarchy menu has Wi-Fi, Bluetooth, Audio, and Trackpad, and reloading one of those clears up the majority of "it worked five minutes ago" situations — a Bluetooth headset that won't reconnect, a trackpad that went dead after a suspend, sound that vanished when you unplugged a monitor.

### Why are my external speakers not playing?

Probably because they're not set as the primary output. Click on the speaker icon on the right side of the bar, and it'll open the volume popup where you can pick the output device (and mix per-app volumes too).

### My laptop speakers sound off

On some laptops, Omarchy automatically applies a speaker tuning that corrects the built-in speakers' frequency response. `omarchy audio tuning status` tells you whether one is active on your machine, and `omarchy audio tuning off` turns it off if you'd rather hear the speakers raw.

### Why can't I login or sudo with my password?

You probably typed it wrong ten times and got locked out. The lockout clears on its own after two minutes. If you can't wait, and this is happening on the lock screen, you can hit `CTRL + ALT + F2` to start a new TTY where you can login as root, then run `faillock --reset --user [your-username]`. That'll reset the lockout, and you're good to go.

### My password is accepted, but I return to the login screen

A broken session environment file can prevent the desktop from starting even when your password is correct. This is especially worth checking after editing `~/.config/uwsm/env.d/`.

Press `Ctrl + Alt + F2`, log in with your normal username and password, and inspect the current boot's user journal:

```bash
journalctl --user -b -t uwsm_env-preloader --no-pager
```

Look for an error naming one of your environment files, such as `bad substitution`, just before a message that the env output mark was not found. Move that file out of `env.d` before trying to log in again. For example, if the error names `99-custom`:

```bash
mkdir -p ~/.config/uwsm/disabled
mv -i ~/.config/uwsm/env.d/99-custom ~/.config/uwsm/disabled/
```

UWSM skips a file with a syntax error, but a fatal error that only shows up while the file runs, like `bad substitution`, can still prevent the desktop from starting. A system snapshot rollback does not repair these files, because `/home` is not rolled back.

Once you can log in, fix the saved copy before moving it back. `sh -n` catches syntax errors without running the file, but cannot catch every error that occurs when it is sourced. Keep a working terminal open while testing changes.

### Why isn't my 1Password authorization prompts for 1Password SSH Agent / CLI appearing?

This can happen for 2 reasons:

In order for the rich approval prompt to appear, Settings > Advanced > Use Hardware Acceleration must be turned on. _Note: This requires a reboot to begin working._



Or if you haven't launched 1Password since booting up, the prompt will not appear.

# Chapter 46: FAQ

### How do I switch between keyboard layouts?

Pick the layouts you want under _Setup > Keyboard > Keyboard Inputs_ in the Omarchy menu, then press `Super + I` to cycle through them, and `Super + Shift + I` to go back. The bar shows your current layout once you have more than one, and you can click it to switch too. See [Keyboard, Mouse, Trackpad](#chapter-34-keyboard-mouse-trackpad) for more.

### How do I change the clock format to 12-hour?

Right-click the clock in the bar to cycle through the common formats, including the 12-hour ones. You can also set the format directly:

```
omarchy bar set omarchy.clock format "dddd h:mm AP"
```

This will display Sunday 10:55 AM.

### How do I change my timezone?

Run _Setup > Region > Timezone_ in the Omarchy menu and pick from the list. If the timezone is right but the clock itself has drifted, _Update > Time_ restarts the time synchronization for you.

### How do I change my DNS, share my Wi-Fi, or check my connection speed?

Those all live in [networking](#chapter-35-networking).

### How do I check how fast my disk is?

_Trigger > Speed Test > Disk Speed Test_ measures live read and write speed on your drive, or `omarchy disk speedtest` from the terminal.

### How do I add a printer?

Printing is set up and running out of the box, and you add each printer yourself from _Print Settings_ in the app launcher (`Super + Alt + Space`).

Choose _Add_, and give it a moment to look: a printer plugged in over USB, and most network printers, are found for you. If yours isn't in the list, pick _Network Printer > Internet Printing Protocol (ipp)_ and enter its address — the printer's own display or its web page will tell you what that is, usually something like `192.168.1.50` with a queue of `ipp/print`. _Forward_ then offers a driver, where a modern printer works best on the driverless _IPP Everywhere_ profile and an older one wants the model's own driver.

Right-click a printer and choose _Set as Default_ to pick which one your apps reach for first, and _Properties_ to set paper size, duplex and quality.

Automatic discovery, where printers on the network appear without being added, is temporarily switched off while it's reworked, which is why the first step above is yours rather than automatic. Printing to a PDF file works without any printer at all.

### How do I change where screenshots or screenrecordings are saved?

Saved screenshots go to `~/Pictures/Screenshots` by default. To use another directory, add this to a file under `~/.config/uwsm/env.d/` (like `~/.config/uwsm/env.d/capture`):

```
export OMASNAP_SCREENSHOT_DIR="$HOME/Pictures/Captures"
```

You can do the same for screenrecordings using `OMARCHY_SCREENRECORD_DIR`.

Omasnap creates its screenshot directory automatically. Create the screenrecording directory yourself, then restart Omarchy for either environment change to take effect.

### How do I get the speakers + webcam working on my Apple Studio Display?

You'd think that it should all work just plugging in USB C, but unfortunately that isn't the case. The solution I've found to make it work reliably is using [the WJESOG DisplayPort + USB-A => USB-C cable](https://www.amazon.com/WJESOG-DisplayPort-Adapter-Converter-Thunderbolt/dp/B0BNX7MS6N/). Then speakers and webcam work like a charm.

Remember that you have built-in brightness control in Omarchy for the Apple Displays (both Studio and XDR) using the regular keyboard brightness buttons.

### How do I get rid of all the extra software?

If you don't want programs like Obsidian or LibreOffice or any of the other preinstalled stuff, you can very easily remove it.

Run _Remove > Package_ to see every package that's installed. Then you can select any package you'd like to remove with tab, and start removing everything you've selected with return.

And you can use _Remove > Web App_ from the Omarchy menu to remove any of the preinstalled web apps you don't want.

Or run _Remove > Preinstalls_ to sweep out all the preinstalled extras — web apps, TUIs, and optional applications — in one go. The hotkeys that launched them go away with them, so you're left with a clean slate of bindings to fill with your own in `~/.config/hypr/bindings.lua`.

---

For errors and broken bits, see [the Troubleshooting section](#chapter-45-troubleshooting).

# Chapter 47: System snapshots

We create snapshots automatically on every Omarchy update, but should you want to create your own, you can use `omarchy-snapshot create`.

How you boot and restore a snapshot depends on the boot loader your machine starts with. New UEFI installs use systemd-boot; older installs, BIOS machines, and Intel Macs use Limine. `omarchy-boot-backend` tells you which one you have. An older install moves to systemd-boot when you run _Setup > Security > Secure Boot_ (see [Secure Boot](#secure-boot)). That move can't be undone and deletes the snapshots taken before it, so make sure you don't need any of them first.

## With systemd-boot

Pick _System > Snapshots_ in the Omarchy menu and choose the snapshot you'd like to boot into. The machine restarts into it once. Or hold Space while the machine starts to see the boot menu, where every snapshot is listed newest first with its Omarchy version and date.

A snapshot boots with a temporary layer on top, so you can use it as normal, but anything you change is gone at the next reboot. To keep it, make it your system: click the notification that appears when you log in, pick _System > Snapshots > Restore This Snapshot_, or run `omarchy-snapshot restore`. The restore happens while the machine restarts. The system as it was before stays in the boot menu as _Before restore_, and `omarchy-snapshot restore backup` puts it back.

From the terminal:

- `omarchy-snapshot list` lists the snapshots you can boot;
- `omarchy-snapshot boot 12` restarts into snapshot 12 once;
- `omarchy-snapshot restore 12` makes snapshot 12 the system at the next restart, and `omarchy-snapshot restore --cancel` changes your mind before that restart.

## With Limine

To boot and restore a snapshot, you select it from the Limine boot loader. The boot menu stays hidden by default, so press any key as soon as Limine starts to bring it up.

From that screen, choose the snapshot you'd like to boot into based on the date and version. The version of Omarchy at the time of the snapshot can be seen at the bottom left corner.



When you arrive inside, a notification will popup notifying you that you're in a bootable snapshot and if you click it, will start the restoration process. Alternatively, you can utilize `omarchy-snapshot restore`.



## What a restore covers

A restore brings back your root filesystem, but not your `/home`. So it works for reverting a broken system update, but not for recovering lost personal files.

This also means that your `~/.config` directory is kept as-is. So if you're rolling back to an earlier version of a library or application that stores configuration files in a new format, you'll have to sort that out manually.

The same goes for Omarchy's own record of which migrations have already run: it lives in your home directory, so it survives the restore. Migrations that ran after the snapshot was taken stay marked as done, even though the changes they made to the root filesystem have been rolled back, and the next `omarchy update` won't run them again. So if you update again after a restore and something an earlier update had set up is still missing, that's the likely reason.

# Chapter 48: Security

Omarchy takes security extremely seriously. This is meant to be an operating system that you can use to do _Real Work_ in the _Real World_. Where losing a laptop can't lead to a security emergency. So here's what we do:

1. *Full-disk encryption is always on*: This is the most important step to securing the physical protection of your data. If your computer is lost or stolen, the data is fully encrypted using standard LUKS (Linux Unified Key Setup).
2. *Firewall is enabled by default*: All incoming traffic is blocked by default, with a few exceptions: port 53317 for [LocalSend](https://localsend.org/); DNS queries to the computer's own resolver at the Docker bridge address (172.17.0.1), accepted from the private address ranges Docker gives its containers; and multicast DNS (port 5353), which lets printers and other devices on your network find each other and also announces your computer's name there. On top of those, the firewall keeps UFW's standard allowances for ping, getting an address from your router (DHCP), and UPnP discovery. Even ssh is off until you turn it on via _Setup > Security > SSHD_, which authorizes your SSH key, turns off password logins, and only then opens port 22 (rate limited against brute force). We even lock down Docker access using the [ufw-docker](https://github.com/chaifeng/ufw-docker) setup to prevent your containers from accidentally being exposed to the world.
3. *Arch always has the latest updates*: Arch, the underlying distro that Omarchy is built on, is a rolling distribution. This means that any security vulnerability that's discovered and patched in any package is quickly available for install using `omarchy-update`. You're always running the latest, most secure versions of everything that way.
4. *Omarchy maintains its own packages and mirror*: Omarchy only relies on packages from Arch's own core/extra/multilib repositories (Arch Linux ARM's on ARM machines) and its own Omarchy Package Repository by default. You can install software directly from AUR, but the base install doesn't — only a few optional installs, like the third-party browsers, pull from the AUR.
5. *Cloudflare protects us from DDoS*: Omarchy distribution infrastructure — the ISOs, the Omarchy packages, the Arch mirror — is protected behind Cloudflare's formidable DDoS shield and hosted on their CDN. This provides superb availability.

## Changing your passwords

You have two passwords on an encrypted install: the one that unlocks the drive at boot, and the one you log in and `sudo` with. Setup makes them the same. _Update > Password_ in the Omarchy menu changes both at once, so they stay the same: it asks for the current drive password, then the new one, changes the drive's and then sets your login password to match. Without drive encryption it changes just your login password. If a change is interrupted, run _Update > Password_ again: it asks for the password that unlocks the drive now, finishes the change, and sets your login password to it. To change the password of another encrypted drive, run `omarchy-drive-password` in a terminal.

## Passing on a machine you've already used

If you're handing your machine over to someone else, you don't have to reinstall it. Run _Remove > Factory Reset_ in the Omarchy menu, type `reset` to confirm, enter your drive encryption password if asked, and reboot. That wipes every user account and everything in `/home`, throws away all the packages and system changes you made since installation, and clears the machine's identity — network connections, host keys, and all. What comes back up is the setup wizard from the first boot, ready for its new owner to enter their own name and a password, which also unlocks the drive if it's encrypted.

It works by restoring the baseline snapshot the installer takes, so it's only available on machines installed from the Omarchy ISO. And on a drive installed without encryption, as older installers allowed, a reset is deletion rather than a secure erase, so if the data was sensitive, do a fresh install instead. If you turned on Secure Boot, [turn it off](#turn-off-secure-boot) before the reset. A machine that was moved to systemd-boot for Secure Boot goes back to its original boot loader, so its next owner sets Secure Boot up from the start.

## Passwordless sudo

Sometimes you want `sudo` to stop asking, most often when an AI agent is doing a long stretch of system work for you. _Setup > Security > Passwordless Sudo_ asks how long to allow access: **15 minutes**, **1 Hour**, **1 Day**, or **Permanently**. A red warning icon appears beside the other menu bar indicators while access is active. Click it or run the command again to turn access off. You can also pass your own number of minutes (from 1 to 1440) with `omarchy-sudo-passwordless 30`, or use `omarchy-sudo-passwordless permanent`.

Timed access expires automatically, including immediately after resuming from a suspend that crossed the deadline. Restarting the computer ends it early. Permanent access survives reboots and stays enabled until you disable it.

Updating or removing Omarchy's settings package ends any temporary grant before its expiry support changes. If the command reports an authorization or cleanup error, resolve it before trying to enable another grant; an error does not mean passwordless access is inactive.

Be clear-eyed about this one: while it's on, anything running as your user can do anything as root without being asked. That's the whole point, and it's also the whole risk.

## Passwordless login

Some machines have to start with nobody there to type the disk password: a remote machine, a home server, or one you've handed to an agent. _Setup > Security > Passwordless Login_ puts a key that unlocks the disk into the boot image, so the machine boots straight to your desktop, for the **Next boot**, the **Next 3 boots**, or **Always**. Waking from sleep stops asking for your password too. Run it again to turn it off, which removes the key from the disk.

While it's on, the encryption no longer protects the machine against someone who takes it: the key travels with it. Turn it on only for as long as you need it.

## Secure Boot

Secure Boot makes your computer check that the bootloader and kernel are signed before it starts them. Some games need it, like [Fortnite](#fortnite). It works on most Intel and AMD PCs. It isn't available on ARM machines (RTX Spark laptops, the DGX Spark, Snapdragon laptops, the Raspberry Pi), Macs, the Steam Deck, or the HP ZBook Ultra G3a 16. The ZBook needs a sleep workaround that conflicts with Secure Boot.

### Before you start

- If you also use Windows with BitLocker, [suspend BitLocker](#windows-and-bitlocker) before changing anything in your UEFI settings.
- Run `omarchy update` and reboot if it asks you to.
- In your UEFI settings, turn on **TPM 2.0** (often called Intel PTT or AMD fTPM) and **IOMMU** (Intel VT-d or AMD-Vi).
- Your UEFI settings must let you clear the Secure Boot keys. Some laptops, like many Razer Blades, don't, and can't use Secure Boot yet.
- The easiest way is _Setup > Security > Secure Boot_ in the Omarchy menu (`Super + Space`), which walks you through everything below and reopens after each reboot. If that menu item isn't there, Secure Boot isn't available on this install.
- Run `omarchy-boot-backend` first. If it says `limine`, you have to use the menu, because it first moves your computer to systemd-boot, the boot loader Secure Boot needs. That takes two reboots and can't be undone. The move deletes your older snapshots, and Windows may drop off the boot menu, so make sure your computer's own boot menu can start Windows before you begin.
- Hibernation doesn't work while Secure Boot is on, and some older snapshots can't be restored.

### Turn on Secure Boot

1. Check whether your computer is ready.

   ```bash
   sudo omarchy boot secure --check
   ```

   If it prints nothing, you're ready. If it reports a problem, fix it (see [Troubleshooting](#troubleshooting)) and run the check again.

2. If you've already set up Omarchy Secure Boot and kept its keys, or you manage your keys with `sbctl`, skip to step 3. If you rely on other custom Secure Boot keys, stop here and check with whoever manages those keys. Clearing them can stop another operating system from booting. Otherwise, reboot into your UEFI settings with `systemctl reboot --firmware-setup`, clear all Secure Boot keys as shown in the table below, then save and exit.

3. Back in Omarchy, turn on Secure Boot and reboot:

   ```bash
   sudo omarchy boot secure enable
   ```

4. Most computers switch Secure Boot on by themselves after this. If yours doesn't, turn it on in your UEFI settings. On ASUS boards, also set **OS Type** to **Windows UEFI Mode**.

5. Check that it's working. Every line should say `PASS`:

   ```bash
   sudo omarchy boot secure status
   ```

6. If you suspended BitLocker, boot into Windows and [turn it back on](#windows-and-bitlocker).

### Clearing Secure Boot keys

Choose the option that clears **all** keys. Don't choose **Restore Factory Keys**, **Reset All Keys**, or **Reset BIOS Defaults**. Menu names vary between models, so check your computer's manual if you can't find it.

| Brand | Where to find it |
|---|---|
| **Dell / Alienware** | _Boot Configuration > Secure Boot > Expert Key Management_: enable **Custom Mode**, then **Delete All Keys**. Leave Custom Mode on. If the screen stays black at startup afterwards on a desktop with a graphics card, plug the monitor into the motherboard instead. |
| **Lenovo / ThinkPad** | _Security > Secure Boot_: **Clear All Secure Boot Keys**. On some models, **Reset to Setup Mode** doesn't clear them all. |
| **ASUS** | _Boot > Secure Boot_: set **Secure Boot Mode** to **Custom**, then _Key Management > Clear Secure Boot Keys_. |
| **MSI** | _Settings > Security > Secure Boot_: set **Secure Boot Mode** to **Custom**, turn off **Provision Factory Default Keys**, then _Key Management > Delete All Secure Boot Variables_. |
| **Gigabyte / AORUS** | _Boot > Secure Boot_: set **Secure Boot Mode** to **Custom**, then _Key Management > Reset to Setup Mode_. Answer no if it offers to **Reset without saving**. |
| **ASRock** | _Security > Secure Boot_: set **Secure Boot Mode** to **Custom**, then _Key Management > Clear Secure Boot Keys_. |
| **HP / OMEN** | _Security > Secure Boot Configuration_: **Clear All Secure Boot Keys**, then confirm when you reboot. |
| **Framework** | _Security > Secure Boot > Erase all Secure Boot Settings_. Leave **Enforce Secure Boot** on. |

### Windows and BitLocker

If you also use Windows with BitLocker, save your 48-digit recovery key somewhere other than this computer. Before changing any UEFI settings, open a terminal as administrator in Windows and run:

```powershell
manage-bde -protectors -disable C: -RebootCount 0
```

When you're ready to turn BitLocker back on, start Windows from your computer's own boot menu and run this in an administrator terminal.

```powershell
manage-bde -protectors -enable C:
```

### Turn off Secure Boot

1. If you use Windows with BitLocker, [suspend it](#windows-and-bitlocker) first.
2. Reboot into your UEFI settings with `systemctl reboot --firmware-setup` and set **Secure Boot** to **Disabled**.
3. Back in Omarchy, run:

   ```bash
   sudo omarchy boot secure disable
   ```

4. If you suspended BitLocker, boot into Windows and [turn it back on](#windows-and-bitlocker).

### Troubleshooting

| Problem | Fix |
|---|---|
| The check mentions DKMS modules | Secure Boot can't load drivers your computer built itself. Remove the `-dkms` package it names and its leftover folder in `/var/lib/dkms`, or replace it with Omarchy's signed version, such as `linux-omarchy-nvidia-open` for `nvidia-open-dkms`. For Xbox controllers, run `omarchy install gaming xbox-controllers`. Signed drivers need `linux-omarchy` to be your only kernel, and not held back from updates. |
| TPM 2.0 is missing | Turn on **TPM 2.0** (Intel PTT or AMD fTPM) in your UEFI settings. If there's a PCR bank setting, choose **SHA-256**. |
| IOMMU is unavailable | Turn on **Intel VT-d** or **AMD-Vi** in your UEFI settings. |
| `iommu.passthrough=0 missing or overridden` | Run `sudo omarchy-boot-rebuild` and reboot. |
| An `immutable` key error during enrollment | Your firmware may have cleared only one key. If you're setting up with new keys, use the option that clears **all** Secure Boot keys. |
| `SecureBoot=0` after rebooting | Turn on **Secure Boot** in your UEFI settings. On ASUS boards, also set **OS Type** to **Windows UEFI Mode**. |
| An `extra signature` error | Another tool, such as `sbctl sign`, re-signed Omarchy's boot files. Run `sudo omarchy boot secure status` and use `sudo sbctl remove-file <path>` for each path listed on the `sbctl tracking` line. If the error names the kernel, reinstall it with `sudo pacman -S linux-omarchy`. If it names the loader, run `sudo pacman -S systemd-boot-omarchy-signed`. Then run `sudo omarchy-boot-rebuild`. Don't use `sbctl sign` on Omarchy's files. |
| Factory reset or snapshot restore refuses to run | [Turn off Secure Boot](#turn-off-secure-boot) first. |

## Signing Keys

The public key for all ISO signatures and Omarchy repo package is `40DFB630FF42BCFFB047046CF0134EE680CAC571` ([verify at openpgp.org](https://keys.openpgp.org/search?q=pkgs%40omarchy.org)). The `omarchy/omarchy-keyring` package contains this as well and will be used to rollout any potential updates seamlessly.

You can find the signature for any ISO release by adding `.sig` to its URL, like `https://iso.omarchy.org/omarchy-x.x.x-x86.iso.sig`, `https://iso.omarchy.org/omarchy-x.x.x-aarch64.iso.sig`, or `https://iso.omarchy.org/omarchy-x.x.x-snapdragon.iso.sig`. The China edition's ISOs start with `omarchy-cn` instead, like `https://iso.omarchy.cn/omarchy-cn-x.x.x-x86.iso.sig`.

# Chapter 49: Omarchy on...

### Apple Silicon Macs

Omarchy for Apple Silicon runs on M1, M2 and M3 Macs and the MacBook Neo, and installs next to macOS. See [Omarchy for Apple Silicon](#omarchy-for-apple-silicon) in the Mac support chapter.

### Try Omarchy on a Mac

[Try Omarchy](https://github.com/omacom/try-omarchy) runs Omarchy in a virtual machine on any Apple Silicon Mac with macOS 15 or newer, with nothing to partition or install beside macOS.

### NVIDIA RTX Spark laptops

The ASUS ProArt P14 and the Dell XPS 16 Creator Edition are fully supported. Install with the ARM ISO, as in [Getting Started](#chapter-2-getting-started). Update the laptop's firmware first: on pre-release firmware the NVIDIA GPU can't start, and the desktop is drawn by the processor instead.

### NVIDIA DGX Spark

The DGX Spark runs the full Omarchy desktop, so it can be your everyday computer as well as a box for [local models](#local-models). Install with the ARM ISO.

### Snapdragon laptops

Install with the Snapdragon ISO. The ASUS Zenbook A14 and Zenbook A16 are the best supported, with the Lenovo Yoga Slim 7x right behind. These work too: the ASUS Zenbook 14, Vivobook S 15 and S 16, and ProArt PZ13; the Lenovo IdeaPad Slim 5x and IdeaCentre Mini; the Microsoft Surface Laptop 7, Surface Laptop 8, and Surface Pro 11; the HP OmniBook X 14 and OmniBook 3; the Acer Aspire 16 AI; the Samsung Galaxy Book4 Edge 14; and the Anduril BlueChip. See [Are We ARM Yet?](https://arewearmyet.com/) for more.

Omarchy installs the sound, battery, and graphics firmware for your model, so it works even on a machine that never had Windows on it.

### Raspberry Pi 4

The Raspberry Pi 4 Model B runs Omarchy from the ARM ISO, with Bluetooth and displays up to 1440p.

### VirtualBox

VirtualBox is a popular VM runner. [You can run Omarchy inside that too](https://github.com/omacom/omarchy/discussions/176). But performance probably won't be great.

### VMware Workstation on Windows 11

Another popular VM runner for Windows. [Omarchy has been setup inside of that as well](https://github.com/omacom/omarchy/discussions/572).

### Steam Deck

The Steam Deck runs on Arch, which means you can run Omarchy on your Steam Deck. Altynbek Orumbayev has [a full setup script and explanation on how to do it](https://github.com/aorumbayev/deckarchy). How cool is that!

### NixOS

Omarchy is really Arch + Hyprland, but Henry Sipp has [ported the essence of the setup to NixOS](https://github.com/henrysipp/omarchy-nix). So if you've been nix-pilled, here's a good starting point. It may or may not stay up-to-date with the latest Omarchy changes, but it's pretty cool none the less!

### Something else!

If you're trying to get Omarchy running on a configuration that isn't the default, you should join the #omarchy-on-other channel on [our community Discord](https://discord.gg/tXFUdasqhY).

# Chapter 50: Dual Boot Install

You're able to install Omarchy to a single partition alongside Windows or other installations.

This installation method still encrypts the partition with LUKS, so it's effectively no different than a full-drive install and simply requires free space to be available on the disk.

## Making Space on Windows

To install alongside Windows, type `disk management` in the start menu and select the option for **Create and format hard disk partitions**.



If Windows uses BitLocker, [turn it off](#bitlocker) first. Then right-click the partition and choose **Shrink Volume**.



 Input the amount you'd like to shrink the volume by. Note that this will be the size of your future Omarchy install inclusive of the boot partition.



When you're finished, you should see something like this where the 50GB section is where we'll install Omarchy in this example.



## Installing Omarchy

The install process for Omarchy is effectively the same as normal. After you select your disk, you'll be given the option of **Free space install**. Select that option to prevent wiping the full disk.



Confirm that everything looks good and wait for the install to finish like normal.


## Choosing your OS at boot

Run `omarchy-boot-backend` to see which boot menu you have:

- **`systemd-boot`:** Windows shows up in the menu by itself. If the menu doesn't appear, hold `Space` while the computer starts. If Windows isn't listed, pick Windows Boot Manager from your computer's own boot menu instead.
- **`limine`:** Run `limine-scan` to add Windows to the menu. Press any key as soon as Limine starts to open the menu.

## BitLocker

The installer stops if the disk still uses BitLocker. In Windows, turn off BitLocker for every drive on that disk in **Control Panel > BitLocker Drive Encryption**, or turn off **Settings > Privacy & security > Device encryption**. Wait until it's done decrypting before you shrink the volume. Suspending BitLocker isn't enough.



If you turn BitLocker back on later, start Windows from your computer's own boot menu rather than Omarchy's. Started from Omarchy's menu, Windows asks for its BitLocker recovery key. And [suspend BitLocker](#windows-and-bitlocker) before setting up Secure Boot.

## Reinstalling Windows

If this computer shipped with Windows, its product key is stored in the firmware. Run `omarchy windows key` to print it, so you can activate Windows again if you ever reinstall it on this machine.

# Chapter 51: Unattended Installs

The Omarchy ISO can install itself with nobody at the keyboard. If the installer finds a second drive labeled `cidata` carrying its configuration files, it copies them off, skips the setup wizard entirely, and reboots into the finished system on its own. No special ISO build, no extra boot menu entry — with no such drive attached, nothing changes and you get the normal wizard.

This makes Omarchy great as a base image for disposable dev environments: create a VM in Proxmox or with Packer, boot it, type the disk password once it restarts, SSH in. `cidata` is the cloud-init `NoCloud` label, so all the common virtualization tooling already knows how to attach such a drive.

## The configuration files

The files are exactly what the installer's own wizard writes, so the easiest way to get a starting set is to run one interactive install (in a VM, say) and copy what it wrote into `/root`:

| File | Required | Purpose |
|------|----------|---------|
| `user_configuration.json` | Yes | Disk, hostname, timezone, keyboard |
| `user_credentials.json` | Yes | Username and password hash, and the LUKS passphrase |
| `authorized_keys` | No | SSH public keys, one per line |
| `tailscale_authkey` | No | Tailscale auth key for joining your tailnet on first boot |

Generate the password hash for `user_credentials.json` with `openssl passwd -6 "yourpassword"`.

The name and email for git commits aren't part of the install. Set them once the machine is up, over SSH for example, with `omarchy setup git --name "Jane Doe" --email jane@example.com`.

You can also drop in an empty file named `defer-provisioning` in place of `user_credentials.json`. That runs the same [prepare-for-another-owner install](#chapter-2-getting-started) you can trigger interactively: the machine installs with no personal details, and whoever boots it first picks their keyboard and creates their user. That's the mode for imaging rigs, where the drive shouldn't carry anyone's credentials at all.

## SSH access

When `authorized_keys` is present, the install sets the keys up as the user's `~/.ssh/authorized_keys`, enables `sshd`, and opens the firewall for it. (A stock Omarchy install ships openssh with the service disabled and the port closed, so an unattended machine would otherwise be unreachable.) The install only adds your keys — it doesn't loosen any of the SSH daemon's other authentication settings.

When `tailscale_authkey` is present, the machine joins your tailnet on first boot instead: Tailscale is installed from the ISO's bundled packages, the firewall allows the tailnet interface, and a background job runs the join as soon as the machine actually has network, retrying until it succeeds. Use a reusable, pre-authorized key so one drive image can serve many machines.

## Building the cidata drive

Any filesystem with the right label works. A tiny ISO is the easy way:

```bash
mkdir cidata
cp user_configuration.json user_credentials.json authorized_keys cidata/
genisoimage -output cidata.iso -volid cidata -joliet -rock cidata/
```

Then attach it to the VM alongside the Omarchy ISO. Here's a full Proxmox example:

```bash
qm create 101 --name my-omarchy \
  --bios ovmf --machine q35 --cpu host --cores 4 --memory 8192 \
  --ostype l26 --scsihw virtio-scsi-single \
  --efidisk0 local-lvm:0,efitype=4m,pre-enrolled-keys=0 \
  --scsi0 local-lvm:40,discard=on,iothread=1 \
  --net0 virtio,bridge=vmbr0 --vga virtio --serial0 socket \
  --ide2 local:iso/omarchy.iso,media=cdrom \
  --ide3 local:iso/cidata.iso,media=cdrom \
  --boot order='scsi0;ide2'

qm start 101
```

The boot order lists the disk first on purpose: the empty disk falls through to the ISO on the first boot, and the installed system boots from disk ever after.

## Two caveats

Every install is encrypted, so unattended installs aren't fully unattended — someone still has to type the LUKS passphrase at every boot. A machine that must boot with nobody there can turn on [Passwordless login](#passwordless-login) after its first boot. With `defer-provisioning`, the first boot unlocks itself for setup, and the password chosen there unlocks the drive from then on.

The passphrase goes at the top level of `user_credentials.json` as `encryption_password` — archinstall reads it there, not from the `disk_encryption` block in `user_configuration.json` — so treat the cidata drive as the secret it is. Without the passphrase, unless provisioning is deferred, the install stops before it touches a disk.
