# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).IsPCAPFile

## Method signature
```realbasic
 Function IsPCAPFile(Extends CaptureFile As FolderItem) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|CaptureFile|FolderItem|The file to be examined.|

## Return value
Returns `True` if the file is probably a valid PCAP file.

## Remarks
This is an extension method; call it on an instance of FolderItem. e.g. `MyFolderItem.IsPCAPFile`.

## See also
* [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[OpenCapture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.OpenCapture)
* [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[IsNpcap](https://github.com/charonn0/RB-PCAP/wiki/PCAP.IsNpcap)