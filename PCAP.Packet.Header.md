# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Packet](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Packet).pcap_pkthdr

##Method signature
```vbnet
 Function Header() As pcap_pkthdr
```

##Return value
The PCAP packet header for the packet. This method is only available within the scope of the PCAP module. External code should use the other methods of this class to access header data.