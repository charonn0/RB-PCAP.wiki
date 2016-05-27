# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Filter](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Filter).Compile

##Method signature
```vbnet
 Protected Shared Function Compile(Expression As String, ActiveCapture As PCAP.Capture, Program As MemoryBlock, Optimize As Integer, Netmask As UInt32 = &hffffff) As Boolean
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|Expression|String|A BPF filter expression|
|ActiveCapture|[Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture)|An instance of Capture, representing either a live device or a dump file|
|Program|MemoryBlock|A 8-byte block of memory to hold the compiled program reference|
|Optimize|Integer|If `1` the compiled filter program will be optimized|
|Netmask|UInt32|Optional. If specified, the netmask to apply filtering to|

##Remarks
This method is available only to subclasses of Filter. In most cases you should use the [Filter.Validate](https://github.com/charonn0/RB-PCAP/wiki/PCAP.GetCaptureDevice) method to check a filter expression or construct an instance of this class.

Generates a compiled filter program from the [high level filtering expression](https://www.winpcap.org/docs/docs_40_2/html/group__language.html) given as the first parameter. This method will return `True` if the expression was compiled successfully. Check Filter.LastCompileError if this method returns `False`.
