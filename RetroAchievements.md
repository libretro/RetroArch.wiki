# libretro cores compatibility with RetroAchievements

This is an attempt to make a compatibility list of libretro cores and RetroAchievements. If you want to contribute, please, update your RetroArch and cores to get the latest fixes on the RetroAchievements feature.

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
- [Master System](#master-system)
  - [picodrive](#picodrive)
  - [Genesis Plus GX](#genesis-plus-gx)
- [Nintendo 64](#nintendo-64)
  - [Mupen 64 plus](#mupen-64-plus)
  - [Parallel N64](#parallel-n64)

## Recommended cores

- **NES**: QuickNES
- **Mega Drive / Genesis**: picodrive and Genesis Plus GX
- **SNES**: Snes9x 2010
- **Game Boy / Game Boy Color**: gambatte
- **Game Boy Advance**: mGBA and VBA-M
- **PC Engine**: Beetle PCE Fast
- **Master System**: picodrive and Genesis Plus GX
- **Nintendo 64**: Mupen 64 plus and Parallel N64


## NES

### FCEUmm and QuickNES

Works.

The QuickNES seems to be the NES core with the best compatibility.

**NOTE**: There's a [known issue](https://github.com/libretro/RetroArch/issues/3973) with QuickNES on Android (not related to RetroAchievements); in the impossibility of using QuickNES, it is recommended to use [FCEUmm](#fceumm)).


### FCEUmm

Works in most cases. There are a few known achievements that aren't working with FCEUmm (e.g.: pickup items in Metroid, Goomba Massacre in Super Mario Bros 3). This [issue is already reported in FCEUmm issue tracker](https://github.com/libretro/libretro-fceumm/issues/52).
Update: issue 52 was fixed: https://github.com/libretro/libretro-fceumm/pull/118


### Nestopia

Doesn't work.


## MegaDrive/Genesis

### picodrive

Works.


### Genesis Plus GX

Works.


## SNES

### Snes9x 2010
*(previously called SNES9x Next)*

Works.


### Snes9x 2005
*(previously called CAT SFC)*

Untested.


### Snes9x 2002
*(previously called PocketSNES)*

Works.


### Snes9x
*(from [this repository](https://github.com/libretro/snes9x))*

Works.


## Game Boy/Game Boy Color

### gambatte

Works.


### mGBA

Although mGBA can play Game Boy/Game Boy Color ROMs, it does **NOT** support cheevos for these systems (only for Game Boy Advance).


## Game Boy Advance

### mGBA

Works.


### VBA next

Doesn't work OK.

"vba-next doesn't support the memory map interface, so achievements won't work ok with it." - @leiradel


### VBA-M

Seems to be working fine, but need more tests.


## PC Engine

### Beetle PCE Fast
*(from [this repository](https://github.com/libretro/beetle-pce-fast-libretro))*

Works.


## Master System

In April 2017 RetroAchievements.org people started to add some cheevos for Sega Master System.

### picodrive

It seems to be working fine after the fix picodrive received in 18-April-2017.


### Genesis Plus GX

Works.


## Nintendo 64

In April 2017 RetroAchievements.org people started to add some cheevos for Nintendo 64.

### Mupen 64 plus

This core got a fix in 8-July-2017 and seems to be working fine with cheevos.


### Parallel N64

This core got a fix in 8-July-2017 and seems to be working fine with cheevos.
