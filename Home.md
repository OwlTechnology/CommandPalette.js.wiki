# CommandPalette.js
> A pure JavaScript client side implementation of Sublmine's and Atom's command palette tool.

CommandPalette.js allows you to place your own command palette in to your website. CommandPalette.js is capable of custom styling, commands and hotkeys for all your power user needs. CommandPalette.js is written in pure JavaScript so it's light weight and doesn't require any dependencies. 

[ IMAGE OF THE COMMAND PALETTE ] 

##Getting Started

###Download

>Original: <a href="#">CommandPalette.js</a><br/>
>Minified: <a href="#">CommandPalette.min.js</a>

or

```bower install ComandPalette```

###Setup
Include the CommandPalette.js file in your website.

```<script type="text/javascript" src="CommandPalette.min.js"></script>```

Instantiate an instance of the CommandPalette class.

```Javascript
var palette = new CommandPalette();   //Creates an instance of the CommandPalette for us to work with
palette.init();                       //Renders the palette usable 
```` 
