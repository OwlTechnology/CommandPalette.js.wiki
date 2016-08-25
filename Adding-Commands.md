When you add a command to the palette it instantly becomes searchable and run able from the palette.

##Adding Functions

Functions can be added to the palette as a command by doing the following after the palette is instantiated.<br/>
In this example we are using an anonymous function to alert "Hello" on the screen when a user submits "Hello" in the palette.

```Javascript
palette.on('Hello', function(){
     alert('hello'); //Alert hello on the screen
});
``` 

You can also use pre-defined functions.