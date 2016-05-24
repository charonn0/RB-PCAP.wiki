# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture).Create

##Method signature
```vbnet
 Shared Function Create(CaptureDevice As PCAP.Adaptor, SnapLength As Integer = PCAP.MAX_SNAP_LENGTH, TimeOut As Integer = 1000, Flags As Integer = 0) As PCAP.Capture
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|CaptureDevice|Adaptor|The network device to capture on|
|SnapLen|Integer|The maximum number of bytes per packet to capture|
|Timeout|Integer|The maximum number of milliseconds to wait for a packet to arrive.|
|Flags|Integer|The PCAP flags to open the capture with|

##Return value
A reference to a [Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture) object, or Nil on error.

##Remarks
This method opens a network adaptor for capturing.