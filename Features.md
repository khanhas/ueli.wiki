## Features

### Program search

![Feature Program search](img/doc/features/ueli-feature-program-search.png)
[![FOSSA Status](https://app.fossa.io/api/projects/git%2Bgithub.com%2Fkhanhas%2Fueli.svg?type=shield)](https://app.fossa.io/projects/git%2Bgithub.com%2Fkhanhas%2Fueli?ref=badge_shield)

* You can search for installed programs
* Use the arrow keys to scroll up and down
* Presss Enter to launch the selected program

### Files and folder search

![Feature home folder](img/doc/features/ueli-feature-home-folder.png)

* You can search files and folders in your home folder
* Press Enter to open the selected file/folder

### Open URLs with your default web browser

![Feature URL](img/doc/features/ueli-feature-url.png)

* Type in a URL
* Press enter to open the URL with your default web browser

### Web search engines

![Feature web search engines](img/doc/features/ueli-feature-web-search.png)

* You can [customize](#customization) web search engines like this:

``` json
"webSearches": [
    {
        "icon": "<svg>...</svg>",
        "name": "Google",
        "prefix": "g",
        "url": "https://google.com/search?q="
    }
]
```

Now you can type in `g?{your search term}` to launch the web search engine in your default browser.

Default web search engines:

|Prefix|Web Search Engine|
|---|---|
|`d`|[DuckDuckGo](https://duckduckgo.com)|
|`g`|[Google](https://google.com)|
|`gi`|[Google Images](https://images.google.com)|
|`l`|[Linguee](https://www.linguee.de)|
|`w`|[Wikipedia](https://wikipedia.org)|
|`yt`|[YouTube](https://youtube.com)|

### Execute commandline tools

![Feature commandline](img/doc/features/ueli-feature-commandline.png)

* Start a commandline tool with the `>` prefix
    * Example: `>ipconfig /all`
* Stop an executing commandline tool with `Ctrl+c`

> Note: you can **not** interact with the commandline tool. You only see the output.

### Browse file system

![Feature file browser](img/doc/features/ueli-feature-file-browser.png)

* You can browse your file system by typing in a filepath
    * Example: `C:\Users` or `/Applications`
* Press `Enter` to open the file or folder
* Press `Tab` for autocompletion

### Calculator

![Feature calculator](img/doc/features/ueli-feature-calculator.png)

* Calculate simple math, matrix, symbolic function, convert unit and a lot more.
   * Example: 
      * `23 * 24 / 2 + (6 * 7) ^ 2`
      * `1 km/h to mile/h`
      * `a = [1, 2, 3]; a * 2`

### Custom commands

![Feature custom commands](img/doc/features/ueli-feature-custom-commands.png)

* You can [customize](#customization) custom commands to
    * Start command line tools
    * Open files/folders
    * Launch programs

``` json
"customCommands": [
    {
        "name": "ping",
        "executionArgument": "start ping 8.8.8.8 -t",
        "icon": "<svg>...</svg>"
    },
    {
        "name": "Data",
        "executionArgument": "start \"\" \"C:\\Data\""
    },
    {
        "name": "code",
        "executionArgument": "start \"\" \"C:\\My-Programs\\Visual Studio Code\\Visual Studio Code.lnk\""
    },
]
```
