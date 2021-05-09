# What can you do with the script and the Mackie C4 in Ableton (aka the manual).
At the moment the script supports 3 of the 4 possible modes, "chan strip", "track" and "function" mode.

## "Chan strip" mode 
Shows the current track and the devices currently on that track.

In Chan strip mode you can currently:
1. edit the send amounts of the selected track, 
2. switch to a device via pressing one of the vpots in row 2
3. bank to more devices, should you have more than 8 on a track
4. the top row also allows you to fold and unfold group tracks. This also works for nested groups and tracks which are IN a group. Just press the vpot underneath fold / unfold group (only displayed if you are on a group track or grouped track)
5. arm / unarm track
6. mute / unmute track (for audio or group tracks)
7. edit volume of track or group track
8. edit panning


## "Track" mode 
Shows the currently selected device, you can:
1. Switch devices by either "Slot up/down" when in Track mode, or go to chan strip mode and press one of the vpots in row 2. The currently selected device is displayed with its name in the top row display.
2. All parameters of a device (which are exposed *), are shown on the lower 3 displays (in total 24) and can be edited by turning the vpots. If there is a default value given by the plug-in, pressing the vpot will select said default value. The top row will display the parameters name, the lower the parameter value. Also the encoder ring around each vpot will indicate the current value.
3. If a device has more than 24 parameters, the top right display will indicate this with banking arrows. You can change parameter banks by either pressing the right most two vpots in top row or by the "Parameter/Bank" arrows. Currently a maximum of 128 parameters are supported.  
4. The amount of characters that can be shown per parameter name /display segment is limited to 6 characters. An automatic abbreviation of the amount of characters is done.

## "Function" mode 
This is for Song or Global toggles. Currently has 11 features for the top rows of vpot encoders. Pressing/Clicking them you can:
1. Follow / Unfollow Song
2. Loop on / off
3. switch between Clip view and Detail/Device view
4. switch between Session and Arrangement view
5. show / hide Live's browser panel
6. unsolo all (if there are solo'd tracks)
7. unmute all (if there are muted tracks)
8. BTA / Back to arrangement
9. undo (also of course multiple times, vpot and display show, if there's anything to undo)
10. redo (also of course multiple times, vpot and display show, if there's anything to redo)
11. overdub on/off
check https://github.com/markusschloesser/MackieC4_P3/issues/65 for current implementation status

***
How does is look like?
![Picture of lit up C4](https://lh3.googleusercontent.com/sWHFho9IAj9CWlhHvSXF2wmEWY3hhb0ojxmnxWddj46ssGGq6JKorpXyyvkqaFMiHHdNiTUeyZWmLeEs6Jj7NehYXl4rFK6EAuyet3lVJ9ELkTeetWuBeeCQ3mwXy3-OWXwtOOf8pwix_gJhpUFKL1N7Fhut1gWFAnzbnxMK0RLiLIIfQeC_h2KiHmCmE4C1I0dTGDgZMi87loITiaZpsEM7Pk8JVwdPssMN4si36BETU05u4vNSbs9bbB1jOhT1ymMCnNJpoA85ZI3HSXoSX6CzcE7whEBiRDmTX0Vzc_zGHywOl1F-10W_NYzA41RrIR0r40-0WVp8a8Xf6hSm81B6C5UzZoqAFsXEwjNJdrQ3wWh34Pku59jDL_AZoiz4HKQGkMn-6jcAuwx1b6QTGiFdy1FBGSNnPNCyCpDko_Z0fVZZnLP-n1LxvWAAM4-nmY5TEYx2XBRNisoagK8XamZDI8fKaJJ3cLYM2uQYYdndEl6SBdP5YLbw2s-Gxd1lhxJLhZxN_-mbfAyrnP48rGg16d_eFqAxvGOuB5ce6XAZjoiAZKvG5xzAuzK3RJhgEUJUW4SYz6JV5ZD2fDTJQr_lJvBcodsamdb_JQRVU9JWczkGVq8XgMQ4G7R5Vx3vxfrHDd9g9mtyCSXvb7WajIf8jEO4wKrQZ2uP0h6TEKrdrryQI2fsrMPTDeti6jQaFrTR0P553sdyK-CKuB0b-eSiZw=w1493-h1989-no?authuser=0)

'* not all plug-ins expose their parameters initially. Here's how to do that manually: [Ableton - expose plug-in parameters](https://help.ableton.com/hc/en-us/articles/209073089-Saving-plug-in-parameter-configurations). 
For m4l devices it is a bit more complicated. For that you need to open the device in maxforlive, go to "Parameters" and set the visibility of the parameter you want to "visible and automatable (or something like this) and then store the device.