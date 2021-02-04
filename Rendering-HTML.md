# Usage

```
twitch_log_renderer html --database .\emotes.db --channel chanel_name --input .\log.json --output test.html
```

# Templates
Only general customization is the template on which the log messages are being placed on. It should be a html file with the text ```$content``` in it. That value will be replace with the rendered contents of the log.
You can find the default template inside the repository at [twitch_log_renderer/assets/html_render_template.html](https://github.com/Bloodb0ne/twitch_log_renderer/blob/master/twitch_log_renderer/assets/html_render_template.html)

This should cover most of the customizations available.

# Options

**--template_path**

> Path to your custom html template

# General Options
Thise are options that all the rendering methods shared.

**--database**
> Path to the emote database file

**--channel**

> Name/s of the channel that is being rendered ( this is used as a reference to what emotes/badges should be loaded )

**--input**

>Path to the log file that is being rendered

**--output**

> Path to the output file ( the path should be writable so the file can be created )

**--start**

> Starting time from where we should render the log, more information on specifying time [here](#here)

**--end**

> At what time we should stop rendering messages

**--include_timestamps**

> Adding this option determines if timestamps should be rendered before the chat messages 

**--timestamp_format**

> A string describing how should the timestamp be formatted, default value is "[%H:%M]". the format string information can be found [here](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes)

**--include_badges**

> Determines if badges should be included

**--emote_overrride**

> *NOT IMPLEMENTED*

**--config**

> A path to a configuration file that contains a set of the already shown options for easy reuse. Detailed information about the config file [here](#config_file)