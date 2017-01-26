## Modular Tutorial
This tutorial will build up a fully working task from simple modules, each meant to illustrate different concepts employed in a javascript web app that runs a behavioral task. Background reading and example code for each coding concept are included.  

1. [Display an image](https://github.com/dicarlolab/mkturk/wiki/Modular-tutorial-for-web-app#image-display) (_Canvases_) -> _mkturkimagedisplay.js_  

**Overview:** In this module, we will examine how to display successive images rapidly. The speed of image display has come a long way in javascript with the introduction of performance.now() and window.requestAnimationFrame. In addition, we will buffer our two images on two canvases so that come display time, we only need to flip their canvas depth order to display one image or the other. In the future, this approach could be extended to a double buffering scenario where upcoming frames are pre-rendered on "offscreen" canvases during the display of the current frame's canvas.

Each .html contains a *head* and *body* section. For this module, we just need to create an html page with two canvases for displaying our two images in rapid succession and a paragraph element for showing the statistics text.  

In the *head* section, we add a couple lines that will make our html page open in fullscreen, emulating app behavior.
```html
<!doctype html>
<head>
<meta name="mobile-web-app-capable" content="yes"> <!-- full screen https://developer.chrome.com/multidevice/android/installtohomescreen -->
<meta name="viewport" content="width=device-width, user-scalable=no"> <!-- do not allow window rescaling.  To avoid window rescaling in portrait mode, added with=device-width from http://stackoverflow.com/questions/22771523/ipad-w-retina-safari-reported-dimensions-in-landscape-make-no-sense -->
<script>
</script>
</head>
``` 

Beginning of the *body* tag which contains our two canvases and paragraph element:  
```html
<body bgcolor=#7F7F7F>
	<div id="canvasdiv" style="position:relative; width:100vw; height:100vh">

		<p id="statstext" style="z-index:101; position: absolute; left: 1px; top: 1px; height: 40%; width: 80%; font-size: 18px; color: white; font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;"></p>

		<canvas id="displaycanvas0" width="0" height="0" src="" style="z-index:0; position: absolute; left: 0px; top: 0px;"></canvas>

		<canvas id="displaycanvas1" width="0" height="0" src="" style="z-index:1; position: absolute; left: 0px; top: 0px;"></canvas>
	</div>
```
  
Next, we initialize some variables that control how the images will display inside a *script* tag:
```javascript
<script>
var canvas = {
	framerate: 50, //fps
	totaldur: 5, //seconds
	sequence: [],
	tsequence: [],
	tsequenceActual: [0],
	front: 0,
	currentframe: 0,
	ncanvas: 2,
	scale: 1,
	backingStoreRatio: 1,
	devicePixelRatio: 1,
	objs: [],
}

var images = {
	image: [],
	nums: [0,1],
	scale: 1, //1=display on same # of pixels as image. <1 undersample, >1 large, oversampled
	leftcorner: 500, //pixels
	topcorner: 500, //pixels
	filenameprefix: "imagetest",
}
  
*canvas.framerate* will set how fast we want the images to display. Most tablets have a 60 fps refresh rate (16.667 ms between frames). This code is meant to test rendering at the specified frame rate and report back on how well javacript did rendering in time for the requested frame.

*images.leftcorner* & *images.topcorner* specify the x,y coordinate of the top left corner of where the images will be render. This is another parameter to vary. For example, you may want to move the images to flash underneath a photodiode you are using to test display times.

*images.scale* can be used to see how upscaling (image.scale>1) or downscaling (image.scale<1) of the original image (image.scale=1) affects rendering quality. Below, we'll discuss how to display the image most crisply given the advent of retina displays.








2. [Wait for user action](https://github.com/dicarlolab/mkturk/wiki/Modular-tutorial-for-web-app#user-event-handling) (_Promises & Generators_) -> _mkturk.html_  
3. [Save data](https://github.com/dicarlolab/mkturk/wiki/Modular-tutorial-for-web-app#data-saving) (_Dropbox_) -> _mkturkdropbox.js_  
4. [Control external hardware](https://github.com/dicarlolab/mkturk/wiki/Modular-tutorial-for-web-app#communicate-with-external-hardware) (_Web Bluetooth_) -> _mkturkble.js_  
5. [Plot data](https://github.com/dicarlolab/mkturk/wiki/Modular-tutorial-for-web-app#data-plotting) (_Googlecharts_) -> _liveplot.html & liveplot_googlecharts.js_  
6. [Load parameters/images externally](https://github.com/dicarlolab/mkturk/wiki/Modular-tutorial-for-web-app#parameter--image-loading) (_Dropbox_) -> _mkturkdropbox.js_  
7. [Make a Task](https://github.com/dicarlolab/mkturk/wiki/Modular-tutorial-for-web-app#task-construction) (_Task Parameters_) -> _mkturkparams.js & mkturk.html_  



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