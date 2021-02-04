Using the options --start and --end you can select a fraction of duration inside the log that should be rendered.
This way you dont have to modify the log before rendering if you want a fraction of it or if you want to split the render in multiple pieces.
All the described ways can be mix and matched and work for both start and end options.

# Using relative times
The most convenient way for specifying time durations because it describes a time delta.
For example, lets say you want to skip the first 5 minutes and 10 seconds of the log, then just using a value "5m10s" for --start is enough.

Full format:

```
XhXmXsXXXX
```

> Example: **1h2m3s100** defines a offset of 1 hour 2 minutes 3 seconds and 100ms

You can specify just portions like **1h** or **1m** without specifying the rest.

# Using absolute timestamps
This method refer to the timestamps inside the log

You can specify the time for start or end in the format

```
hour:minute:second.miliseconds
```

> Example: **12/12/2021 12:12:12**

# Using absolute datetimestamps

This method refer to the timestamps inside the log
You can specify the exact date and time for start or end in the format
```
day/month/year hour:minute:second.miliseconds
```

> Example: **12/12/2021 12:12:12**
