# Distributing your mod

## Through g3man

Run `python3 frida.py package`, and copy the contents of the `g3man/MOD_ID/mod` folder to a ZIP file.
Others can then import your mod from that ZIP using the g3man UI.

In some cases, you may want to package your mod as a profile. This is done with Void Stranger Endless Void, so it can utilize the fact profiles can set the save folder to be different (so, when that profile is applied, the save is fully separated from the player's vanilla save). In that case, simply include a profile.json together with your mod folder in the zip (but not inside of it.)

## Through an .xdelta
Nothing is stopping you from also distributing your mod as an .xdelta, as all g3man really does is modify the data.win. Just have a plan on how to deal with included files your mod needs, if it has any (like streamed music).