# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture).CurrentFilter

## Method signatures
```realbasic
 Function CurrentFilter() As PCAP.Filter
 Sub CurrentFilter(Assigns NewFilterProgram As PCAP.Filter)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|NewFilterProgram|[Filter](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Filter)|The filter to assign|

## Return value
A [Filter](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Filter) object representing the current filter.

## Remarks
Gets and sets the current filter.
