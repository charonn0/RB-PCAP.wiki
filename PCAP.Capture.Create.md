# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture).Create

## Method signature
```realbasic
 Shared Function Create(CaptureDevice As PCAP.Adaptor, SnapLength As Integer, TimeOut As Integer, Flags As Integer, BufferSize As Integer = -1) As PCAP.Capture
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|CaptureDevice|[Adaptor](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Adaptor)|The network device to capture on|
|SnapLength|Integer|The maximum number of bytes per packet to capture|
|Timeout|Integer|The maximum number of milliseconds to wait for a packet to arrive.|
|Flags|Integer|The PCAP flags to open the capture with|
|BufferSize|Integer|Optional. If specified, the size of the kernel packet buffer in bytes. (defaults to 2MB)|

## Return value
A reference to a [Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture) object, or Nil on error.

## Remarks
This method opens a network adaptor for capturing. For GUI applications that need to remain responsive, pass a lower value as the timeout parameter. 50MS is a good balance between GUI responsiveness and CPU load.

Packets begin accumulating in the kernel buffer immediately once this method returns successfully; use the [ReadNext](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture.ReadNext) method to retrieve them.

## See also
* [PCAP.BeginCapture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.BeginCapture)