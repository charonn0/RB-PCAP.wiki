# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).Filter

##Class Declaration
```vbnet
 Public Class Filter
```

##Remarks
This class represents a compiled filter program generated from a [high level filtering expression](https://www.winpcap.org/docs/docs_40_2/html/group__language.html). It is used by the driver to decide which packets will be received by a [Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture). 

A `Capture` instance may only use one filter program at a time. Changing the current filter affects all subsequently received packets, but does not affect packets already captured by the driver under the previous filter (if any).

##Example
This example creates a `Capture` that only receives TCP packets arriving on port 80:

```vbnet
  Dim cap As PCAP.Capture = PCAP.BeginCapture(PCAP.GetCaptureDevice(0))
  Dim fp As PCAP.Filter = PCAP.Filter.Compile("tcp and port 80", cap)
  If fp <> Nil Then
    cap.CurrentFilter = fp
  Else
    Call MsgBox(fp.LastCompileError, 16, "Filter compile error")
  End If
```

##Methods
* [Expression](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Filter.Expression)
* [Handle](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Filter.Handle)
* [IsOptimized](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Filter.IsOptimized)

##Shared methods
* [Compile](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Filter.Compile)
* [LastCompileError](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Filter.LastCompileError)