These configuration names apply to both registry and portable modes.

* `ScriptFile`: Required string. Path to the script file.
* `LogFile`: Optional string. Path to the log file. Default: no log.
* `InputFormat_XXX`: Optional boolean. Whether to allow input format XXX during media type negotiation. For example, "`InputFormat_P010` = false" disables P010 for input. Default: all are enabled.
* `RemoteControl`: Optional boolean. Whether to activate the remote control feature. Default: disabled.
* `MinExtraSourceBuffer`: Optional integer: Minimum extra number of source samples for buffering. Default: 0.
* `MaxExtraSourceBuffer`: Optional integer: Maximum extra number of source samples for buffering. Default: 15.
