## Audio groups in g3man projects

Starting from g3man 10, any audio group you make in your GameMaker project will have its entry added into the game's datafile, and the appropriate `audiogroup[x].dat` will be copied to the game folder (and renamed) when your mod is applied (if needed).

## Adding Audio to vanilla Audio groups

A lot of GameMaker games tend to manage Music/SFX volume management by splitting them into different audio groups. GameMaker has functionality for setting the volume for a whole group, so all the game needs to do is set that. You likely want your mod's new audio to be affected by these settings.

Starting from g3man 10, you can create a "fake" audio group by calling it the same name as the vanilla audio group. This will signal to g3man that it should copy all sounds under this group to the appropriate `audiogroup[x].dat` file when your mod is applied.

Note: `asset_get_index` does not work for audio groups. The easiest way to obtain audio group indices is through the [Assets API](https://github.com/skirlez/g3man/wiki/g3man-built%E2%80%90in-APIs#assets-api).

## Caveat

However, you may want to have your mod only modify the game's datafile - if, for example, you want to make Xdelta patching your mod as convenient as possible (by only requiring the user to patch one file). 

In this case, your audio must all be embedded, and will necessarily belong to the default audio group, so your audio likely won't end up using the right volume settings (though this depends on the game).

## Caveat workaround

Here is (an adapted) workaround I wrote for [Void Stranger Endless Void](https://github.com/skirlez/void-stranger-endless-void/blob/main/scripts/ev_set_audio_group_volume/ev_set_audio_group_volume.gml):

In Void Stranger, audio group index 1 has music, and index 2 has SFX.

First you must obtain all the SFX and music sound indices that belong to your mod. You also want to get each sound's base volume (set by the slider in the IDE).

Endless Void has a convention to use `snd_ev_` and `snd_ev_music_` prefixes,
so that can be done like so:

```gml
var sound = 0;
while (audio_exists(sound)) {
	if string_starts_with(audio_get_name(sound), "snd_ev_music_") {
		array_push(music, sound)
		array_push(music_base_volumes, audio_sound_get_gain(sound))	
	}
	else if string_starts_with(audio_get_name(sound), "snd_ev_") {
		array_push(sounds, sound)
		array_push(sound_base_volumes, audio_sound_get_gain(sound))		
	}
	sound++;
}
```
But what's important is the resulting arrays, not the method used to create them.



Then, using a patch to where the game sets the audio group volumes, you must do:

```gml
if vs_group == 1 { 
	// music
	for (var i = 0; i < array_length(music); i++)
		audio_sound_gain(music[i], volume * music_base_volumes[i])

}
else if vs_group == 2 {
	// sfx
	for (var i = 0; i < array_length(sounds); i++)
		audio_sound_gain(sounds[i], volume * sound_base_volumes[i])
}
```

Setting each sound's volume to the product of its base volume and its associated group's new volume.
