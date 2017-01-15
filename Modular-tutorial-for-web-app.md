## Modular Tutorial
This tutorial will build up a fully working task from simple modules, each meant to illustrate different concepts employed in a javascript web app that runs a behavioral task. Background reading and example code for each coding concept are included.  

1. [Display an image]() (_Canvases_)  
2. [Wait for user action]() (_Promises & Generators_)  
3. [Save data]() (_Dropbox_)  
4. [Control external hardware]() (_Web Bluetooth_)  
5. [Plot data]() (_Googlecharts_)  
6. [Load parameters/images externally]() (_Dropbox_)  

### Image Display

[high dpi displays](https://www.html5rocks.com/en/tutorials/canvas/hidpi/#disqus_thread)  
> In case you're wondering why you can't use the devicePixelRatio to determine the backing store size, the answer is that they aren't guaranteed to match. Despite presenting the same devicePixelRatio value, Chrome and Safari 6 can and do have entirely different approaches for the backing store size (and therefore the webkitBackingStorePixelRatio) on HiDPI devices. The net result is that we can't rely on devicePixelRatio to know how the browser is going to scale images that are written into the canvas.  http://www.html5rocks.com/en/tutorials/canvas/hidpi/  


### User Event Handling

[Going Async with ES6 Generators, David Walsh blog](https://davidwalsh.name/async-generators)  

[Chapter 4: Async flow control in You Don't Know JS, by Kyle Simpson](https://github.com/getify/You-Dont-Know-JS/blob/master/es6%20%26%20beyond/ch4.md)  
> Thankfully, ES6 adds Promises to address one of the major shortcomings of callbacks: lack of trust in predictable behavior. Promises represent the future completion value from a potentially async task, normalizing behavior across sync and async boundaries.

> But it's the combination of Promises with generators that fully realizes the benefits of rearranging our async flow control code to de-emphasize and abstract away that ugly callback soup (aka "hell").


### Data Saving

### Communicate with External Hardware

### Data Plotting

### Parameter & Image Loading  