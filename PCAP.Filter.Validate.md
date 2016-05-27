# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Filter](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Filter).Validate

##Method signature
```vbnet
  Shared Function Validate(Expression As String, Optional ActiveCapture As PCAP.Capture) As PCAP.Filter
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|Expression|String|A BPF filter expression|
|ActiveCapture|Capture|Optional. If specified, an instance of Capture, representing either a live device or a dump file|


##Remarks
Returns a compiled filter program for the [high level filtering expression](https://www.winpcap.org/docs/docs_40_2/html/group__language.html) given as the first parameter. If the program did not compile successfully then this method returns `Nil`. Check [Filter.LastCompileError](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Filter.LastCompileError) if this method returns `Nil`.
