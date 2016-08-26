##Download

>Original: <a href="#">CommandPalette.js</a><br/>
>Minified: <a href="#">CommandPalette.min.js</a>

Optional (Recommended) 

>Original: <a href="#">CommandPalette.css</a><br/>
>Minified: <a href="#">CommandPalette.min.css</a>

or

```bower install CommandPalette```

##Setup
Include the CommandPalette.js file in your website.<br/>
And for better styling include CommandPalette.css in your site too!
```HTML
<link href="CommandPalette.css" rel="stylesheet"> <!-- Optional -->
<script type="text/javascript" src="CommandPalette.min.js"></script>
```

Instantiate an instance of the CommandPalette class.

```Javascript
var palette = new CommandPalette();   //Creates an instance of the CommandPalette
//Optional
palette.config({
     id: "paletteId",       //Element Id: Default: CommandPalette
     hotkey: "ctrl+alt+p",  //Hotkey to open palette: Default: "ctrl+shift+p"
     hidden: false          // Hidden by default until hotkey pressed
});
```` 


##Make it do things!
Add some searchable commands and functions to go with them.
```Javascript
palette.on("Hotdog", function(){
     alert("Hotdog")
});
palette.on("MyCommand", MyCommand);
```
[Show an image of the pallet searching hotdog]

Or add an object and let the methods be mapped out as sub commands
```Javascript
palette.on("GitHub", github);
```

[Show a screenshot of multiple github options ex" github: push"] 

##Now use it!
Just enter your hotkey combination on your website and start typing. 