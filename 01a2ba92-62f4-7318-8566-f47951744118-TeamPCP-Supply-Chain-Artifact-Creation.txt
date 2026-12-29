#event_simpleName=/Written$/   // assumed
| TargetFileName=/(\.pth|_adlrt\.py|\.cache[\/\\]\.adl([\/\\]|$))/i
| table([@timestamp, ComputerName, #event_simpleName, TargetFileName, ContextProcessId], limit=1000)