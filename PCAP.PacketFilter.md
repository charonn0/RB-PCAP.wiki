# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).PacketFilter

## Class Declaration
```vbnet
 Global Class PacketFilter
```

## Remarks
This class is a reference implementation of a threaded packet capture loop. Packets are retrieved on a worker thread, buffered in memory, and then passed to the PacketArrived event on the main event loop.

## Events
* [PacketArrived](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.PacketArrived)

## Methods
* [Constructor](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.Constructor)
* [CreateFilter](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.CreateFilter)
* [Pause](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.Pause)
* [Start](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.Start)
* [Stop](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.Stop)

## Properties
* [CurrentFilter As PCAP.Filter](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.CurrentFilter)
* [Priority As Integer](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.Priority)
* [Source As PCAP.Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.Source)
