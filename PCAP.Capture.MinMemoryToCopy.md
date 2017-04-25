# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture).MinMemoryToCopy

## Property declaration
```vbnet
 Dim MinMemoryToCopy As Boolean
```
## Remarks
Changes the minimum amount of data in the kernel buffer that causes a [ReadNext](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture.ReadNext) to return (unless the timeout expires). If size is large, the kernel is forced to wait the arrival of several packets before copying the data to the user. This guarantees a low number of system calls, i.e. low processor usage, and is a good setting for applications like packet-sniffers and protocol analyzers. Vice versa, in presence of a small value for this variable, the kernel will copy the packets as soon as the application is ready to receive them. This is useful for real time applications that need the best responsiveness from the kernel. 

The default value is 16000 bytes.