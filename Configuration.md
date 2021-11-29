These configuration names apply to both registry and portable modes.

| Name | Type | Required? | Description | Default |
| ---- | ---- | --------- | ----------- | ------- |
|`ScriptFile` | string | Yes | Path to the script file | `<Empty>` |
|`LogFile` | string | No | Path to the log file | `<Empty>` (no log file) |
|<code>InputFormat_*XXX*</code> | boolean | No | Whether to allow input format *XXX* during media type negotiation. For example, "`InputFormat_P010` = false" disables P010 for input | `true` for all |
|`RemoteControl` | boolean | No | Whether to activate the remote control feature | `false` |
|`MinExtraSrcBuffer` | non-negative integer | No | Minimum extra number of source samples for buffering | 0 |
|`MaxExtraSrcBuffer` | non-negative integer | No | Maximum extra number of source samples for buffering | 15 |
|`ExtraSrcBufferDecStep` | non-negative integer | No | Value to be subtracted from the extra source buffer when over-buffered. Set to 0 to disable buffer shrinking | 1 |
|`ExtraSrcBufferIncStep` | non-negative integer | No | Value to be added to the extra source buffer when under-buffered. Set to 0 to disable buffer expanding | 2 |
