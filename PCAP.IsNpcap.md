# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).IsNpcap

## Method signature
```realbasic
 Protected Function IsNpcap() As Boolean
```
## Return value
Returns `True` if we're using Npcap instead of Wpcap.

## Remarks
[Npcap](https://nmap.org/npcap/) is an updated fork of the unmaintained [Wpcap](https://www.winpcap.org/) project. One, the other, or both may be installed on any given system. If the `PCAP.USE_NPCAP` constant is set to `True` (the default), we'll prefer Npcap over Wpcap when both are installed. 

If Npcap was installed in "WinPcap API-compatible Mode" then this method may return `False` even if we really are using Npcap.