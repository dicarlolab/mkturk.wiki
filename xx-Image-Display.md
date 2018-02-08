The goal in mkturk is to deliver images or frames of a movie at the fastest speed and highest precision possible. Because of advances in display hardware (retina display) and software (javascript canvas), the speed and precision of image display in the browser has steadily improved. Here are a few notable improvements:

* timing: window.requestAnimationFrame can display images locked to the next screen refresh thanks in part to improved timing precision from the performance.now() function

* resolution: retina displays and in particular those on tablets and smartphones are pushing dpi to new levels from >200 on tablets up to 538 dpi on the newest google pixel phone. This allows greater detail in image content. Alternatively, this allows viewers to be positioned much closer to screen, reducing space requirements, while still delivering rich content.

* speed & memory: improvements in the canvas feature in javascript to utilize offScreenCanvas can reduce memory load of images (offScreenCanvas renders images followed by no copy bitmap transfers for distribution to visible canvases) and/or increase speed by rendering on a separate thread from main (webgl running on a web worker), 

Currently, two rendering modes are generally useful. The first is for drawing the pixel based content of images, the second is the rendering of 3D scenes using webgl graphics api.

### 2D Image Context -- canvas.getContext('2d')
The drawImage command will render an image into a 2D canvas _context = canvasobject.getContext('2d')_. When showing a sequence of images, it would be nice to load the upcoming image offscreen and concurrently (parallel thread) while the current image displays. However, because of limitations on how web workers operate, they aren't compatible with 2D contexts. It is still possible to use an offScreenCanvas to feed a visible canvas. While the current frame is waiting to be displayed on the next refresh, the offScreenCanvas can prepare the upcoming frame (think double buffering). This transfer is done via a _no copy_ operation of the bitmap, and the offscreenCanvas can feed multiple canvases, making this a memory efficient solution. The only drawback is that rendering, though happening offscreen, is still done using the main thread.  

```javascript
// CANVAS SETUP
var destinationcontext = visiblecanas.getContext("bitmaprenderer");

var offscreen = new OffscreenCanvas(visiblecanvas.width,visiblecanvas.height);
var offscreenContext = offscreen.getContext('2d');
offscreen.commitTo = function(destinationcontext) {
    var bitmap = this.transferToImageBitmap();
    destionationcontext.transferFromImageBitmap(bitmap);
}
offscreen.renderFrame = function(args){
//drawing commands
};
```

```javascript
// ANIMATION LOOP
offscreen.renderFrame(args); //prepare first frame
function displayImages(){
    window.requestAnimationFrame(updateCanvas)
    function updateCanvas(timestamp){
        offscreen.commitTo(destinationcontext)
        if still rendering {
            offscreen.renderFrame(args)
            window.requestAnimationFrame(updateCanvas)
        }
        else if done rendering{//done}
    }
}
displayImages() //kick off display loop
```

1. For one thing, the offscreenCanvas API only works by transferring bitmaps to the visible canvas context=visiblecanvas.getContext('bitmaprenderer'). This bitmap transfer works fine until you have a device with a retina display (e.g. 2:1 physical:logical pixel ratio). Here, you get **aliasing** because the bitmap gets rescaled to match the physical pixel size of the retina display, **losing the crispness of the image**. Normally, this would have been handled by the scale operation on the 2d canvas context's backingStore, but when you use a bitmaprenderer context, you don't have access to this rescaling functionality.
2. In principle, the offscreenCanvas api allows use of webworkers to draw into the offscreen canvas context. However, this only works for webgl contexts. Webworkers are severely constrained in the type of data they can transfer to and from the main thread and the javascript/dom operations they can perform. Currently, webworkers cannot transfer 2d canvas contexts.  

**Bottom Line:** The best method for rendering images is to use the canvas 2d context on the main thread. There you have control over how pixels will appear, and in practice, we can achieve 60 fps for movies just by swapping 2d canvases. An alternative is to create an offscreenCanvas and have it render upcoming frames then transfer them to the visible canvas:   
Unfortunately, this transfers a bitmap which may not be scaled appropriately on retina display devices. Furthermore, in our speed tests, this offscreen method versus direct rendering is achieving similar frame rates. So if you can limit your frame operation to simple image draws with limited other computations, you should experience good display performance given the cpu/gpu capabilities of most modern devices.

### Webgl Context -- canvas.getContext('webgl')
Webgl is meant for rendering 2D & 3D graphics. If you're using webgl, then more options open up as far as working off the main thread using webworkers. In main, you would do something like:

```javascript
var offscreen = canvas.objs[0].transferControlToOffscreen();
var worker = new Worker('offscreenworker.js');
worker.postMessage({cmd: 'start', canvas: offscreen, 
					innerWidth: window.innerWidth,
					innerHeight: window.innerHeight,
					devicePixelRatio: window.devicePixelRatio
			}, [offscreen]); // where the second argument are transferable (no copy) data
//when ready to draw
worker.postMessage({cmd: 'renderFrame',args: renderingargs});
```

And in the worker, you would handle all drawing operations offscreen prior to committing to the visible parent canvas:

```javascript
onmessage = function(e) {
	var data = e.data;
	switch (data.cmd) {
	case 'start':
		initCanvas(e.data.canvas,e.data.devicePixelRatio,
					e.data.innerWidth,e.data.innerHeight)
		self.postMessage('WORKER STARTED: ' + data.cmd);
		break;
	case 'render':
		renderFrame(i); //,images,canvasWidth,canvasHeight,canvasScale)
	case 'stop':
	  self.postMessage('WORKER STOPPED: ' + data.cmd +
					   '. (buttons will no longer work)');
	  self.close(); // Terminates the worker.
	  break;   
	default:
	  self.postMessage('Unknown command: ' + data.cmd);
	}
  postMessage(workerResult);
}
function initCanvas(args){
//canvas initialization, formatting
}

function renderFrame(i,canvasWidth,canvasHeight,canvasScale){
//rendering operations
	offscreencanvas.getContext('webgl').commit();
}
```
This code pattern would be useful for animations or rendering of parametrically generated stimuli. However, not having made a full implementation yet, it is unclear how retina displays would be handled 
The two new modes in the new offscreen canvas
Major limitation is that really meant for webgl which could be an advantage for parametric stimuli
how is backingstore handled in offscreen canvas



DPI for fleet of tablets
264 dpi - Samsung Galaxy Tab S2 9.7  
281 dpi - Nexus 9  
287 dpi - Samsung Galaxy S 10.5  
308 dpi - Google Pixel-C  
359 dpi - Samsung Galaxy S 8.4  
458 dpi - Apple iPhone X  
538 dpi - Google Pixel 2 XL  

Unit tests: bump on line for different number of pixels, vernier at different pixel spacings
Results of fps tests
Effect of memory load