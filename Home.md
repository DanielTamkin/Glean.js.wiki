<p style="background:#fae06d;color:#000;">
![Glean by Daniel Tamkin](banner.png)
</p>
***
### What is it?

Glean.js is simple variable compiler that's intended to extend
static / markdown heavy CMS's that currently serve minimal
minimal customization to you, the developer. This
works by grabbing a variable out of an html tree
by identifying it with simple, customizable
syntax.
```
<h1>!/Product Link/!</h1>
<p>http://redbubble.com/DanielTamkin</p>
```
(for markdown it would be no diffrent)
```
# !/Product link/!
http://redbubble.com/DanielTamkin
```
Run Glean:

```javascript
var productLink = null;
var html = $("section.html").Glean({
  onStart: function(){
    // do something on start
  },
  onDone: function(data){
    productLink = data.get('Product Link');
  }
});
```

Or Grab the products like so:
```javascript
var productLink = html.get("Product Link");
```
### Installation

1. `git clone https://github.com/DanielTamkin/Glean.js.git`
2. Ensure you have at least `v1.11.2` of jQuery.
3. copy the file `Glean.js` to wherever you keep the .js plugins.
4. You're done! Checkout how to use this plugin below.

### Basic use
To simplify things we will use the markdown heavy CMS Ghost
to help aid this example.

Say you have a post and you wish to have a custom link associated
with it
