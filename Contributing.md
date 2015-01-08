# Contributing

Really? _Great!_  

I could use your help. I bit off more than I can chew with this, but every day, it becomes closer to being the tool I want to use to write my [PEG.js](http://pegjs.org) grammars. On that note, I'd be glad to field any questions anyone has about the complex/screwy stack of tools involved or about anything related to contributing to this project. Just hit me up via email or Google hangouts: bekroogle@gmail.com.

So, if you want to fix bugs, implement improvements/enhancements, just follow the normal pattern:

1. Fork the repository
2. Make changes to your fork
3. Issue a pull request

## Building from source
### Before you begin:
This project uses a ridiculous number of tools that you may or may not already have installed . . . I'll do my best to tell you what they are, but I don't recall how to install them all. The user will have to employ their own Google-fu to figure it all out.
### Step 1: Bower
This project uses Bower for managing dependencies. This will ensure that the links to .css and .js resources in webpage will not be broken.
* After cloning the repository, change to the project directory:  
`cd pegedit`
* Let [Bower](http://bower.io) download all the dependencies:  
`bower install` - This will cause Bower to look at the bower.json file, and download + install all the dependencies mentioned in that file.

### Step 2: Compass/Sass
This project uses [Bundler](http://bundler.io) to manage [Compass](http://compass-style.org/) extensions. Primarily, this is just turning the appropriate .scss files into .css files and watching for changes in the .scss files, then updating. _If you don't plan on making changes, you can exit out of compass watch using `ctrl-c`._
* Run Bundler to install all of the required [Gems](http://rubygems.org):  
`bundle`
* Tell Compass to create stylesheets and watch for changes to the [Sass](http://sass-lang.com) files:  
`bundle exec compass watch`

### Step 3: HAML
This project's primary webpage is written in [HAML](http://haml.info)--probably not the most reasonable choice for me, but I couldn't spend any more time lost in `<div></div>` tags and didn't have time to research other HTML templating languages.
* Compile the HAML to HTML:  
`haml index.haml index.html`

