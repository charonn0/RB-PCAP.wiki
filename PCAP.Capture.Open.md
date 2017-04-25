# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture).Open

## Method signature
```vbnet
 Shared Function Open(CaptureFile As FolderItem, SnapLength As Integer, Flags As Integer) As PCAP.Capture
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|CaptureFile|FolderItem|The PCAP file to open|
|SnapLen|Integer|The maximum number of bytes per packet to read|
|Flags|Integer|The PCAP flags to open the capture with|

## Return value
A reference to a [Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture) object, or Nil on error.

## Remarks
This method opens a .pcap dump file for reading.

## See also
* [PCAP.OpenCapture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.OpenCapture)
* [DumpFile](https://github.com/charonn0/RB-PCAP/wiki/PCAP.DumpFile)