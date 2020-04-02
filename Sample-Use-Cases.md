![pHD ▪ An intelligent manager for HolographicDisplays](https://user-images.githubusercontent.com/17748923/78174761-a2540180-740e-11ea-911b-71d5ffc63910.png)

### Now you see it, now you don't

Show an introductory hologram when a player enters an area a few times,
then hide it.
This might be used in spawn areas to give information about important features.
```
/phd manage intro NTIMES times 3
```

### Look at this

Invoke a flashing hologram to really grab the visual field.
This might be used to mark an especially dangerous area, or some other must-see object.
```
/phd manage demo-holo ALWAYS flashOn 3 flashOff 1
```
![demo-hologram-flash-3](https://user-images.githubusercontent.com/17748923/78304165-efa99f00-74f2-11ea-8cd4-792ef3746add.gif)

### Right this way

Show a hologram to players with appropriate permission;
hide it from players lacking permission.
This might be used in a lobby,
to mark portals only to those with permission to use them.
```
/phd manage gateway-xanadu ALWAYS permission multiverse.access.lobby_xanadu
```

### Step on it

Show a hologram only when a player is "warm".
This might be used as a sort of Easter egg.
```
/phd manage X ALWAYS distance 3 seconds 30 flash 1
```

### Party time

Show a hologram to indicate the start of something big.
This might be used in a lobby,
to mark the start of a special event.
```
/phd manage announce-freeForAll IRLTIME 18:00 distance 20 seconds 60
```