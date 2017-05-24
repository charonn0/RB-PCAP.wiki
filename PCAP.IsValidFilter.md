# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).IsValidFilter

## Method signature
```vbnet
 Protected Function IsValidFilter(Expression As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Expression|String|A [high-level filtering expression](https://www.winpcap.org/docs/docs_40_2/html/group__language.html)|

## Return value
Returns `True` if the `Expression` is a legal packet filter expression. If this method returns `False` you may check [PCAP.Filter.LastCompileError](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Filter.LastCompileError) for details.

Not all legal filter programs are valid for all possible capture sources.

## See also
* [PCAP.Filter.Compile](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Filter.Compile)