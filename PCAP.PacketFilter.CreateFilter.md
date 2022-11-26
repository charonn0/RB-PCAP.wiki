# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[PacketFilter](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter).CreateFilter

## Method signature
```realbasic
 Function CreateFilter(Expression As String) As PCAP.Filter
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Expression|String|A BPF filter expression|

## Remarks
Constructs a compiled filter program generated from the [high level filtering expression](https://www.winpcap.org/docs/docs_40_2/html/group__language.html) given as the parameter.