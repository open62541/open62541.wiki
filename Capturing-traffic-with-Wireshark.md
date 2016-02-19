Often it is useful to look into opc ua packets on the wire.

* Download [wireshark](https://www.wireshark.org)
* Enable opc ua filter for port 16664: Edit->Preferences->Protocols->OPC UA->add 16664 to the list of ports
* In the capture screen write "opcua" as a filter to see opc ua packets only
* If you want to sniff from a a server which is on the same computer (localhost) you have to install Npcap on windows systems (https://wiki.wireshark.org/CaptureSetup/Loopback)