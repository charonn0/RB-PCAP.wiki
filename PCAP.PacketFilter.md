# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).PacketFilter

## Class Declaration
```realbasic
 Global Class PacketFilter
```

## Remarks
This class is GUI-friendly threaded packet capture loop. Packets are retrieved on a worker thread, buffered in memory, and then passed to the `PacketArrived` event on the main event loop. Simply drop a `PacketFilter` onto a window in the IDE, set its `Source` property and then call the `Start()` method.

## Events
* [EOF](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.EOF)
* [PacketArrived](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.PacketArrived)

## Methods
* [Constructor](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.Constructor)
* [CreateFilter](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.CreateFilter)
* [Pause](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.Pause)
* [Start](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.Start)
* [Stop](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.Stop)

## Properties
* [CurrentFilter As PCAP.Filter](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.CurrentFilter)
* [IsRunning As Boolean](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.IsRunning)
* [Priority As Integer](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.Priority)
* [Source As PCAP.Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.Source)
