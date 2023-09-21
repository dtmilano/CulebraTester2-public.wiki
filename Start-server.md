Once you have a device or emulator connected via `adb`, to start CulebraTester2 server you can just copy and paste

```
bash <(curl -sL https://git.io/JT5nc) start-server
```

and the server starts like this


[[images/culebratester2-start-server.gif|width=800px]]


Alternative if you checked out the source you can run

```
./culebratester2 start-server
```

# Connecting multiple devices
If you have multiple devices connected they should use a different port each.

When you start the server you can specify the port number as follows

```
./culebratester2 start-server --local-port 6543
```

and as there are many devices connected you have to choose one from the list to forward the local port you mentioned in the command line (i.e. `6543`) to the remote port on that android device.

See https://stackoverflow.com/a/72313640/236465

Also, there is an example script using multiple devices connected at 
[battery-status-multi-device](https://github.com/dtmilano/AndroidViewClient/blob/master/examples/helper/battery-status-multi-device).