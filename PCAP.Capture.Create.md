# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture).Create

##Method signature
```vbnet
 Shared Function Create(CaptureDevice As PCAP.Adaptor, SnapLength As Integer = PCAP.MAX_SNAP_LENGTH, TimeOut As Integer = 1000, Flags As Integer = 0) As PCAP.Capture
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|CaptureDevice|[Adaptor](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Adaptor)|The network device to capture on|
|SnapLength|Integer|Optional. If specified, the maximum number of bytes per packet to capture|
|Timeout|Integer|Optional. If specified, the maximum number of milliseconds to wait for a packet to arrive.|
|Flags|Integer|Optional. If specified, the PCAP flags to open the capture with|

##Return value
A reference to a [Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture) object, or Nil on error.

##Remarks
This method opens a network adaptor for capturing. For GUI applications that need to remain responsive, pass a lower value as the timeout parameter. 50MS is a good balance between GUI responsiveness and CPU load.