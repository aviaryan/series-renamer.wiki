Welcome to the series-renamer wiki! This page provides some documentation on how to use series-renamer.

* [Getting started](#basics)
* [Season and Episode Numbers](#season-and-episode-numbers)
* [Config.json](#configjson)
* [Example logs](http://aviaryan.in/series-renamer/examples/index.html)


## Basics

* Open command prompt aka terminal in the directory you want to scan and run the following command.

```
series-renamer
```

* Give the series name. Make sure you write the name as precisely as possible.
* The script will connect to TVDB, fetch show info and display it on the terminal.
* Then it will scan the filenames. After that it will give you suggestions on the season numbers/episode numbers of files.
* Choose the appropriate option and move forward.
* In the end the script will create a log (series-renamer-log.html) in the root of the folder that was currently examined.
* Confirm with (y) and all episodes in the folder will be renamed.


## Season and Episode Numbers

The Season and Episode numbers are the basis of Series Renamer. It scans through the file names and extracts the numbers which it thinks can be season number or episode number. 
When in the user confirmation phase, it displays the detected season and episode number and gives option to the user to change it if need. 

For changing season number, use option 1 whereas for episode number, use 2.

When changing season number, you can put these types of values.

* `#N` - Explicitly specify the season number `N`. This season number value will be used for all future episodes and so it is highly recommend to use this option only when the folder being scanned has episodes from a single season.
* `N` where `N` is a positive/zero number - Changes the season number to the `N`th item in array i.e. changes season index to `N`. This index will be remembered for future episodes. Please keep in mind that here array starts from 0.
* `-1` - Sets the season to 0 meaning no season. In this case, episode is looked through its absolute number of episode.

When changing episode number, you can put these types of values.

* `N` where `N` is a positive/zero number - Changes the episode number to the `N`th item **in array** i.e. changes episode index to `N`. This index will be remembered for future episodes. Here also index starts from 0.

In case of season and episode numbers, any custom change made by the user (by pressing 1 or 2) is remembered by the script and used for future episodes. But when the number of 
array items is equal to 1, then season number is set to `#N` or 0 and episode number is set to *array[0]*.

Multi-episodes are supported as long as they are of the format *StartEp*-*EndEp* (example, *Friends [10x17-18] - The Last One.mkv*).


## config.json

Series Renamer can be configured by calling `series-renamer --config`. This will open the [config.json](https://github.com/aviaryan/series-renamer/blob/master/series_renamer/config.json) file in the default text editor. There are currently 2 settings in series-renamer.

**namingFormat**

The format to rename episodes. Variables are enclosed in \{\{..\}\}. Common variables are - 

* episodename
* episodenumber
* seasonnumber
* absolute\_number - The absolute number of an episode. Eg for Friends S02E01, absolute number = 25.
* sname - The series name specified by user at the beginning.

**replaces**

Temporary find-and-replace, series-renamer does when scanning file names for numbers. This feature can be used to rule out unwanted potential numbers and even fix detected numbers.

For example, my [One Piece episodes](http://aviaryan.github.io/series-renamer/examples/one_piece_mixed.html) had names like *one piece 657 -u0026 658.mp4*. Now as series-renamer only detects `N1 - N2` as multi-episode, so I replaced '-u0026' with '-'.
Also some episodes were like *one piece 456 & 457 blah blah YouTube.mp4*. So I also replaced '&' with '-'.
Therefore replaces became - 

```json
"replaces": {
    "&": "-",
    "-u0026": "-"
}
```

NOTE - To prevent some number from being detected by series-renamer, precede it by ~ (tilde). Example my beyblade episode was like *Beyblade 145 03.mp4*, where 145 was some number that gave nothing useful. So I replaced 'Beyblade ' with '~'.

```json
"replaces": {
    "Beyblade ": "~"
}
```