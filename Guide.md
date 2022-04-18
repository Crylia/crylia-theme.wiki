# Installation guide

## Core packages

|Name|Description|Why|Where|
|:-:|:-:|:-:|:-:|
|awesomewm-git| The window manager | The git version is needed as some stuff is different | [github](https://github.com/awesomeWM/awesome) |
| rofi | The application launcher | You want to get the newest version from their git page|[github](https://github.com/davatorium/rofi)|
| picom | Compositor | Needed for animations, you will also need the right version | [github](https://github.com/jonaburg/picom) |
| bluetoothctl | Bluetooth | Not required, but if you want Bluetooth you should have it installed anyway | package manager|
| pacmd / pactl / playerctl | audio | needed for volume control and the widget | package manager |
| upower | battery management | Should be installed by default | package manager |
| xbacklight | monitor brightness | Useful if you plan to change your brightness any time soon | package manager |

If you got all of them you shouldn't face any problems.

## Recommended packages

|Name|Description|Why|Where|
|:-:|:-:|:-:|:-:|
|xfce4-power-manager|Manages Power|easier than doing it in your terminal|package manager|
|JetBrainsMono Nerd Font| A really good font and the default | It looks nice :)| [here](https://www.nerdfonts.com/font-downloads)|
|blueman| bluetooth stuff| makes it easy to connect/search etc| package manager|

These are just some examples, you are free to use whatever you want.

## HOW TO

First of all, no you don't need to know Lua, but it helps. Lua is luckily very simple and quick to learn, so if you want to make any bigger change you can absolutely do it!

It is also highly recommended to take a look into the docs before asking any questions if x.y is possible  [Docs](https://awesomewm.org/apidoc/)

If you want to change some stuff then you want to read carefully.

### /src/theme/user_variables.lua

Here is where you can do most changes, from you dock programs to fonts or network config.

### /src/theme/colors.lua

Here are all color variables saved, you don't wanna change this file, but rather the file that the color is applied to
I did it this way because It was easier for me.

### /src/theme/theme_variables.lua

This file contains all theme variables

### /src/core/rules.lua

Rules define behaviour for clients, for example if a client should always be floating or never maximize.

### /src/mappings/global_keys.lua

Global keys are shortcuts independent from any client e.g. open new terminal or switch layout

### /src/mappings/client_keys.lua

Client keys are shortcuts that only work on a given client e.g. close window, minimize or full screen window.

### /src/mappings/global_buttons.lua and client_buttons.lua

Probably irrelevant, but contains mouse actions globally and per client respectfully

### /src/mappings/bind_to_tag.lua

These are actions bound to a certain tag e.g. tag switching

### /src/crylia_bar/init.lua

In this file you can choose which widgets go on which screen and also remove or add new widgets

### /src/crylia_bar/dock.lua

Very badly written and chaotic dock, doesn't work with everything and might break.

### /src/crylia_bar/center_bar.lua

This is where by default your taskbar will be

### /src/crylia_bar/left_bar.lua

This is where your layout, systray and tags are by default

### /src/crylia_bar/right.bar.lua

This is where all widgets are by default

### /src/modules/

There are a few modules in this folder, not all are complete. The Audio/Backlight OSD are here

### /src/widgets/

Here are all widgets, the names are self explanatory. You can change them to your liking

### /src/tools/

Better not touch anything, the auto start just executed every program you've specified and the icon_handler is needed to *at least try* to get icons from your icon theme.

## Important

1. If you want to change your icon theme, make sure its in `/usr/share/icons/` since this path is hard coded

2. You will need an up to date awesome-git and rofi installation, otherwise nothing will work properly

3. This config is still in early development, there are major bugs I don't know or don't have the time to solve.

## Default behaviour 

If you plan to leave most stuff default then you can look up how stuff works here

Most importantly you can check **\<Super\>** + **\<S\>** for an ordered key bind list.

With **\<Super\>** + **\<D\>** you can open rofi to launch applications or use **\<Super\>**/**\<Alt\>** + **\<Tab\>** to alt tab

**\<Super\>** + **\<Return\>** for a new terminal and
**\<Super\>** + **\<E\>** for your file manager

Most widgets are clickable. On the left side you can change the layout with **\<Super\>** + **\<Shift\>** + **\<Space\>**

The systray is up to how the programs work.

The tags can be switched either with **\<Super\>** + **\<1-9\>** or by clicking on it. If you want to move a window use **\<Super\>** + **\<Shift\>** + **\<1-9\>**

The task list in the middle can be left clicked to minimize the window, or right clicked to close it.

You can also close windows with **\<Super\>** + **\<Q\>** or minimize them with **\<Super\>** + **\<N\>**

On the right side is the Battery, Network and Bluetooth widget. All of them will start a program when clicked.
The Bluetooth widget will turn on/off when right clicked.

The Volume widget can be clicked to mute/unmute

The key layout widget can be clicked to reveal a layout selection, or you can press **\<Super\>** + **\<Space\>**

The Calender will soon<sup>tm</sup> open a calender OSD

The clock does nothing but fart

The power button opens the session menu, it can also be opened with **\<Super\>** + **\<Shift\>** + **\<E\>**