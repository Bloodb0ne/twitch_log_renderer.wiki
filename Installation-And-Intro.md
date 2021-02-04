# Twitch Log Renderer

First thing to keep in mind is, this tool required and maintains a database with users and emotes. This database holds the data to match emotes, badges, cheermotes so ordinary log files, not ones downloaded from Twitch would have that information. The database file is something you can reuse so the process of downloading you don't have to repeat constantly.

## Installation

You would need Python 3.8+ installed on your machine, the easiest way to do that might be [Anaconda](https://www.anaconda.com/products/individual) or just plain python install from the [Official Site](https://www.python.org/downloads/)
Then you would need to have ``pip`` library but that is included by default in most distributions

After downloading the Release you want from [here](https://github.com/Bloodb0ne/twitch_log_renderer/releases) you get a zip file with a file inside called something like this ```twitch_log_renderer-0.0.4-py3-none-any.whl``` 

Place that just open you preferred command line and do 
```
pip install <path_to_file>
```

Where <path_to_file> is where you extracted the mentioned above file with *.whl* extension.

🥳 Now you are ready to use the tool.


## Starting off

So to start off you can call

```bash
twitch_log_renderer download emotes twitch --globals --database emotes.db
```

This will download twitch global emotes into a database file emotes.db in the directory.

```
twitch_log_renderer download emotes twitch bttv ffz --globals --database emotes.db
```

This will download all global emotes from twitch bttv and ffz.

And last but not least adding and option ```--channel channel_name channel_name2 ...``` will download emotes,badges,cheermotes specific to the channels.
just like this:

```
twitch_log_renderer download emotes twitch bttv ffz --channels twitch cdprojectred --database emotes.db
```

## Downloading Log Files from Twitch VODs
Another useful thing this tool can do is download logs from twitch logs that are ready to use directly 

```
twitch_log_renderer download log <location> --output name_of_file.json
```

The value of <location> is either the url to the vod or the id of the vod thats the number at the end of the url, for example ```https://www.twitch.tv/videos/12345678``` or just ```12345678```

So you will end up with something like this

```
twitch_log_renderer download log https://www.twitch.tv/videos/12345678 --output name_of_file.json
```

Now you have a log file thats usable by the tool, keep in mind that other log files are also accepted by the tool described [here]()




## Actual rendering
This tool offers a lot of options for customization and tweaking, colors, sizes and backgrounds even transparencies can be managed so here you can find more information on each rendering format.

[Image Rendering](https://github.com/Bloodb0ne/twitch_log_renderer/wiki/Rendering-Images-and-GIFs)

[Video Rendering](https://github.com/Bloodb0ne/twitch_log_renderer/wiki/Rendering-Video)

[HTML Rendering](https://github.com/Bloodb0ne/twitch_log_renderer/wiki/Rendering-HTML)



