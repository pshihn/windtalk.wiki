## Loading
Load _windtalk_ in both the windows/iframes
```html
<script src="../dist/windtalk.min.js"></script>
```
This will set up a **windtalk** object in your namespace. 

Or import the UMD module in your node project:
```javascript
const windtalk = require('windtalk');
```

## Methods
_windtalk_ supports the following methods:

### expose(target[, endPoint])
In the iframe/window call _expose_ to expose an object/function to the other window. 

_**target**_ is the object/function to expose

_**endPoint**_ (Optional) is the window that owns that object. Default value is 'self'. For most cases, you **do not need to** set this argument.

```javascript
const color = {
  red: 0,
  green: 0,
  blue: 0,
  update: function () {
    // update the ui
  }
};
windtalk.expose(color);
```

```javascript
function doAdd(a, b) {
  retudn a + b;
}
windtalk.expose(doAdd);
```

### link(endPoint)
Creates a proxy reference to the object/function exposed by the window (endPoint).

_**endPoint**_ is the window that exposes an object/function.

```javascript
const color = windtalk.link(iframe.contentWindow);
color.red = 200;
color.green = 150;
color.blue = 10;
color.update();
```

```javascript
const doAdd = windtalk.link(win1);
let result = await doAdd(2, 3);
console.log(result); // 5
```

## Examples
Check out the [examples page](https://github.com/pshihn/windtalk/wiki/Examples).

## Contact
If you have any questions/comments file it under [issues](https://github.com/pshihn/windtalk/issues).

Or [Tweet me](https://twitter.com/preetster)
