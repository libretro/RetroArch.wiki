# libretro cores compatibility with RetroAchievements

This is an attempt to make a compatibility list of libretro cores and RetroAchievements. If you want to contribute, please, update your RetroArch to get the latest (14-November-2016) fixes on the RetroAchievements feature.

- [Recommended cores](#recommended-cores)
- [NES](#nes)
  - [QuickNES](#quicknes)
  - [FCEUmm](#fceumm)
  - [Nestopia](#nestopia)
- [MegaDrive / Genesis](#megadrivegenesis)
  - [picodrive](#picodrive)
  - [Genesis Plus GX](#genesis-plus-gx)
- [SNES](#snes)
  - [Snes9x 2010](#snes9x-2010)
  - [Snes9x 2005](#snes9x-2005)
  - [Snes9x 2002](#snes9x-2002)
  - [Snes9x](#snes9x)  
- [Game Boy / Game Boy Color](#game-boygame-boy-color)
  - [gambatte](#gambatte)
  - [mGBA](#mgba)
- [Game Boy Advance](#game-boy-advance)
  - [mGBA](#mgba-1)
  - [VBA Next](#vba-next)
  - [VBA-M](#vba-m)
- [PC Engine](#pc-engine)
  - [Beetle PCE Fast](#beetle-pce-fast)


## Recommended cores

- **NES**: QuickNES
- **Mega Drive / Genesis**: picodrive
- **SNES**: Snes9x 2010
- **Game Boy / Game Boy Color**: gambatte
- **Game Boy Advance**: mGBA and VBA-M
- **PC Engine**: Beetle PCE Fast


## NES

### QuickNES

The QuickNES seems to be the NES core with the best compatibility. No problems related to RetroAchievements were found in this core after the 05-Nov-2016 fixes.

**NOTE**: There's a [known issue](https://github.com/libretro/RetroArch/issues/3973) with QuickNES on Android (not related to RetroAchievements); in the impossibility of using QuickNES, it is recommended to use [FCEUmm](#fceumm)).


### FCEUmm

There are a few known achievements that aren't working with FCEUmm (e.g.: pickup items in Metroid, Goomba Massacre in Super Mario Bros 3).


### Nestopia

Nestopia UE does not work yet as of 2017-04-16 with the latest Nestopia from the core selector (1.48-WIP 752e695)


## MegaDrive/Genesis

### picodrive

No problems at all.


### Genesis Plus GX

Untested.


## SNES

### Snes9x 2010
*(previously called SNES9x Next)*

Seems to be working fine, but needs more tests after the 14-Nov-2016 RetroArch fix.


### Snes9x 2005
*(previously called CAT SFC)*

Untested.


### Snes9x 2002
*(previously called PocketSNES)*

Untested.


### Snes9x
*(from [this repository](https://github.com/libretro/snes9x))*

Works. (tested with latest snes9x core with retroarch commit f21bb4d0d).


## Game Boy/Game Boy Color

### gambatte

The core received a fix on 12-November-2016 and then seems to be working fine.


### mGBA

Although mGBA can play Game Boy/Game Boy Color ROMs, it does **NOT** support cheevos for these systems (only for Game Boy Advance).


## Game Boy Advance

### mGBA

Seems to be working fine, but need more tests.


### VBA next

Doesn't work OK.

"vba-next doesn't support the memory map interface, so achievements won't work ok with it." - @leiradel


### VBA-M

Seems to be working fine, but need more tests.


## PC Engine

### Beetle PCE Fast
*(from [this repository](https://github.com/libretro/beetle-pce-fast-libretro))*

Working fine.
