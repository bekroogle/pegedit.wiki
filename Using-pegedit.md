# Keyboard Shortcuts

For the default key bindings in the Ace editors, see: https://github.com/ajaxorg/ace/wiki/Default-Keyboard-Shortcuts
## Actions

*Note: There is a [known issue](http://github.com/bekroogle/pegedit/issues/32) in that some of these keystrokes have native bindings and will not be overridden in some versions of Firefox.*

Shortcut | Action
---------|-------------
`Ctrl-B` | Build Parser
`Ctrl-P` | Parse

## Navigation

Shortcut | Action| Notes
---------|-------------|-----
 `Ctrl-Shift-1` | Switch to output tab 1 | Parser Output
 `Ctrl-Shift-2` | Switch to output tab 2| Tree View
 `Ctrl-Shift-3` | Switch to output tab 3| Console Output
 `Ctrl-Shift-4` | Switch to output tab 4| Symbol Table View
## Settings
Editor specific settings, such as font size, apply to the editor which currently has focus. If no editor has focus, actions apply to both (all) editors.

Shortcut | Action
---------|-------------
`Ctrl-Shift-+` | Increase font size
`Ctrl-Shift--` | Increase font size
`Ctrl-,` | Ace editor settings dialog
# creating-a-pegjs-grammar

Coming soon (especially if you write it yourself!)

# Viewing parser results

## Parser Output

Coming soon (especially if you write it yourself!)

## d3.js Graphic Tree Representation

### Generating a tree:

In order for pegedit to automatically generate a graphic representation of your parse tree using the d3.js library, you must adhere to a few conventions:

* Your PEG must return a JavaScript object.
* It must return a tree, not a forest _(i.e. it must not be wrapped in an array.)_
* While your nodes are not limited with respect to fields, each must contain a`name ` field, which indicates the text to be shown in the tree, and a `children ` field--an array of child nodes.
* _Note: d3.js likes to add fields to your nodes, the following is taken directly from d3's [wiki](https://github.com/mbostock/d3/wiki/Tree-Layout#nodes):
 * parent - the parent node, or null for the root.
 * children - the array of child nodes, or null for leaf nodes.
 * depth - the depth of the node, starting at 0 for the root.
 * x - the computed x-coordinate of the node position.
 * y - the computed y-coordinate of the node position.
The following is a minimal example with a screen shot of its related tree:

```javascript
{
  name: '+',
  children: [
    { name: '2' },
    { name: '2' }
  ]
}
```
![Tree: +(2, 2)](http://i.imgur.com/SGJ3548.jpg?1)

### Using the tree:

#### Navigating the tree

The two current modes of tree navigation, which are dependent upon directives placed in your PEG.js initialization code are:

* Zoom/pan
* Collapsible
* Cluster

##### Zoom/pan

The zoom/pan method of navigation is the default. In this mode, the tree graphic created with d3.js can be panned and zoomed using the mouse or gestures on a touch-equipped device.

Using the mouse, simply click and drag to pan: to zoom, you can use thy be scroll wheel, or double click (hold shift when double clicking to zoom out.)

##### Collapsible

If you would like to override the default with the collapsible option, place the following command in your PEG.js initialization section:

`pegedit_opts.treenav = "collapse";`

In this mode, you can click on nodes to collapse all of their children. The tree diagram will be automatically resized to fill the space appropriately. 

##### Cluster

The cluster mode is activated by placing the following directive in your PEG.js initialization section:

`pegedit_opts.treenav = "cluster";`

The cluster mode is static (no collapsing, no zooming), but it has its links distorted so that all the leaves are next to each other on the bottom of the display. This can be useful when paying more attention to the tokens themselves, as opposed to their derivations.

*Note: If you have any intention of switching between the two, you should probably explicitly request the zoom mode when desired by using:*

`pegedit_opts.treenav = "zoom";`

Otherwise, the previously defined option will remain in memory until the web page is reloaded, so simply deleting the collapse directive may not be enough.

## Console Output

Coming soon (especially if you write it yourself!)