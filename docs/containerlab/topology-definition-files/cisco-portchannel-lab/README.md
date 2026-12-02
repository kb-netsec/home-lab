This lab is set up for practicing adding trunk links to port-channels, trunking VLANs, breaking port-channels intentionally and fixing them upstream. 

There is a test host connected to the IDF switch so you can pop a shell on it and watch traffic as you test. You can do this with 

```
docker exec -it clab-cisco-portchannel-lab-TEST-HOST sh
```

Currently BDF and IDF have two trunk links. VLAN 4 represents an existing management network, VLAN 50 an existing LAN network, and VLAN 60 a new LAN. To start, try adding the trunk links to the port-channel. Test what happens when you accidentally add an allowed VLAN on a channel member instead of the port-channel interface. Do this upstream and downstream. Break it and fix it. Learn port-channeling.
