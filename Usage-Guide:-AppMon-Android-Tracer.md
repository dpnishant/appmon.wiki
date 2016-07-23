* Open a Terminal and type `cd appmon/tracer` and next when you type `python appmon_androidTracer.py`, you shall see the following help message.

```
usage: appmon_androidTracer.py [-h] [-a APP_NAME] [-c CLASS_NAME]
                               [-m METHOD_NAME] [-v]

optional arguments:
  -h, --help      show this help message and exit
  -a APP_NAME     Process Name; Accepts "com.twitter.android"
  -c CLASS_NAME   Class Name; Example: "OpenSSL*SHA*"
  -m METHOD_NAME  Method Name; Example: "digest"; NOTE: Wildcard pattern is
                  *NOT* supported
  -v              show program's version number and exit
```

* `-a` argument: You can the list of process names (bundle IDs) of a USB connected Android device by either running `python appmon.py -ls 1` or `frida-ps -U` and then choose the process name you want to run the tracer against

* `-c` argument: You can find a class name from the android developer documentation, you can provide the class name with wildcard pattern. NOTE: Regex is not supported

* `-m` argument: The exact method name you want to trace, this is *case-sensitive* and *does not* accept wildcard/regex patterns.

* If still not sure, watch the [Tutorial Video](https://www.youtube.com/watch?v=v43lvPH8D0E) here