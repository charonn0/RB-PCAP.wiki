# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[DumpFile](https://github.com/charonn0/RB-PCAP/wiki/PCAP.DumpFile).Create

## Method signature
```realbasic
  Shared Function Create(ActiveCapture As PCAP.Capture, DumpTo As FolderItem) As PCAP.DumpFile
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ActiveCapture|[Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture)|The packet capture to dump packets from.|
|DumpTo|FolderItem|A local file path to save the packets to.|

## Return value
A reference to a [DumpFile](https://github.com/charonn0/RB-PCAP/wiki/PCAP.DumpFile) object, or Nil on error.

## Remarks
This method creates a new PCAP file.