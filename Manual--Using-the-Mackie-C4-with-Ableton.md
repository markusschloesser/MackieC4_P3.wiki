

# What can you do with the script and the Mackie C4 in Ableton (aka the manual).
At the moment the script supports 4 Assignment modes, or Layers, controlled by the 4 buttons in the Assignment "button group" at the bottom of the C4
* The Marker button activates "user" mode
    * User mode has no associated remote script functionality like the other three modes unless
[this 32 step sequencer Max project](https://github.com/BilldarBagdar/C4Device_32StepSequencer) is running and connected over midi.  See the sequencer repository 
ReadMe for details on how to wire up your midi connections and use the sequencer together with this remote script. Then "user mode" is "sequencer mode".
    * In default "User mode" all you can do is exit and go back to whatever other mode was active before entering User mode
        * to exit User mode press and hold the Marker button, then Press the Lock button (then release both)
        * to exit any other mode, just activate another mode
        * User mode is the only mode that will let the C4's LCD backlights "timeout" from inactivity and shut off (until activity resumes).
* The Track button activates "track devices" mode
* The Chan Strip button activate "track channel strip" mode
* The Function button activates "song function" mode

## "Track- Channel Strip" mode 
<p>Shows mixer channel strip level details about the current "selected" track like track name, volume and pan settings, currently loaded devices, and the available 
sends on that track.
</p>

[//]: # (![PXL_20220925_203224445]&#40;https://user-images.githubusercontent.com/59286549/192164427-68eeca4d-ff81-42f4-be75-41a93a5b01de.jpg&#41;)


In Track - Channel Strip mode:
<p>The top LCD screen shows the selected Track Name and selected Device Name (if any devices)</p>
<img src="images/chstMode_row00.jpg" alt="C4 detail"/>

* If a Track has special status such as being frozen or grouped, the status will appear
<p>The encoders in the top row of encoders (1 - 8) are only mapped to behavior in certain circumstances</p>

* If a selected Track is a Group Track or grouped Track (you can't Group Return Tracks), you can open/close the Group by pressing the encoder (button) under "fold/unfold" 
in the top LCD (encoder 4)
* If a selected Track is a nested Group Track, "fold/unfold" works the same way for the nested group and nested-group tracks
* If a selected Track has more than 8 devices in its "device chain", you can navigate which bank of 8 devices is shown in the upper-middle LCD by pressing the encoder 
button(s) under "DeviceBank>>" in the top LCD. (encoders 7 and 8)
   * in the Parameter button group at the bottom of the C4
        * The "Bank Left" ◀ and "Bank Right" ▶ buttons  are also mapped to "device bank navigation"
        * The "Single Left" ◀ and "Single Right" ▶ buttons decrement and increment the value of the last device parameter that changed (if any) see the Control Buttons 
section below for more details. These two buttons are the only way you can change a device parameter's value from the C4 while in Channel Strip mode (except enable/disable, 
see below)
<p>The next LCD down, middle screen 1, displays banks of up to 8 devices at a time in the "device list" of the selected Track.</p>
<img src="images/chstMode_row01.jpg" alt="C4 detail"/>

* "Racked devices" on the selected Track can be expanded or collapsed by pressing and holding the Control + Alt modifier button combo when you expand/collapse a Group or
when the "selected Track" changes (because Track left or Track Right button was pressed, for example)
    * The flattened "device chain" that will display here is limited to "one level" of chain nesting.  The default 505 Drum rack "Instrument", for example, will expand to 
traverse all 16 pads, but the Drum rack's inner "Device Chain Rack" does not expand, one click moves to the next device (the Drum rack's Reverb device)
<p>The row of encoders below this LCD (9 - 16), middle row 1, controls two options for the device named on the 6 character segment of screen above the encoder</p>

* Twist the "device" encoder knob 
    * right to activate the device  (righty tighty == ON, lefty loosey == OFF)
    * left to deactivate the device
* Press the encoder button to select the device (move the "blue hand" to this device in Live) and change the script mode to "Track Device" mode (on the C4)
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
    * If a "crossfade-able" track is selected: (a track that outputs audio not midi)
        * press to cycle activating/including the track in crossfader "group A" or "group B" (or None)
    * If the master Track is selected
        * turn left for "more A" from the crossfader output
        * turn right for "more B" from the crossfader output
        * press for (centered) "equal A and B" from the crossfader output
        * Hold Alt and press for "more cowbell" from the crossfader output (joke)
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
all display updates (like the song position display) occur at full speed, also by default when the song is not playing, and all Split LEDs are OFF.  
As each Split LED turns ON in sequence, the LCDs get updated fewer and fewer times every second.  When all 3 Split LEDs are ON, text doesn't scroll at all.
Full speed Live display updates occur 10 times per second.
* The Lock button controls Live's "lock to device" feature for remote scripts. Normally the C4 display follows the selected device and the selected Track.  But when you 
"lock to device" the C4 will stop following selected Track and Device changes until you "unlock from device" and go back to normal device and Track selection following.  
This locking feature is more useful in Track - Devices mode where 24 encoders are dedicated to the first 24 "device parameters" of the locked device.  See below
* The Spot Erase button is a toggle for LCD text scrolling, ON by default. 

<p>(TLDR, under the hood details) The midi messages that light up the C4 display (the LCDs, LEDRings, and button LEDs) are either dispatched on a regular "refresh" schedule 
10 times per second, dispatched only when displayed data changes and needs updating, or a combination of the two dispatch styles.  The options are controlled by the 
Split button state.  The default state behavior is no Split button LEDs lit where the display update midi messages are regularly sent every 100 ms, and nothing else 
happens when displayed data changes.  As 1 and 2 Split LEDs are lit, more delay is added between each regularly sent "display update" and the C4 display is also 
updated (once) whenever displayed data changes.  After/When all 3 Split button LEDs are lit NO regularly scheduled "display update" messages are sent to the C4 and the display 
is only updated when displayed data changes.  <b>The ONLY clean running Split button setting is the default when no Split LEDs are lit so ONLY scheduled display updates 
occur at a steady rate of 10 times per second and no faster (or slower).</b>  If any Split button LEDs are lit, it's possible this script can overflow Live's 
"midi data buffer" by trying to send midi message data faster than the midi data bandwidth allows (and/or than the C4's processing speed allows).  Changing selected tracks 
"too fast" for example, will "cache" all the excess display data flow and bog everything down until the message backup clears.  The gist of the story is this script is derived 
from (or was modeled after) an "original" MackieControl script which inherits from object and not ControlSurface. It seems, this script can only inherit from object 
AND safely avoid overloading the midi data stream by only using the antiquated "on display update" callback system. A full C4 display update takes about 450 bytes of 
data so the midi data bandwidth alone limits the C4 to less than 12 "display updates" per second.  If this script is also or only updating the "display" when 
"control surface events" occur, midi messages can easily overflow the bandwidth limit and back up the works.  It's generally better to go steady every 100 ms, 
because sometimes events can occur twice that fast or more</p>

<p>The Assignment group has 4 buttons; Marker, Track, Chan Strip, and Function, and 4 LEDs; one for each button as described above.  The buttons in this Assignment
group operate like "radio buttons", selecting one "radio station" automatically unselects any other "selected station".  The exception is the Marker button and 
User mode.  Since the Max sequencer patch takes over the entire C4 display, the only way to exit User mode is a button comibnation, not just a single press. To 
exit user mode Hold the Marker button and Press the Lock button to make the script go back to whatever mode was last in effect before User mode.  To exit any other
script Assignment mode, press any other Assignment mode button</p>

* The Marker button activates "user" mode ("sequencer" mode?)
* The Track button activates "track devices" mode
* The Chan Strip button activate "track channel strip" mode
* The Function button activates "song function" mode
<p>The Modifiers button group has 4 buttons; Shift, Option, Control, and Alt, and no associated LEDs.</p>

*  In Track - Channel Strip mode
    * The Shift button controls 5x to the inc/dec amount added to the last device parameter (of selected device) value that changed
    * The Option button controls 10x to the inc/dec amount added to the last device parameter (of selected device) value that changed
    * The Control button (+ Alt) controls "chain expansion" behavior when selected track changes or groups expand/collapse
    * The Alt button controls inc/dec wrap-around of the last device parameter (of selected device) value that changed  (0 wraps around to 127 if Alt is pressed)
    * The Alt button (+ Control) controls "chain expansion" behavior when selected track changes or groups expand/collapse
<p>The Parameters button group has 4 buttons; Bank ◀ , Bank ▶, Single ◀, and Single ▶, and no associated LEDs.</p>

*  In Track - Channel Strip mode
    * The "Bank Left" ◀ and "Bank Right" ▶ buttons  are mapped to "device bank navigation". They are only functional if a track has more than 8 devices.
    * The "Single Left" ◀ and "Single Right" ▶ buttons apply an increment/decrement step value to the current value of the last param that changed on the selected device
<p>The Session button group has 4 buttons; Track ◀ , Track ▶, Slot Up 🔼  , and Slot Down 🔽, and no associated LEDs. (and no labeled box around the buttons)</p>

*  In Track - Channel Strip mode
    * The "Track Left" ◀ and "Track Right" ▶ buttons shift which Track is currently selected in the Live set
        * Holding down BOTH Control and Alt modifier buttons when changing track will toggle the current script "device chain expand/collapse" behavior
          * When "expanded" and you "Slot Up" (or Down) the "next" device selection will traverse the pads and devices in a Drum rack Instrument, for example 
          * When "collapsed" and you "Slot Up" (or down) the "next" device selection will go directly to the next listed device, will not traverse "inside" a Drum rack 
Instrument
     * The "Slot Up" and "Slot Down" buttons allow "selected device navigation"
        * You can change the "selected device" on the "selected Track" by one position left or right in the device list on screen with each button press
          * these Slot buttons move the "blue hand" in Live to left or right neighboring devices in the track's device list (if any)



## "Track - Device" mode  
[//]: # (![PXL_20220925_203311286]&#40;https://user-images.githubusercontent.com/59286549/192164514-4fb2979a-a5cc-4dd6-9f2d-098e85bdd9b6.jpg&#41;)
In Track - Device mode:
<p>The top LCD screen shows the selected Track Name and selected Device Name (if any devices) and its position in the current device chain</p>
<img src="images/trakMode_row00.jpg" alt="C4 detail"/>

* If a Track has special status such as being frozen or grouped, the status will appear
    * If a Track is frozen, selected device parameter names and values will appear on these C4 screens but the values cannot be edited, because the track is frozen
<p>The top row of encoders is only mapped to behavior in certain circumstances (same as Track - Channel Strip mode)</p>

* If a selected Track is a Group Track or normal grouped Track, you can open/close the Group by pressing the encoder (button) under "fold/unfold" in the top LCD
* If a selected Track is a nested Group Track, "fold/unfold" works the same way for the nested group and nested-group tracks
* If a selected device (on this Track) has more than 24 parameters exposed to remote control, you can navigate which 3 banks of 8 parameters is shown in the 
lower three LCD screens in this mode by pressing the encoder button(s) under "ParamsBank>>" in the top LCD.
    * in the Parameter and Session button groups at the bottom of the C4
        * The "Bank Left" ◀ and "Bank Right" ▶ buttons are also mapped to device "parameter bank navigation".
          * These buttons only "work" if the selected device exposes more than 24 parameters to remote script midi mapping (if the device has 
          more than one bank of parameters to navigate)
        * The Slot Up 🔼, and Slot Down 🔽 buttons allow "selected device navigation"
          * Slot Up advances which of the devices in the track's device list is currently selected, if any (device selection shifts right in Live)
          * Slot Down rolls back which of the devices in the track's device list is currently selected, if any (device selection shifts left in Live)
        * The "Single Left" ◀ and "Single Right" ▶ buttons allow inc/dec of the "last device parameter value that changed"
          * Inc/Dec stops responding at boundary values 0 and 127 (or 1.0) 
            * unless Alt is held which allows, for example, Dec at 0 to wrap around to 127 (or 1.0)
          * Hold down "Single Left or Right" button for continuous inc/dec steps
          * Increase inc/dec size 5x by holding Shift when you press "Single Left or Right"
          * Increase inc/dec size 10x by holding Option when you press "Single Left or Right"

<p>The next 3 LCDs down, middle screen 1, middle screen 2, and the bottom screen show banks of up to 8 parameters of the selected device on the selected Track.</p>
<img src="images/trakMode_row01.jpg" alt="C4 detail"/>

* The number of characters per parameter name or value shown above each encoder is limited to 6 characters.  If the parameter name or value is longer 
than 6 characters, the text will scroll through the 6 available "display segment" positions in turn.
* all "device parameters" (exposed to remote control) of the selected Device are available for banking and display in these LCDs

  
<img src="images/trakMode_row02.jpg" alt="C4 detail"/>
<p>The 3 rows of encoders under each screen, middle row 1, middle row 2, and the bottom row control two options for the device named on the LCD screen above the encoder</p>

* Turn the encoder knob
    * left (CCW) to decrease the parameter's value
    * right (CW) to increase the parameter's value
    * faster twisting equals accelerating increment values sent. The first click sends value 1 and the fastest accelerated click sends value 20 (which moves a 
  value from 20 to 120 in five clicks) So the most difficult twist to execute is any middle speed where each click sends a value between 2 and 8, say.
* Press the encoder button to jump the parameter's value to its default value (if any)

<img src="images/trakMode_controls.jpg" alt="C4 detail"/>

<p>The Modifiers button group has 4 buttons; Shift, Option, Control, and Alt, and no associated LEDs.</p>

*  In Track - Device mode
    * The Shift button controls 5x to the inc/dec amount added to the last device parameter (of selected device) value that changed
    * The Option button controls 10x to the inc/dec amount added to the last device parameter (of selected device) value that changed
    * The Control button (+ Alt) controls "chain expansion" behavior when selected track changes or groups expand/collapse
    * The Alt button controls inc/dec wrap-around of the last device parameter (of selected device) value that changed  (0 wraps around to 127 if Alt is pressed)
    * The Alt button (+ Control) controls "chain expansion" behavior when selected track changes or groups expand/collapse
<p>The Parameters button group has 4 buttons; Bank ◀ , Bank ▶, Single ◀, and Single ▶, and no associated LEDs.</p>

*  In Track - Device mode
    * The "Bank Left" ◀ and "Bank Right" ▶ buttons are mapped to "parameter bank navigation".
    * The "Single Left" ◀ and "Single Right" ▶ buttons increment or decrement the value of the device's "last changed parameter" by +/- 1 (or 0.01)
      * inc/decrementation stops at parameter min and max values (0 and 1.0) or (0 and 127)
        * These three modifier options are mutually exclusive (like radio buttons, one station at a time)
          * Hold Alt and press Single button (while on a boundary value like 0) to "wrap around" to the other boundary value
          * Hold Shift and press Single button for 5x inc/decrements
          * Hold Option and press Single button for 10x inc/decrements
        * Hold Single button for "continuous" inc/decrements (roughly every 300 milliseconds) until you release the Single button
        * * You can only do "wrap around" inc/decrements by 1x steps
        
<p>The Session button group has 4 buttons; Track ◀ , Track ▶, Slot Up 🔼  , and Slot Down 🔽, and no associated LEDs. (and no labeled box around the buttons)</p>

*  In Track - Device mode
    * The "Track Left" ◀ and "Track Right" ▶ buttons shift which Track is currently selected in the Live set
      * Left == Left in Live Session view  
      * Left == Up in Live Arrangement view
    * The "Slot Up" 🔼 and "Slot Down" 🔽 buttons shift which Device in the selected Track's device list is currently selected in the Live set
      * You can move the "blue hand" Up (right) or Down (left) the "selected track's" device list (if any devices on selected track)


## "Function" mode 
This is for Song or Global controls. Currently, 20 of 32 encoders control various song level parameters. 

[//]: # (![image]&#40;https://user-images.githubusercontent.com/59286549/217972433-71813713-4fa9-4395-b317-6f9090b86949.png&#41;)

In Song Function mode:
<p>The top LCD screen shows the first 8 global controls. These are all binary controls unless noted.</p>
<img src="images/funcMode_row00.png" alt="C4 detail"/>
<p>The top row of encoders is always mapped to behavior in this mode (the led rings around each encoder will light up, if there's something you can 
do or if something is enabled).</p>

* For the encoder under each control name on the screen above:
    * left for OFF (or closed, or don't un-whatever, etc., remove the jar lid - lefty loosey)
    * right for ON (or open, or un-whatever, etc., seal the jar lid - righty tighty)
    * press for control-state toggle to (ON or OFF)
* For the "back 2 arrangement" control (encoder 8 above), just as in Live, the result is a one way trip. (Until you override the arrangement again as 
usual in session view).  You can't "return toggle" (back 2 session) by pressing the same encoder button again like you can with encoder 4, the "view" toggle 
between session and arrangement view (like TAB on computer keypad).  "back 2 arrangement" can have a LOT more impact than just changing the view to Arrangement.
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
    * What to undo/redo only appears in the LCD over the encoder in limited circumstances and for a limited time because this isn't a canonical 
    remote script undo/redo implementation (which is a v2/v3 framework thing).  You (and Live) know what you are un/redoing, the script just 
    can't always write that data to the LCD accurately, so it only populates that text when while it's reasonably expected to be accurate.
11. unarm all Tracks (if any Tracks are armed for recording, the Encoder LED ring will be fully lit)
12. encoder 12:
    * Press: to toggle the Song position pointer (spp) or Beat position pointer (bpp) display (in the second row over encoder 12 and 13) between bpp and spp mode. 
    * Turn: to scrub/scroll through the song (like the jog dial on the MCU).
      * Turn + Hold Shift: to scrub/scroll by larger values
13. (unused in this mode - its "display segment" is occupied by some of the bars/beats display)
14. Loop Length: change the (global) loop length (not any clip's loop length)
15. Loop Start: change the (global) loop start position (not any clip's start position)
16. Scroll / Zoom: 
    * In Live's Session view turning this encoder works like faster Track Left and Track Right (Session group) buttons, scrolling the "track selection" through the 
    available tracks in the Live set 'left' or 'right' (in Session view) showing the track name of the current selection in the lower line of the LCD. Scrolling can jump 
    selected tracks faster by turning the knob faster.  If your set has a lot of tracks, you can jump from one end of the track list to the other much more quickly 
    using this knob, than say clicking the Track Right button 35 times to move the selected track from 1 to Main, say.
    * In Live's Arrangement view this encoder becomes a Scroll/Zoom function for the arrangement window view. While still showing the current track name in lower line.
      * Pressing this encoder button while alt is pressed and the Arrangement view is visible modifies the _size of the selected time region_ "left" by 1
          * otherwise (when alt not pressed) the _position of the playback cursor_ is moved "left" by 1
      * Turning this encoder knob left while alt is pressed and the Arrangement view is visible modifies the _size of the selected time region_ "left" by the "knob increment" value
          * otherwise (when alt not pressed) the _position of the playback cursor_ is moved "left" by the "knob increment" value (faster turn = bigger increment)
      * Turning this encoder knob right while alt is pressed and the Arrangement view is visible modifies the _size of the selected time region_ "right" by the "knob increment" value
          * otherwise (when alt not pressed) the _position of the playback cursor_ is moved "right" by the "knob increment" value
    * [Currently](https://docs.cycling74.com/apiref/lom/application_view/#scroll_view), only the Arranger (and Session) views can be scrolled using this encoder
    * This script never passes direction 'up' or 'down', only 'left' or 'right', so no difference between (C4 activated) scrolling and zooming behavior in Arrangement view.

<img src="images/funcMode_row02.png" alt="C4 detail"/>

17. Metronome: enable/disable
18. Re-enable Automation: If Automation is overwritten (by for example manually changing the track volume on an automated track), the Encoder LED ring 
will be fully lit. Pressing the encoder re-enables automation.
19. Scrub Clip. 
    * Turn the encoder left and right to move the playback "needle" back and forth through the "loop length" (global loop) clip to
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
    * The Option button controls behavior described above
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