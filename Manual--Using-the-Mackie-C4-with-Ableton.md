

# What can you do with the script and the Mackie C4 in Ableton (aka the manual).
At the moment the script supports 4 Assignment modes, or Layers, controlled by the 4 buttons in the Assignment "button group" at the bottom of the C4
* The Marker button activates "user" mode
    * User mode has no associated remote script functionality like the other three modes unless
[this 32 step sequencer Max project](https://github.com/BilldarBagdar/C4Device_32StepSequencer) is running and connected over midi.  See the sequencer repository 
ReadMe for details on how to wire up your midi connections and use the sequencer together with this remote script. Then "user mode" is "sequencer mode".
    * In default "User mode" all you can do is exit and go back to whatever other mode was active before entering User mode
        * to exit User mode press and hold the Marker button, then Press the Lock button (then release both)
        * to exit any other mode, just activate another mode
* The Track button activates "track devices" mode
* The Chan Strip button activate "track channel strip" mode
* The Function button activates "song function" mode

## "Track- Channel Strip" mode 
<p>Shows mixer channel strip level details about the current "selected" track like track name, the volume and pan settings, the currently loaded devices, and the available 
sends on that track.
</p>

[//]: # (![PXL_20220925_203224445]&#40;https://user-images.githubusercontent.com/59286549/192164427-68eeca4d-ff81-42f4-be75-41a93a5b01de.jpg&#41;)


In Track - Channel Strip mode:
<p>The top LCD screen shows the selected Track Name and selected Device Name (if any devices)</p>
<img src="images/chstMode_row00.jpg" alt="C4 detail"/>

* If a Track has special status such as being frozen or grouped, the status will appear
<p>The top row of encoders (1 - 8) is only mapped to behavior in certain circumstances</p>

* If a selected Track is a Group Track or normal grouped Track, you can open/close the Group by pressing the encoder (button) under "fold/unfold" in the top LCD
* If a selected Track is a nested Group Track, "fold/unfold" works the same way for the nested group and nested-group tracks
* If a selected Track has more than 8 devices in its "device chain", you can navigate which bank of 8 devices is shown in the upper-middle LCD by pressing the encoder 
button(s) under "DeviceBank>>" in the top LCD.
   * in the Parameter button group at the bottom of the C4
        * The "Bank Left" ◀ and "Bank Right" ▶ buttons  are also mapped to "device bank navigation"
        * The "Single Left" ◀ and "Single Right" ▶ buttons decrement and increment the value of the last device parameter that changed (if any) see the Control Buttons 
section below for more details. These two buttons are the only way you can change a device parameter's value from the C4 while in Channel Strip mode (except enable/disable, 
see below)
<p>The next LCD down, middle screen 1, displays banks of up to 8 devices at a time in the "device chain" of the selected Track.</p>
<img src="images/chstMode_row01.jpg" alt="C4 detail"/>

* all "racked devices" on the selected Track are flattened into one device chain for banking and display in this LCD
    * The flattened "device chain" that will display here is limited to 126 devices (7 full banks of 8 devices and an 8th bank limited to 5 devices)
<p>The next row of encoders down (9 - 16), middle row 1, controls two options for the device named on (middle 1) screen above the encoder</p>

* Turn the "device" encoder knob 
    * right to activate the device
    * left to deactivate the device
* Press the encoder button to select the device (in Live) and change the script mode to "Track Device" mode (on the C4)
    * This works for displayed "rack devices" too
<p>The next LCD down, middle screen 2, shows the "return track name" and "send level" for one bank of up to 8 return tracks in the Song.
Note that if a 9th and/or 10th Return Track exists, the info and behavior is mapped to the first two "display segments" / encoders in the next LCD and encoder row 
down (bottom)</p> 
<img src="images/chstMode_row02.jpg" alt="C4 detail"/>

* There is no way on the C4 to adjust the send level going to any further return tracks beyond the 10th (see Botton LCD and encoder row next)
<p>This row of encoders (17 - 24), middle row 2, controls the "send level" going to the return track named on (middle 2) screen above the encoder</p>

* Turn the "send" encoder knob to adjust the signal level going from this track to the associated return track
    * right for more send level
    * left for less send level
* Press the encoder button to snap the send level to -♾ (no send level)
<p>The bottom LCD screen shows (9th and 10th return tracks if any and) "mixer - channel strip" elements.  From the 3rd encoder in this row,  
the screen displays</p>
<img src="images/chstMode_row03.jpg" alt="C4 detail"/>

* Track Crossfader status (not pictured)
* Track Solo status
* Track Record Arm (if track is "armable")
* Track Mute status
* Track Pan position
* Track Volume level
<p>The bottom row of encoders (25 - 32) controls the channel strip element named on the (bottom) screen above the encoder</p>

* Track Crossfader status (encoder 27)
    * If a normal or return Track is selected
        * press to cycle activating/including the track in crossfader "group A" or "group B" (or None)
    * If the master Track is selected
        * turn left for "more A" from the crossfader output
        * turn right for "more B" from the crossfader output
        * press for (centered) "equal A and B" from the crossfader output
* Track Solo status (encoder 28)
    * left for no solo
    * right for solo
    * press for solo/unsolo toggle
* Track Record Arm (if track is "armable") (encoder 29)
    * left for not armed
    * right for armed
    * press for armed/unarmed toggle
* Track Mute status (encoder 30)
    * left for no mute
    * right for mute
    * press for mute/unmute toggle
* Track Pan position (encoder 31)
    * left to pan left
    * right to pan right
    * press to center position
* Track Volume level 🔊 (encoder 32)
    * left for less volume
    * right for more volume
    * press for snap to 0.0 db

<p>For the 19 "control buttons" below the bottom row of encoders, some have global behavior that applies in every mode (except user mode).  
The control buttons are arranged in 4 labeled groups; Function, Assignment, Modifiers, Parameter, and an unlabeled group we call "Session" 
(hopefully for obvious reasons).  Generally, Function and Assignment group buttons have global behavior that applies in every mode, while the 
Modifiers, Parameter, and Session group buttons have modal behavior that differs depending on the current mode.  Global behavior will 
only be described once here and not repeated below.  Only the modal behavior will be listed below for the other modes</p>
<img src="images/chstMode_controls.jpg" alt="C4 detail"/>

<p>The Function group has 3 buttons; Split, Lock, and Spot Erase, and 5 LEDs; 3 LEDs are associated with the Split button.</p>

* The Split button controls how fast the LCD text scrolls over each encoder (if the text scrolls) when the song is not playing.  When the song is playing, 
all display updates (like the song position display) occur at full speed, as if all three Split LEDs were always ON.  When all Split LEDs are OFF and the 
song is not playing, the text scrolls the slowest.  As each Split LED turns ON in sequence, the LCDs get updated  more and more times every second.  
Full speed Live display updates occur 10 times per second.
* The Lock button controls Live's "lock to device" feature for remote scripts. Normally the C4 display follows the selected device and the selected Track.  But when you 
"lock to device" the C4 will stop following selected Track and Device changes until you "unlock from device" and go back to normal device and Track selection following.  
This locking feature is more useful in Track - Devices mode where 24 encoders are dedicated to the first 24 "device parameters" of the locked device.  See below
* The Spot Erase button does not control any behavior at this time

<p>The Assignment group has 4 buttons; Marker, Track, Chan Strip, and Function, and 4 LEDs; one for each button.  AS described above</p>

* The Marker button activates "user" mode
* The Track button activates "track devices" mode
* The Chan Strip button activate "track channel strip" mode
* The Function button activates "song function" mode
<p>The Modifiers button group has 4 buttons; Shift, Option, Control, and Alt, and no associated LEDs.</p>

*  In Track - Channel Strip mode
    * The Shift button controls no behavior
    * The Option button controls no behavior
    * The Control button controls no behavior
    * The Alt button controls no behavior
<p>The Parameters button group has 4 buttons; Bank ◀ , Bank ▶, Single ◀, and Single ▶, and no associated LEDs.</p>

*  In Track - Channel Strip mode
    * The "Bank Left" ◀ and "Bank Right" ▶ buttons  are supposed to be mapped to "device bank navigation", but that functionality seems to be missing.
    * The "Single Left" ◀ and "Single Right" ▶ buttons allow "selected device navigation"
        * You can move the "selected device" on the "selected Track" (the selection not device position in the chain) left or right in the flattened "device chain"
<p>The Session button group has 4 buttons; Track ◀ , Track ▶, Slot Up 🔼  , and Slot Down 🔽, and no associated LEDs. (and no labeled box around the buttons)</p>

*  In Track - Channel Strip mode
    * The "Track Left" ◀ and "Track Right" ▶ buttons shift which Track is currently selected in the Live set
    * The "Slot Up" and "Slot Down" buttons do not control any behavior



## "Track - Device" mode  
[//]: # (![PXL_20220925_203311286]&#40;https://user-images.githubusercontent.com/59286549/192164514-4fb2979a-a5cc-4dd6-9f2d-098e85bdd9b6.jpg&#41;)
In Track - Device mode:
<p>The top LCD screen shows the selected Track Name and selected Device Name (if any devices) and its position in the flattened device chain</p>
<img src="images/trakMode_row00.jpg" alt="C4 detail"/>

* If a Track has special status such as being frozen or grouped, the status will appear
    * If a Track is frozen, selected device parameter names and values will appear on these C4 screens but the values cannot be edited, because the track is frozen
<p>The top row of encoders is only mapped to behavior in certain circumstances (same as Track - Channel Strip mode)</p>

* If a selected Track is a Group Track or normal grouped Track, you can open/close the Group by pressing the encoder (button) under "fold/unfold" in the top LCD
* If a selected Track is a nested Group Track, "fold/unfold" works the same way for the nested group and nested-group tracks
* If a selected device (on this Track) has more than 24 parameters exposed to remote control, you can navigate which 3 banks of 8 parameters is shown in the 
lower three LCD screens by pressing the encoder button(s) under "ParamsBank>>" in the top LCD.
    * in the Parameter button group at the bottom of the C4
        * The "Bank Left" ◀ and "Bank Right" ▶ buttons  are also mapped to "device bank navigation".
        * The "Single Left" ◀ and "Single Right" ▶ buttons allow "selected device navigation" 

<p>The next 3 LCDs down, middle screen 1, middle screen 2, and the bottom screen show banks of up to 8 parameters of the selected device on the selected Track.</p>
<img src="images/trakMode_row01.jpg" alt="C4 detail"/>

* The number of characters per parameter name or value shown above each encoder is limited to 6 characters.  If the parameter name or value is longer 
than 6 characters, the text will scroll through the 6 available "display segment" positions in turn.
* all "device parameters" (exposed to remote control) of the selected Device are available for banking and display in these LCDs
    * The "device parameter list" that will display here is limited to 126 parameters (7 full banks of 8 parameters and an 8th bank limited to 5)
  
<img src="images/trakMode_row02.jpg" alt="C4 detail"/>
<p>The 3 rows of encoders under each screen, middle row 1, middle row 2, and the bottom row control two options for the device named on the LCD screen above the encoder</p>

* Turn the encoder knob
    * left (CCW) to decrease the parameter's value
    * right (CW) to increase the parameter's value
* Press the encoder button to jump the parameter's value to its default value (if any)

<img src="images/trakMode_controls.jpg" alt="C4 detail"/>

<p>The Modifiers button group has 4 buttons; Shift, Option, Control, and Alt, and no associated LEDs.</p>

*  In Track - Device mode
    * The Shift button controls no behavior
    * The Option button controls no behavior
    * The Control button controls no behavior
    * The Alt button controls no behavior
<p>The Parameters button group has 4 buttons; Bank ◀ , Bank ▶, Single ◀, and Single ▶, and no associated LEDs.</p>

*  In Track - Device mode
    * The "Bank Left" ◀ and "Bank Right" ▶ buttons are mapped to "parameter bank navigation".
    * The "Single Left" ◀ and "Single Right" ▶ buttons allow "selected device navigation"
        * You can move the "selected device" on the "selected Track" (the selection not device position in the chain) left or right in the flattened "device chain"
<p>The Session button group has 4 buttons; Track ◀ , Track ▶, Slot Up 🔼  , and Slot Down 🔽, and no associated LEDs. (and no labeled box around the buttons)</p>

*  In Track - Device mode
    * The "Track Left" ◀ and "Track Right" ▶ buttons shift which Track is currently selected in the Live set
    * The "Slot Up" 🔼 and "Slot Down" 🔽 buttons increment or decrement the value of the device's "selected parameter" by +/- 1


## "Function" mode 
This is for Song or Global controls. Currently, 20 of 32 encoders control various song level parameters. 

[//]: # (![image]&#40;https://user-images.githubusercontent.com/59286549/217972433-71813713-4fa9-4395-b317-6f9090b86949.png&#41;)

In Song Function mode:
<p>The top LCD screen shows the first 8 global controls. These are all binary controls unless noted.</p>
<img src="images/funcMode_row00.png" alt="C4 detail"/>
<p>The top row of encoders is always mapped to behavior in this mode (the led rings around each encoder will light up, if there's something you can 
do or if something is enabled).</p>

* For the encoder under each control name on the screen above:
    * left for OFF (or closed, or don't un-whatever, etc.)
    * right for ON (or open, or un-whatever, etc.)
    * press for control-state toggle
* For the "back 2 arrangement" control (encoder 8 above), just as in Live, the result is a one way trip. (Until you override the arrangement again as 
usual in session view).  You can't "return toggle" (back 2 session) by pressing the same encoder button again like you can with encoder 4, the "view" toggle 
between session and arrangement view (like TAB on computer keypad)
1. Follow / Unfollow Song
2. Loop on / off 🔁
3. switch between Clip view and Detail/Device view
4. switch between Session and Arrangement view
5. show / hide Live's browser panel
6. unsolo all (if at least one track has solo enabled, the Encoder LED ring will be fully lit)
7. unmute all (if at least one track has mute enabled, the Encoder LED ring will be fully lit)
8. BTA / Back to arrangement

<img src="images/funcMode_row01.png" alt="C4 detail"/>

9. undo (as many times as Live has something to undo. The Encoder LED ring will be fully lit whenever there's anything to undo)
10. redo (same but reverse of undo)
11. unarm all Tracks (if any Tracks are armed for recording, the Encoder LED ring will be fully lit)
12. See the Song position pointer or Beat position pointer in the second row over encoder 12 and 13. Pressing encoder 12 will switch between beat and spp mode. 
Turning the encoder scrubs/scrolls through the song (like the jog dial on the MCU).
13. (unused in this mode - its "display segment" is occupied by some of the bars/beats display)
14. Loop Length: change the loop length
15. Loop Start: change the loop start position
16. Scroll / Zoom: 
    * In Session mode turning this encoder works like faster Track Left and Track Right (Session group) buttons, scrolling the "track selection" through the 
available tracks in the Session 'left' or 'right' showing the track name of the current selection as it goes. This scrolling can jump selected tracks by turning the 
knob faster.  If your session has a lot of tracks, you can jump to one end of the track list or the other much more quickly using this knob, than say clicking the Track Right 
button 35 times to select the session's master track.
    * In Arrangement mode this encoder becomes a Scroll/Zoom function for the arrangement window view. While still showing the current track name in lower line.
      * Pressing this encoder button while alt is pressed and the Arrangement view is visible modifies the size of the selected time region "left" by 1
          * otherwise (when alt not pressed) the position of the playback cursor is moved "left" by 1
      * Turning this encoder knob left while alt is pressed and the Arrangement view is visible modifies the size of the selected time region "left" by the "knob increment" value
          * otherwise (when alt not pressed) the position of the playback cursor is moved "left" by the "knob increment" value (faster turn = bigger increment)
      * Turning this encoder knob right while alt is pressed and the Arrangement view is visible modifies the size of the selected time region "right" by the "knob increment" value
          * otherwise (when alt not pressed) the position of the playback cursor is moved "right" by the "knob increment" value
    * [Currently](https://docs.cycling74.com/apiref/lom/application_view/#scroll_view), only the Arranger (and Session) views can be scrolled using this encoder
    * This script never passes direction 'up' or 'down', only 'left' or 'right', so no difference between (C4 activated) scrolling and zooming behavior in Arrangement view.

<img src="images/funcMode_row02.png" alt="C4 detail"/>

17. Metronome: enable/disable
18. Re-enable Automation: If Automation is overwritten (by for example manually changing the track volume on an automated track), the Encoder LED ring 
will be fully lit. Pressing the encoder re-enables automation.
19. Scrub Clip. 
* Turn the encoder left and right to move the playback "needle" back and forth through the "loop length" (arrangement) clip to
set the point where the loop-clip will start playback. The "scrubbed loop" length is always less than or equal to Loop length. 
* Pressing the encoder stops scrubbing.
20. (unused)
21. (unused)
22. Change BPM / Tempo in steps of 0.25
    * This knob alone without modifiers, changes tempo in medium "CC value" sized steps 
    * This knob while shift is pressed, changes tempo in big "CC times 4" sized steps
    * This knob while ctrl is pressed, changes tempo in tiny "divide CC by 64" sized steps

<img src="images/funcMode_row03.png" alt="C4 detail"/>

25. Stop ⏹, 
26. Play ▶,
    * This button alone without modifiers, activates "start playing"
    * This button while shift is pressed, and the song is playing, (also) activates "stop playing"
    * This button while shift is pressed, and the song is not playing, activates "continue playing" (from position of the playback cursor)
    * This button while ctrl is pressed, activates "play selection"
27. Continue (Play from position of the playback cursor)
28. overdub on/off

<p>The Modifiers button group has 4 buttons; Shift, Option, Control, and Alt, and no associated LEDs.</p>

*  In Song Function mode (Modifiers buttons)
    * The Shift button controls behavior described above
    * The Option button controls no behavior
    * The Control button controls behavior described above
    * The Alt button controls behavior described above
<p>The Parameters button group has 4 buttons; Bank ◀ , Bank ▶, Single ◀, and Single ▶, and no associated LEDs.</p>

*  In Song Function mode (Parameter buttons)
    * The "Bank Left" ◀ and "Bank Right" ▶ buttons are not mapped to any behavior.
    * The "Single Left" ◀ and "Single Right" ▶ buttons are not mapped to any behavior.
<p>The Session button group has 4 buttons; Track ◀ , Track ▶, Slot Up 🔼  , and Slot Down 🔽, and no associated LEDs. (and no labeled box around the buttons)</p>

*  In Song Function mode (Session buttons)
    * The "Track Left" ◀ and "Track Right" ▶ buttons shift which Track is currently selected in the Live set
    * The "Slot Up" 🔼 and "Slot Down" 🔽 buttons do not control any behavior


check https://github.com/markusschloesser/MackieC4_P3/issues/65 for current implementation status


* not all plug-ins expose their parameters initially. Here's how to do that manually: [Ableton - expose plug-in parameters](https://help.ableton.com/hc/en-us/articles/209073089-Saving-plug-in-parameter-configurations). 
For m4l devices it is a bit more complicated. For that you need to open the device in maxforlive, go to "Parameters" and set the visibility of the 
parameter you want to "visible and automatable (or something like this) and then store the device. Be careful to not include all parameters as that will 
spam your undo history.

ToDo: clean-up C4 before taking pictures 🙄😇🤪