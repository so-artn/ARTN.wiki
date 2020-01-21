### Source Code

Much of the python code used with RTS2 can be found [here](https://github.com/srswinde/rts2solib/).
Locally you can find rts2solib on bigartn in the path: 
```
/home/rts2obs/git-clones/rts2solib
```
They are executed in /etc/rts2/target
Important RTS2 Scripts are:
1. [test-image](https://github.com/srswinde/rts2solib/blob/py3/scripts/rts2-testimage)
2. [focus script](https://github.com/srswinde/rts2solib/blob/py3/scripts/rts2-focusing)
3. [targetscript.py](https://github.com/srswinde/rts2solib/blob/py3/scripts/targetscript.py)


## Shell On bigartn
```
rts2-targetlist # list all RTS2 targets in DB
rts2-targetinfo <RTS2ID> # list info for target
rts2-queue # see what is in the queue currently
```

## Start button of doom

There is a TK python GUI that contains the start night button and facilities to open the mirror cover and dome. You can find that source [here](https://github.com/so-mops/gui-tools/blob/master/saferts2.py)
