## Modular Tutorial
This tutorial will build up a fully working task from simple modules, each meant to illustrate different concepts employed in a javascript web app that runs a behavioral task. Background reading and example code for each coding concept are included.  

1. [Display an image](https://github.com/dicarlolab/mkturk/wiki/Modular-tutorial-for-web-app#image-display) (_Canvases_) -> _mkturkimagedisplay.js_  
2. [Wait for user action](https://github.com/dicarlolab/mkturk/wiki/Modular-tutorial-for-web-app#user-event-handling) (_Promises & Generators_) -> _mkturk.html_  
3. [Save data](https://github.com/dicarlolab/mkturk/wiki/Modular-tutorial-for-web-app#data-saving) (_Dropbox_) -> _mkturkdropbox.js_  
4. [Control external hardware](https://github.com/dicarlolab/mkturk/wiki/Modular-tutorial-for-web-app#communicate-with-external-hardware) (_Web Bluetooth_) -> _mkturkble.js_  
5. [Plot data](https://github.com/dicarlolab/mkturk/wiki/Modular-tutorial-for-web-app#data-plotting) (_Googlecharts_) -> _liveplot.html & liveplot_googlecharts.js_  
6. [Load parameters/images externally](https://github.com/dicarlolab/mkturk/wiki/Modular-tutorial-for-web-app#parameter--image-loading) (_Dropbox_) -> _mkturkdropbox.js_  
7. [Make a Task](https://github.com/dicarlolab/mkturk/wiki/Modular-tutorial-for-web-app#task-construction) (_Task Parameters_) -> _mkturkparams.js & mkturk.html_  


```javascript
// 2: Setup canvas layout
for (var i=0; i<=canvas.ncanvas-1; i++){
	canvas.objs.push(document.getElementById("displaycanvas" + i)
	canvas.objs[i].style.top = "0px"
	canvas.objs[i].style.left = "0px"
	canvas.objs[i].width = window.innerWidth //get true window dimensions at last moment
	canvas.objs[i].height = window.innerHeight
	canvas.objs[i].style.margin = "0 auto"
	canvas.objs[i].style.display = "block"
} //for canvas setup
```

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

### Task Construction  