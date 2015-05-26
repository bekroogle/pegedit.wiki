# Using URL Parameters
By appending certain parameters to pegedit's URL, you can specify a number of things:

1. A Gist to pre-load (by Gist ID).
2. A particular file from the Gist to be loaded into the PEG editor.
3. A particular file from the Gist to be loaded into the Source editor.
4. Which output tab should be active.

Example:
http://pegedit.cspotrun.org/?gistid=2c2d00ec4a11b5caaedc&peg_filename=nested_curly.peg.js&source_filename=source.txt&active_tab=consoleview

A brief discussion of the parameters and their legal values follows:



* `gistid`: This the hexadecimal Gist ID. It can be found in the URL of the Gist in question. (In the example, this Gist is located at https://gist.github.com/bekroogle/2c2d00ec4a11b5caaedc).
* `peg_filename`: This is the name of a file to load into the PEG editor. It must name a file that exists in the specified Gist.
* `source_filename`: This is the name of a file to load into the Source editor. It must name a file that exists in the specified Gist.
* `active_tab`: This chooses one of the output tabs to be active when the page loads. 