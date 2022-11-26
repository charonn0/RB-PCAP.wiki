# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture).ReadNext

## Method signature
```realbasic
 Function ReadNext() As PCAP.Packet
```

## Return value
A reference to a [Packet](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Packet) object, or Nil if no packets were pending in the kernel buffer and no packets arrived during the read interval.

[By default this method will block](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture.Blocking) until either a packet is received or the timeout period has elapsed. The default timeout period is one second. This interval will not work well in GUI applications; in such cases you should specify a lower timeout period when creating the capture object.