If you just want a fixed set of messages in an image this is the way to go, and if those set of message contain animated emotes you can export it as a GIF or a WEBM depending on what you need.

# Logs
You can edit a log file with the messages you want or just use the full log and restrict the duration that needs to be rendered

# Usage
First of because the height of the image/gif/webm is dynamically calculated based on the number of message, dont try to render a whole log to a image.

## Creating a PNG

```
twitch_log_renderer image --database .\emotes.db --channel chanel_name --input .\log.json --encoder png --output test.png
```

## Creating a GIF

```
twitch_log_renderer image --database .\emotes.db --channel chanel_name --input .\log.json --encoder gif --output test.gif
```

## Creating a WEBM

```
twitch_log_renderer image --database .\emotes2.db --channel chanel_name --input .\log.json --encoder vp8 --output test.webm
```

Similar to the video rendering you have two available codes *vp8* and *vp9* that both support transparencies.

# Options

**--width**

> Defines the width of the image, height is determined by the size and amount of messages

**--line_height**

> Height of each line of a message, if the height is smaller than emotes they will overflow

**--image_scale**

>Should we scale the emotes badges and cheermotes, this is a value from 1 to 0, meaning 0.5 will render all images at half the size

**--txt_font**

>Name of the Font you want to use for rendering the text in messages,this should be a name of a font already installed in the system. This tool does not support loading font from a file.

**--txt_color**

>Color of the text of the message. [all available colors and color formats](#colorformats)

**--txt_font_size**

> Size of the font in pixels for rendering the text in messages.

**--tstamp_color**

> Color of the timestamp if it being rendered ofc

**--uname_font**

>Name of the font that should be used for rendering usernames.

**--uname_font_size**

>Size of the font in pixels for rendering usernames

**--bg**

>Overall background Color of the rendered chat,

**--even_bg**

>Background Color of the messages that are with a even number ( each message is numbered by its position in the log )

**--odd_bg**

>Background Color of the messages that are with a odd number ( each message is numbered by its position in the log )

-**-sub_even_bg**

>Background Color of the subscription messages that are with a even number ( each message is numbered by its position in the log )

**--sub_odd_bg**

> Background Color of the subscription messages that are with a odd number ( each message is numbered by its position in the log )

**--highlight_bg_color**

> Background color of highlighted messages ( redeemed with Channel Points )

**--hide_sub_msg**

> Remove sub messages from being rendered, only works in Twitch Log

**--fps**

> Set the framerate when rendering gifs / webms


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