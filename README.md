# Spider-Man: Toxic City HD – No Virtual Buttons 🕷️🎮

Play this Symbian classic on EKA2L1 with a gamepad and a clean screen.

## What it does
Hides the on-screen touch buttons so they don’t cover the game.

## Technical details
- Only one file inside the SIS is changed: `private\2002609D\res_All.bar`
  (the game’s resource pack). The executable and all other files are identical.
- In the resource index, entry #727 (counting from 1) changes its declared
  size from 44,786 to 187 bytes.
- The related resource data was replaced (one block starting at `0x1D33C3`).
  File size stays the same (2,982,956 bytes).

## Requirements
- EKA2L1 and a configured gamepad.

## Tested on
EKA2L1 v0.0.1 (master-393b39a5e), Android.
Device ROMs: Nokia 5800 XpressMusic and N97.

## Known issues
- The game crashes when using the level 2 power.
  This also happens in the unmodified version.

## Fixed issues
- Crash when using the level 2 power: fixed in the latest version of EKA2L1.

- Crash after the Doc Ock level during continuous campaign play: fixed in the SIS package provided by Yeatse. 

## Real devices
Intended to be useful on phones with physical keys, such as the
Nokia N97. Not tested on real hardware yet. :c 
The modified SIS is
unsigned, so you will likely need to sign it first. Feedback welcome!
