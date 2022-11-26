# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture).Constructor

## Method signature
```realbasic
 Protected Sub Constructor(pcap_t As Ptr, Device As PCAP.Adaptor)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|pcap_t|Ptr|A Ptr to a `pcap_t` structure|
|Device|[Adaptor](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Adaptor)|The local network adaptor to capture from. If the capture isn't "live" (i.e. not from an adaptor) then pass `Nil`.|

## Remarks
This method is only available within the scope of the PCAP module. External code must use [Capture.Create](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture.Create) or [Capture.Open](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture.Open) to construct a valid instance of this class.

## See also
* [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[BeginCapture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.BeginCapture)
* [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[OpenCapture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.OpenCapture)