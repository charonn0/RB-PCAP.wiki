# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Adaptor](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Adaptor).GetAdaptor

## Method signature
```vbnet
 Shared Function GetAdaptor(Index As Integer) As PCAP.Adaptor
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Index|Integer|The index of the device to get. The first device is at `index=0`|

## Return value
A reference to an [Adaptor](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture) object, or Nil on error.

## Remarks
This method is similar to System.GetNetworkInterface, however the indices are incompatible.

## See also
* [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[GetCaptureDevice](https://github.com/charonn0/RB-PCAP/wiki/PCAP.GetCaptureDevice)