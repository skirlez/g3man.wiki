This page will show information regarding the error in its title.

## WHAT IS A DATAFILE
This page will say "the game's datafile" a lot. It is used to mean
- data.win on Windows/Wine/Proton
- game.unx on Linux
- game.ios on Mac
- game.droid on Android


I'll also be adding "(the data.win)" when referring to the datafile, because most of you are probably unfortunately on Windows, or using Wine/Proton.

Of note is the fact that unlike the datafile, `g3man/clean_data.win` has that exact name on every platform, not just Windows.

## What It Means

g3man stores a clean, unmodified copy of the game's datafile (the data.win) in `g3man/clean_data.win` **in the game's directory**.
When you select a game, g3man will try loading this file. When you apply a set of mods, it makes changes to the file and saves the result as the game's new datafile.


The error means that g3man has failed to load this file. It cannot apply mods to the game.

## What To Do

- If you have removed `g3man/clean_data.win` or it is inexplicably missing, **See the Restoring section.**

- If you have modified `g3man/clean_data.win` directly, then that's probably why it now fails to load. **See the Restoring section.**

- If you have modified the game's datafile (data.win) without using g3man, and then, when prompted by g3man, opted to update the clean datafile, that's probably why it now fails to load. **See either the Restoring or Downgrading sections.**

- If you have updated the game, and then, when prompted by g3man, opted to update the clean datafile, it's possible that the new update to the game is unreadable by UndertaleModLib. If this is the case, your only option would be to downgrade. **See the Downgrading section.**

## Restoring the clean data.win
1. Obtain the game's clean datafile by redownloading it.

- On Steam, you can instead right-click the game, go to Properties -> Installed Files -> Verify integrity of game files, which will restore the datafile for you.

2. In g3man, press "Manage" on the game, and select the button labelled: <br> `"(2) Copy data.win -> g3man/clean_data.win"`


## Downgrading the clean data.win

Luckily for you, g3man should have saved a backup file in `g3man/BACKUP_clean_data.win`.
You can restore the backup by pressing "Manage" on a game in g3man, and pressing the button labelled: <br> `"(3) Restore last backup of clean datafile"`

If this backup does not exist, your only option is to download an older version of the game, copying its datafile (the data.win),
and replacing `g3man/clean_data.win` with it.

On Steam, this is not trivial to do.
If you're reading this before I wrote the instructions for how to do that, then you're on your own for this.
But once you get the old version, copy the datafile (the data.win),
and replace `g3man/clean_data.win` with it.

## If All Else Fails

A bug report would be appreciated. Though, please make sure that it goes in the right place.

- If you can open `g3man/clean_data.win` in UndertaleModTool, please open an issue in the [g3man repository](https://github.com/skirlez/g3man/issues).

- If you cannot open `g3man/clean_data.win` in UndertaleModTool, you should open an issue in their repository to let them know.

Make sure to follow each repository's issue template/guidelines.





