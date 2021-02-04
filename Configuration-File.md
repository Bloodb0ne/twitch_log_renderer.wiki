A great way of reusing your prefered options for rendering is to use a config file, the options in the config file are combined with the ones that you pass in the command line. This way you can for example create one render in light mode and another one in dark mode with just changing the --config option.

Some example can be found in the example directory in the repository.

# What does it look like?
The config file is just a simple json file containing a map of  the options and their respective values. If you have to specify a option that acts as a flag ( does not need a value ) you just have to pass an empty string.

```js
{   
    "--txt_color": "#0e0e10",
    "--bg":"#f7f7f8",
    "--even_bg": "#f7f7f8",
    "--odd_bg": "#dcdcdc",
    "--include_timestamps":""
}
```

This is a sample that mimics the Light chat theme