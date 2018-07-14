**Outline:**
- [Run mode](https://github.com/khanhas/ueli/wiki/Features/_edit#run-mode)
- [Online mode](https://github.com/khanhas/ueli/wiki/Features/_edit#online-mode)
- [Windows mode](https://github.com/khanhas/ueli/wiki/Features/_edit#windows-mode)

## Run mode (Default hotkey: `Alt + Space`)

### Program search

* You can search for installed programs
* Use the arrow keys to scroll up and down
* Presss Enter to launch the selected program

### Files and folder search

* You can search files and folders in your home folder
* Press Enter to open the selected file/folder

### Open URLs with your default web browser

* Type in a URL
* Press enter to open the URL with your default web browser

### Web search engines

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

### Execute commandline tool

* Start a commandline tool with the `>` prefix
    * Example: `>ipconfig /all`
* Stop an executing commandline tool with `Ctrl+c`

> Note: you can **not** interact with the commandline tool. You only see the output.

### Browse file system

* You can browse your file system by typing in a filepath
    * Example: `C:\Users` or `/Applications`
* Press `Enter` to open the file or folder
* Press `Tab` for autocompletion

### Calculator

* Calculate simple math, matrix, symbolic function, convert unit and a lot more.
   * Example: 
      * `23 * 24 / 2 + (6 * 7) ^ 2`
      * `1 km/h to mile/h`
      * `a = [1, 2, 3]; a * 2`

### Custom commands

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

## Online mode (Default hotkey: `Alt + S`)

### Search Spotify
**Prefix:** `s!`

Requires [**Spicetify >= 1.7**](https://github.com/khanhas/Spicetify/releases) to inject WebNowPlaying extension.
On default, Spotify just returns track result, prefix query one of these: 
- `artist!`
- `album!`
- `playlist!`
- `podcast!`
- `show!`  
to get other kinds of result.

![image](https://user-images.githubusercontent.com/26436809/41621146-0b1e2e8c-7436-11e8-8b5b-d3d80cfbc804.png)
![image](https://user-images.githubusercontent.com/26436809/41621168-22612220-7436-11e8-820d-5315561382ba.png)
![image](https://user-images.githubusercontent.com/26436809/41621186-320b8616-7436-11e8-9a20-dc4d49cbf81c.png)

### Search Youtube
**Prefix:** `y!`

![image](https://user-images.githubusercontent.com/26436809/41621221-4b4c907a-7436-11e8-8b91-e3a16459ecc9.png)

## Windows mode (Default hotkey: `Alt + D`)
Search and open running applications. 

![image](https://i.imgur.com/anqktCq.png)

## Everything mode (Default hotkey: `Alt + F`)
Requires **Everything** (https://www.voidtools.com/)  
Search files instantly.  
Use one or more these prefixes + `!` character to narrow your search:
- `c`: match case
- `p`: match path
- `w`: match whole word
- `r`: regexp mode

![image](https://i.imgur.com/TuTQgwd.png)

Predefined filters is also supported, add yours in Everything client and remember to set their macros:

![image](https://i.imgur.com/1FbIkj9.png)

so you can use it with its macro + `:` character in ueli:

![image](https://i.imgur.com/U2zkcUn.png)

When using filter, you can override its matching options with these addition prefixes:
- `C`: no match case
- `P`: no match path
- `W`: no match whole word

Note: You can't use filter with regexp mode or set regexp option in filter setting.