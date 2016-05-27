# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Filter](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Filter).Operator_Convert

##Method signature
```vbnet
 Sub Operator_Convert(Expression As String)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Expression|String|A BPF filter expression|

##Remarks
Constructs a compiled filter program generated from the [high level filtering expression](https://www.winpcap.org/docs/docs_40_2/html/group__language.html) given as the operand. An exception will be raised if the expression is not valid. 

In most cases you should use the [Filter.Compile](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Filter.Compile) method to construct an instance of this class.

Most PCAP operations need a reference to a Capture object. Filters constructed using this method will use a "dead" Capture. This will cause problems if you later try to use the Filter with a different Capture object.