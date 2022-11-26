# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Packet](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Packet).Operator_Compare

## Method signature
```realbasic
Function Operator_Compare(FilterProgram As PCAP.Filter) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|FilterProgram|[Filter](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Filter)|A BPF filter program|

## Return value
Returns `0` if the packet would have been captured under the specified filter, or `-1` if not.

## Remarks
This method overloads the comparison operator (=) allowing direct comparisons between a packet and a filter. 

## See also
* [Capture.CurrentFilter](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture.CurrentFilter)