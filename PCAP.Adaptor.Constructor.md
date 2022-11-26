# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Adaptor](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Adaptor).Constructor

## Method signature
```realbasic
 Sub Constructor(iface As pcap_if, IfaceIndex As Integer)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|iface|pcap_if|A pcap_if structure.|
|IfaceIndex|Integer|The index of the interface|

## Remarks
This method is only available within the scope of the PCAP module. External code should use the [PCAP.GetCaptureDevice](https://github.com/charonn0/RB-PCAP/wiki/PCAP.GetCaptureDevice) or [Adaptor.GetAdaptor](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Adaptor.GetAdaptor) to construct an instance of this class.
