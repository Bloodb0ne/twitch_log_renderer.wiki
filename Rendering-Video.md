# General Use

```
twitch_log_renderer video --database emotes.db --input log.json --output video.mp4 --channel someone
```

# Encoders
All the options for encoders (--encoder) are provided by ffmpeg

Encoders that support transparency

**prores**

> Creates a .mov file encoded in prores 10bit

**qtanim**

> Create a .mov quicktime

**png**

> 

**vp8**

> WEBM encoder

**vp9**

> WEBM encoder

Encoders w\o transparency

**nvenc**

> Creates a .mp4 encoded using NVENC

**h264**

> Creates a .mp4 encoded using H264

**h265**

> Creates a .mp4 encoded using H265

**vp8**

> WEBM encoder

**vp9**

> WEBM encoder

# Using transparency
There are two ways of using transparencies, first one is just using an encoder that supports it and the second way is creating two files. One file is going to be the render and the second video file is just a alpha mask

To create the separate alpha mask file just pass the --transparent option, at the location where your rendered file will be written there will be another file with the same name but ending in **_mask** . That file is also encoded with the same encoder as the normal render.


# Options

**--encoder**

> Defines the encoder that should be used ( defaults h264 )

**--transparent**

> Enables the generation of a separate file containing only the alpha mask ( only for encoders without transparency )

**--height**

> Defines the height of the video frame

**--width**

> Defines the width of the video frame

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

**--fadeout**

> Sets how fast a message fades (value 1 means it instantly fades)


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