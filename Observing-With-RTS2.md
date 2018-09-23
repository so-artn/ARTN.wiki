Updated as of Sep 22, 2018

Please try to have the setup process done roughly 40 min before the start of twilight so that flat fields can potentially be taken.

If it is the beginning of the night, follow the instructions here to open the telescope:(https://lavinia.as.arizona.edu/~tscopewiki/doku.php?id=61_tcs_ng_operating_notes#start_of_a_normal_night_of_observing). Make sure to only follow the instructions in the 'Start of a Normal Night of Observing' section, and then return here.  If you must recenter the dome using the box on the south wall, now is a good time to do that.

On gerard, if it is logged in as Kuiper 61" Observer, log out.  Log in as user rts2obs using the same password.

Double click on these icons:
* galilserver
* Safe Telescope Buttons
* INDI server
* xephem -- has been mostly set up as we want it, but do the following:
  * Click “Telescope” in Sky View (under the View tab along the top) window and select INDI panel and do the following:
     * Expand “TCS-NG-INDI”
     * Telemetry ⇒ Connection ⇒ On
     * Telementry ⇒ Actions ⇒ Enable: this enables the telescope, and allows the focus and dome modules to update, as well as allows you to use the paddle on the bottom of the scope.
     * Expand “Dome-NG-INDI”
     * Dome Control ⇒ Connection ⇒ On
     * If you have recentered dome, then “Dome-NG-INDI” ⇒ Dome Actions ⇒ Initialize 
     * “Dome-NG-INDI” ⇒ Dome Actions ⇒ Auto 
     * Expand “FOCUS-NG-INDI”
     * Focus Control ⇒ Connection ⇒ On

On AZCAM computer (bigccd), double click StartMont4K icon, and then select configuration number 2 -- this is the special RTS2 instance of Azcam and please only use this.  Check the Instrument tab, and make sure the 'Enable Instrument' button is clicked.  Also, under Telescope, 'Enable Telescope'. It is essential to do this before starting RTS2. Clicking the Enable Instrument and Telescope buttons tells AzCam to write important keywords (filter, telescope RA/Dec, etc) into the image header.

Now move back to gerard and your rts2 login there.
Four icons have been created to help with rts2 startup, and should be clicked on in this order:
* RTS2 Dataserver -- This will directly start up the RTS2 dataserver.  If this works right, it should allow the data files to be written on gerard and pop up a ds9 that displays each image as it is taken.
* Kill RTS2 -- Makes sure that there are no zombie RTS2's around.
* Shell on Bigpop -- This logs you into bigpop, then:
   * then type (no password should be needed): sudo service rts2 start
   * the filter wheel gets read here and so you should wait for it.
* rts2-mon -- this will start an instance of rts2.  
* RTS2 Web App.  The username and password should be saved for you.
   * Click on the 'HARD OFF evening' button and hit 'on' on the pull down menu.  
   * Wait until the biases and flats are done.
   * Press the After Flat Settings button.  

<!---  ### To start calibrations:
* 30 minutes before flats will start (see below), you should have the dome and telescope open and ready, but rts2-mon should not have control of the telescope while you are in the dome.
* Run rts2-mon to start an instance of rts2
* Select SEL in the left window, then scroll through variables in the right window. Look for "flat_beginning." This will show the time that it will start taking evening flats and a countdown to the time. (Note that "flat_ending" is the time it will start morning flats, not the time that evening flats will end.)
* It can take darks before the start of flats, and also after flats finish (?)
* To activate rts2 control of the telescope: F9 to top menu, move over to States, select On, answer Yes to question. This will move the telescope!  So you do this AFTER you have opened dome and mirror covers, but BEFORE the flat_beginning time.
* From the control room, watch the telescope on the video screen as it starts flats. You can then turn the video camera off."

### RTS2 stuff -- Some useful commands to run and get a queue setup on the 'Shell on Bigpop' window you started above.

```
rts2-queue  ; to check what's in each queue; "plan" is the default queue
rts2-queue --queue plan --clear   ; will clear it.

; also useful:
rts2-targetinfo <id> 
rts2-targetlist 
```

to populate queue from the LOTIS list using Sam's script to parse LOTIS:
```
cd ~rts2obs/readlotis
python read_superlotis.py
```
Answer y to the question about populating.
type rts2-queue to check what is in the queue

To generate a list of targets and RTS2 scripts for them from a simple text file, see the make_newobs.py script at [https://github.com/bjweiner/ARTN/blob/master/scripts/make_newobs.py](https://github.com/bjweiner/ARTN/blob/master/scripts/make_newobs.py)

Some useful commands for
`rts2-mon`
* TAB to switch between panels
* up and down arrows to move between lines
* left and right arrows scroll the panel left/right
* in the upper right panel, hit Enter to edit a line/variable
* F9 to get access to the top line menu 
* Esc to leave the top line menu

Note: there was something funny about the display in the SEL tab. There are
a couple of lines toward the bottom that wrap around and throw off the display 
of where your cursor is vs what variable you are editing.  This affected
"plan_queing". If in doubt, the line of descriptive text and the variable 
choices offered when you hit ENTER are correct when the cursor position is not.

--->

![RTS2 Status Page](https://github.com/bjweiner/ARTN/blob/master/operation_screenshots/RTS2_webapp_home.png)


### Focusing
A decent value to assert at the beginning of the night is 2400, and this is our recommendation until the focus script is fixed (there are currently AZCAM issues).  

[//]: # "Currently focusing still has to be done by hand. Stop RTS2 and go to a star field and 
check focus in the conventional way (take several images stepping the focus control with the
INDI panel and find the best one). Then restart RTS2 control of the telescope."


# 
### Disregard most comments below unless you are in a pinch.
#

### To start night-time observing:
* If you don't already have rts2 running from evening calibrations: F9 to top menu, move over to States, select On, answer Yes to question. This will move the telescope!

If you leave rts2-mon on the EXEC page it will show the current and next
target queue_id and name (eg 1026 and sn2017gup), and the observation start
time and how long it has been on the target.  This is nice for seeing
what it is doing and where it will go next.

If it slews to a target but AzCam doesn't start taking exposures, there
is a failure to communicate with the camera.  To cure this:
* quit rts2-mon: F9 to top menu, System > Exit
* service rts2 status
* look for the PID of the rts2-camd-azcam3 process. If it's not there, find it with
* ps aux | grep azcam 
on bigpop,
* sudo kill -9 <PID>
* ```sudo rts2-camd-azcam3 -i -a 10.30.1.10:2402 -n 10.30.1.2 --wheeldev W0 --focdev F0 --debug```
  (this is in ~rts2obs/resetcam, you don't have permission to sudo that script, but you can copy/paste from it)
* start rts2-mon again and restart the queue. 

The object that was at top of queue may disappear - RTS2 may have removed 
it from the queue once it slews to it and makes it current. You can add it 
back with:
* rts2-queue --queue plan <queue_id>

If things get more wedged, or BIG61 gets hung, you can restart everything
with:

```sudo service rts2 stop
sudo service rts2 start
```

Then restart rts2-mon. You may then need to check and reset queue_only = true,
auto_loop = false, default_auto_loop = false.

Data files seem to be winding up on gerard in ~bigobs/data with a filename
based on yyyymmdd, UT, and queue-id. Unfortunately the name in the FITS 
header is not populated with the target name. I don't know how to specify
the data destination.

plan_queing WESTEAST seemed to work mostly as expected; I'm not 100% sure that
it always observed in strict RA order, but its order was fairly sensible.  
It does understand the telescope limits. When there are objects in the queue that
appear to be skipped or sent to the end of the queue, it may be because of limits.
We had it remove objects when done, so if you run out of objects it will wind up
at the eastmost one, even if low, and may repeat it or hang out, rather than 
doing something like repeating objects that are higher up.

If you want to interrupt an object and skip to the next object, e.g. there is a problem, or the
object is getting to too large airmass, etc, you can use rts2-mon > F9 > States > Off to turn rts2 off,
and then turn it back on again. It will go to the object at the top of the queue, which is the next 
object. "

### To stop things cleanly (also useful for end of night):

If you turn rts2-mon off (hit F9, select States > OFF in top menu) at morning twilight, that will prevent it from taking morning flats.

```
rts2-queue --queue plan --clear
in rts2-mon, States > Off, answer yes
in rts2-mon, System > Exit
sudo service rts2 stop
```

While in rts2-mon, you can select the BIG61 pane and type "park" to
stow the telescope and dome.  Or you can quit and stop RTS2 and 
stow them from the INDI panel.
Finally, disable the telescope from the INDI panel.  
Make sure you quit RTS2 (use the Kill RTS2 button) and disable the telescope so there's no chance
of it waking up and moving things!  Make sure to follow the `End of Night' procedure [here](http://lavinia.as.arizona.edu/~tscopewiki/doku.php?id=kuiper:m4k_operators_notes#end_of_normal_night_of_observing).

### End of RTS2 Run
At the end of the RTS2 run we need to log off the rts2obs account on gerrard and restart bigpop. To restart bigpop simply go to the web page [here](http://bigpop/power/reboot) and click the button.



### Observing script definitions

You can define a new target with `rts2-newtarget` (see below for syntax).  Then, the observing script for a target can be defined by editing a JSON file. See [Observing script definitions](https://github.com/bjweiner/ARTN/wiki/Defining-an-RTS2-observing-script-for-a-target)

### To manually add a target

You can manually add a target by running these commands.  See the make_newobs.py script for how to make a table of targets  and desired exposures, and run that script to add them all.  That script is at [https://github.com/bjweiner/ARTN/blob/master/scripts/make_newobs.py](https://github.com/bjweiner/ARTN/blob/master/scripts/make_newobs.py)

```
rts2-newtarget 
  ; [type stuff including RA, Dec, name, id]
rts-target -c <camera> -s "your script here" <queue_id>    
  ; [to make an observing script for an existing target]
rts2-queue --queue plan <queue_id>    
  ; [to add the target to queue named "plan"]
```

Example: How to add a standard star to the queue:

```
rts2-newtarget  ; [interactive, I didn't figure out the command line yet]
00:54:34 +00:41:05       ;  [RA Dec]
s                        ;  [save]
1100                     ;  [queue id]
Landolt_92_249           ;  [name]

rts2-target -c C0 -s "BIG61.OFFS=(1m,0) filter=2 E 20 filter=2 E 20 filter=3 E 10 filter=3 E 10 filter=1 E 5 filter=1 E 5 filter=4 E 10 filter=4 E 10 filter=0 E 60 filter=0 E 60" 1100
```
   (this order was BVRIU, I think)

Can also try adding moon distance and airmass constraints (this was untested, now believe it works):

```
rts2-target -c C0 --lunarDistance 20: --airmass :2.2 -s "BIG61.OFFS=(1m,0) filter=2 E 20 filter=2 E 20 filter=3 E 10 filter=3 E 10 filter=1 E 5 filter=1 E 5 filter=4 E 10 filter=4 E 10 filter=0 E 60 filter=0 E 60" 1100
```

Add target to queue:

```
rts2-queue --queue plan 1100
```

RTS2 will stick it into the queue according to the order option you have
in plan_queing.