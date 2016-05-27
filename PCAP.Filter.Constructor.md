# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Filter](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Filter).Constructor

##Method signature
```vbnet
 Sub Constructor(Expression As String, ActiveCapture As PCAP.Capture, Optimize As Boolean = False)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Expression|String|A BPF filter expression|
|ActiveCapture|[Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture)|An instance of Capture, representing either a live device or a dump file|
|Optimize|Boolean|If `True` the compiled filter program will be optimized|

##Remarks
Constructs a compiled filter program generated from the [high level filtering expression](https://www.winpcap.org/docs/docs_40_2/html/group__language.html) given as the first parameter. An exception will be raised if the expression is not valid. 

In most cases you should use the [Filter.Validate](https://github.com/charonn0/RB-PCAP/wiki/PCAP.GetCaptureDevice) method to construct an instance of this class.

Most PCAP operations need a reference to a Capture object. If `ActiveCapture` is `Nil` then a new, "dead" Capture is created for you. This might cause problems if you later try to use the Filter with a Capture that has an incompatiblity with dead captures. For best results, always pass a valid Capture.