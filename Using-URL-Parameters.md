# Using URL Parameters
By appending certain parameters to pegedit's URL, you can specify a number of things:

1. A Gist to pre-load (by Gist ID).
2. A particular file from the Gist to be loaded into the PEG editor.
3. A particular file from the Gist to be loaded into the Source editor.
4. Which output tab should be active.

Example:
http://pegedit.cspotrun.org/?gistid=2c2d00ec4a11b5caaedc&peg_filename=nested_curly.peg.js&source_filename=source.txt&active_tab=consoleview

A brief discussion of the parameters and their legal values follows:

Parameter | Legal Values | Description
----------|--------------|------------
`gistid`  | This the hexadecimal Gist ID. It can be found in the URL of the Gist in question. | Loads the first file of the specified Gist unless a specific file is specified (see `peg_filename`).
`peg_filename` | It must name a file that exists in the specified Gist. | This is the name of a file to load into the PEG editor.
`source-filename` | It must name a file that exists in the specified Gist. | This is the name of a file to load into the Source editor.
`active_tab` | `treeview`, `consoleview`, `symboltableview` | This chooses one of the output tabs to be active when the page loads. _Note: There is no parameter value that activates the Parser output tab since it is active by default._
