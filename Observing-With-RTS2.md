Updated as of June 2020

**Note this page is in the process of being updated and simplified.**
**A version of this simplified instruction manual can be found here, and is being actively edited:**
[Google docs link](https://docs.google.com/document/d/1vqPNbRmc-1qAgISs3Gy-2lv0MY8-TWIClKsU9VOcGUM/edit?usp=sharing)

Please try to have the setup process done roughly 40 min before the start of twilight so that flat fields can potentially be taken.  RTS2 will try to start twilight flats when the sun is a few degrees below the horizon, so a few minutes after sunset.

The start of the night is slightly different now.  Fill the dewar, of course.  At the beginning of the night, make sure to recenter the dome using the box on the south wall.  The only thing you need to manually open is the wind screen, as the dome and mirror cover are now opened on the 'start everything button' which we will describe below.

<!-- If it is the beginning of the night, follow the instructions here to open the telescope:(https://lavinia.as.arizona.edu/~tscopewiki/doku.php?id=public:catalinas:bigelow:kuiper_61:operating_notes#start_of_a_normal_night_of_observing). Make sure to only follow the instructions in the 'Start of a Normal Night of Observing' section, and then return here.  If you must recenter the dome using the box on the south wall, now is a good time to do that (you will still need to initialize the dome after you do this on the Start/Cancel button that comes up after starting up RTS2).
-->

On gerard, if it is logged in as Kuiper 61" Observer, log out.  Log in as user rts2obs using the same password.

On AZCAM computer (bigccd), double click StartMont4K icon, and then select configuration number 2 -- this is the special RTS2 instance of Azcam and please only use this.  Check the Instrument tab, and make sure the 'Enable Instrument' button is clicked.  Also, under Telescope, 'Enable Telescope'. It is essential to do this before starting RTS2. Clicking the Enable Instrument and Telescope buttons tells AzCam to write important keywords (filter, telescope RA/Dec, etc) into the image header.  To put in the header keywords appropriate for RTS2, click on the 'Preferences' button and go to the bottom of the newly opened GUI.  Set the image header file to 'FitsTemplate_mont4k_rts2.txt'.  This will be very necessary on the first night of an ARTN run.


On gerard, simply click on the 'Start Everything' button. A bunch of windows will pop up including the RTS2 home page in the web browser. The web browser takes a couple of minutes to come online.  Log into the RTS2 HOME page with the username/password provided. The RTS2 home page may at first say it cannot connect. Wait a few seconds and hit refresh on the web browser.

![](https://github.com/bjweiner/ARTN/blob/master/operation_screenshots/start_everything.png)

Another window that pops up is a window with Big buttons that say Cancel and Start/End Night. There are also 'Open Mirror Cover' and 'Open Dome' buttons.  You will use the Start/End of Night button to enable the telescope and also turn Auto Dome ON and initialize the dome. First, open the dome with the appropriate button, and then the mirror cover.  Then hit the 'Init Dome' button (this initializes the dome position that you tweaked upstairs).  Then hit Start Night, which takes care of all other telescope and autodome tasks.   Conversely, the End of Night button will turn Auto Dome off, stow the telescope and will disable the telescope (completing all these tasks will take a while).  Also push the Close Mirror Cover and Close Dome buttons at the end of the night.

![](https://github.com/bjweiner/ARTN/blob/master/operation_screenshots/Start_Stop_button.png)

Start the RTS2 system by going to the RTS2 web app and clicking on the 'Hard Off' button and choosing 'on' on the pull down.  If you have gotten started before twilight, everything should work -- biases should start about 10 minutes before evening flats


<!--- Now move back to gerard and your rts2 login there.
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
--->
<!---  
--->

![RTS2 Status Page](https://github.com/bjweiner/ARTN/blob/master/operation_screenshots/RTS2_webapp_home.png)


### Focusing
A decent value to assert at the beginning of the night is 2400. You can adjust focus on the RTS2 home page by entering the desired value in the box next to the "Focus Pos" label. 

We use the script developed by T. E. Pickering. It uses one or more images that are far enough out of focus for stars to clearly be donut-shaped. Note, you cannot run the focus script until the ON dusk button changes to ON night.  If you run the process below before then, RTS2 will not let it happen, and it will do flats plus darks instead.

To use Pickering's script click on the TCS GUI link at the bottom left of the web app. This will open the web based TCS GUI. On the bottom left of this GUI click the on button. You can now enter coordinates by hand. You need to find a field with enough stars in it for the script to work (look here: [Standard stars](http://james.as.arizona.edu/~psmith/61inch/ATLAS/tableA.html)). I find that a field just outside the Milky Way works best. To enter coordinates in the TCS GUI type the RA and Dec in the section labeled "TCS Equatorial Request (Next Position)" then hit enter. You will notice that the next position at the top changes. Then click on the Move Next W/ PEC button in the box on the right. The telescope should start to move. Once the Telescope has arrived take a test image by clicking on the Test Image button on the rts2 web app. If there are sufficient stars (> 10), click the Focus Run button. 

This will take two exposures on both sides of the focus, compute the focus using the Pickering algorithm, and then assert the new focus value.  We recommend taking a 'test image' using the button on the RTS2 status page to check the focus.  Then you are done.  Nice focus!

<!--- RTS2 should take two images and store them on gerard at /home/rts2obs/focus1.fits and /home/rts2obs/focus2.fits. 

To run Pickering's script in a terminal on gerard type 
```
cd ~
source ~/conda/bin/activate
/home/rts2obs/conda/bin/mont4k_focus.py -i focus1.fits  -e focus2.fits
```

Below is a better description of how Pickering's script works. 

In practice +/- 400-600 focus counts is a good compromise between signal-to-noise, crowding, and mitigating effects of seeing. It is run on ``gerard`` as ``/home/rts2obs/conda/bin/mont4k_focus.py`` and its usage is:
```
rts2obs@gerard:~$ /home/rts2obs/conda/bin/mont4k_focus.py --help
usage: mont4k_focus.py [-h] [--intra INTRA [INTRA ...]]
                       [--extra EXTRA [EXTRA ...]]

Script to analyze Kuiper-Mont4K images of out-of-focus stars and calculate
focus corrections.

optional arguments:
  -h, --help            show this help message and exit
  --intra INTRA [INTRA ...], -i INTRA [INTRA ...]
                        Intra-focal FITS images to analyze
  --extra EXTRA [EXTRA ...], -e EXTRA [EXTRA ...]
                        Extra-focal FITS images to analyze
```
While this script does work with a single image, more accurate results are obtained with at least one each of intra and extra focal images. Here is an example of it running with two images:
```
rts2obs@gerard:~$ /home/rts2obs/conda/bin/mont4k_focus.py -i rts2focus0017.fits -e rts2focus0013.fits 
INFO - Averaging focus for 1 intra-focus file:
DEBUG - Got FOCUS=1992 from header for rts2focus0017.fits
INFO - rts2focus0017.fits -- best_focus=2656.8359589536058
INFO - Averaging focus for 1 extra-focus file:
DEBUG - Got FOCUS=3190 from header for rts2focus0013.fits
INFO - rts2focus0013.fits -- best_focus=2608.268535915595
INFO - Median best-focus position = 2632.5522474346003
```
Just using one side of focus or the other tends to overshoot the best-focus, but using images from each side averages that out to produce a more accurate result. Work is ongoing to improve this calibration. This best-focus value can then be set in the RTS2 home page as described above.
--->


### Putting Objects in the Queue

Phil Daly has now developed the [ARTN Observer Request Portal (AORP)](https://scopenet.as.arizona.edu/orp/login).

The easiest thing to do is to go there and register an account.  From there, one can put objects directly in the queue via a web form, or by using a file upload.  Here is an example of a viable file upload for the current version of AORP: [here.](https://github.com/bjweiner/ARTN/blob/master/AORP_upload/aztec_objects.csv)

Now, as the observer, it is your job to take things from AORP, and send them to the queue.  Bring up the AORP web site and login as an administrator.  The username and password are on the white board in red marker.  Once logged in, click on 'View Observable Request(s)'.  If you are in a pinch, go to 'View All Requests'.  This will display all of the available requests.  Click on the eye to put things in the queue.

<!--- An easy thing to do is read in the SuperLotis queue.  First, click on the 'Queue Manager' tab on the RTS2 Home Page.  Then change to the 'lotisweb.queue' pull down choice, and hit the 'Read Lotis Queue from web' button.

![](https://github.com/bjweiner/ARTN/blob/master/operation_screenshots/Screen%20Shot%202018-09-22%20at%208.22.23%20PM.png)

This will then display all of the objects in the SuperLotis queue.  Again change to the 'lotisweb.queue' pull down choice, and then hit the 'Populate RTS2 Queue' button.  This should then put these objects into the queue, and start observing!  From there, it is always worth going back to the RTS2 Home page and seeing that the queue is filled up, and science images are being taken.

![](https://github.com/bjweiner/ARTN/blob/master/operation_screenshots/Screen%20Shot%202018-09-22%20at%208.31.50%20PM.png)

You can also put targets into the queue 'by hand', but it is a little clunky.  First, click on the Queue Manager tab, and click the 'Edit' button.  A new screen will come up, and you can click on the 'Add New' button.  Fill in the form with the target name and coordinates, and the observations you want.  You can specify multiple filters if you keep clicking update.  You will have to re-fill in the 'Amount' field, but everything still works, just keep going.  Once you are done, click 'Update' a final time.  Click on the Queue Manager in the top right of the page again, and then hit the 'Display' button.  Again, the 'Amount' will be blank.  If this looks alright, just hit the 'Populate RTS2 Queue' button.  Give it a moment, and then you can return to the RTS2 Home page, and watch the magic happen!
--->

## Restarts

Note that if you restart RTS2 to get out of a bad state, you will likely have to reset some variables. If you do a Hard Off and then On from the webpage, you may need to click the After Flats Settings button on the webpage against. If you stop and restart the RTS2 service, you will have to click After Flats, and you also need to reset the focus (F0 > FOC_TAR) to your preferred value.

## Troubleshooting

**What if the ds9 image viewer does not appear during initial dark frames at beginning of night?**

**Answer:** For now this is normal.  Ds9 should start popping up once flats and then science objects get taken.

If your images are coming back with just '512' pixel values: First hit the On button in the RTS2 Home page and go to off.  Wait for the exposure to finish.  And then go over to the AzCam window and hit the Reset button along the left column.  Go back to RTS2 and hit On again and you should be good to go.

## End of night shut down.
Once you are done observing, go to the big Start/Stop button.  Click on 'End of Night', and wait until the telescope has stowed, etc.  Then go to the RTS2 web page and switch from the 'On' to 'Off' state.  Close the mirror cover then dome with the buttons on the 'End of Night' button.  Then you should be done.  Go upstairs and close the mirror cover like a normal night. Fill the dewar, etc. If it is the last night of ARTN observing, log out of the gerard computer.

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