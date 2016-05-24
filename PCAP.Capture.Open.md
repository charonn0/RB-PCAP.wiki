# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture).Open

##Method signature
```vbnet
 Shared Function Open(CaptureFile As FolderItem, SnapLength As Integer = PCAP.MAX_SNAP_LENGTH, Flags As Integer = 0) As PCAP.Capture
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|CaptureFile|FolderItem|The PCAP file to open|
|SnapLen|Integer|Optional. If specified, the maximum number of bytes per packet to read|
|Flags|Integer|Optional. If specified, the PCAP flags to open the capture with|

##Return value
A reference to a [Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture) object, or Nil on error.

##Remarks
This method opens a .pcap dump file for reading.

##See also
* [DumpFile](https://github.com/charonn0/RB-PCAP/wiki/PCAP.DumpFile)