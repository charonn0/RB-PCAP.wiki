# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).LinkType

## Enum Declaration
```vbnet
Protected Enum LinkType
  NULL=0
  ETHERNET=1
  AX25=3
  IEEE_805_5=6
  ARCNET_BSD=7
  SLIP=8
  PPP=9
  FDDI=10
  PPP_HDLC=50
  PPP_ETHER=51
  ATM_RFC1483=100
  RAW=101
  C_HDLC=104
  IEEE_802_11=105
  FRELAY=107
  LOOPBACK=108
  LINUX_SLL=113
  LTALK=114
  PFLOG=117
  IEEE802_11_PRISM=119
  IP_OVER_FC=122
  SUNATM=123
  IEEE_802_11_RADIOTAP=127
  ARCNET_LINUX=129
```

## Remarks
Used in the [Capture](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle) class to identify the type of physical connection the Capture came from (e.g. Ethernet vs. wifi).