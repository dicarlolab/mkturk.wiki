mkturk swaps between pre-rendered canvases to display images. Timing is controlled by window.requestAnimationFrame.

On a macbook pro, requestAnimationFrame does not drop frames (i.e. updates every 16.7 ms on a 60Hz lcd). This works for basic rsvp type use where image on/off is 100ms so that can buffer a handful of images and canvases do not need to be swapped on every frame and do not need to be rendered on the fly as in a movie.

Note: A slowdown is observed when using chrome developer tools on tablet device (e.g. Samsung Galaxy Tab S 10.5). When usb debugging is not connected, tablet performance is faster.

# Approaches for requestAnimationFrame
I've tried 3 approaches to improve display performance:  
**1 - Swap current and new canvas using zIndex:** Pre-render canvases. Bring the new canvas to foreground and move the current canvas back by setting CSS zIndex property.

**2 - Render new canvas into destination using drawImage:** Have a fixed foreground (destination) canvas. Use drawImage to render the new canvas into the destination canvas.

**3 - Move new canvases into foreground only. In later cleanup, move to background:** Only move new canvases to foreground. Once display sequence is done, move all canvases to background prior to next display issue.

Method 1 performed as well or better than Methods 2 & 3, so it is still the preferred method. Simply changing the canvas depth (3) or re-rendering into a fixed canvas (2), which involve less operations than (1), ultimately seem to require similar amount of graphics resources.

### Pseudo-code for methods 1-3

**1 - Swap current and new canvas using zIndex:** Pre-render canvases. Bring the new canvas to foreground and move the current canvas back by setting CSS zIndex property.
```javascript
// ========== 1 ===========  
// Promise: display trial images  
function displayTrial(sequence,tsequence){
	var resolveFunc
	var errFunc
p = new Promise(function(resolve,reject){
	resolveFunc = resolve;
	errFunc = reject;
}).then(function(){});  

	var start = null;
	function updateCanvas(timestamp){
		if (!start) start = timestamp;
		console.log((timestamp-start) + ' ms')
		if (timestamp - start > tsequence[frame.current]){

			// Move canvas in front
			var prev_canvasobj=document.getElementById("canvas"+canvas.front);
			var curr_canvasobj=document.getElementById("canvas"+sequence[frame.current]);
			prev_canvasobj.style.zIndex="0";

			curr_canvasobj.style.zIndex="12";
			canvas.front = sequence[frame.current];
		} // move to front
			
		frame.shown[frame.current]=1;
		frame.current++;
		console.log("******Frame" + frame.current + " t=" + (timestamp-start))
	}; // if show new frame

	// continue if not all frames shown
	if (frame.shown[frame.shown.length-1] != 1){
		window.requestAnimationFrame(updateCanvas);
	}
	else{
		resolveFunc(1);
	}

//requestAnimationFrame advantages: goes on next screen refresh and syncs to browsers refresh rate on separate clock (not js clock)
window.requestAnimationFrame(updateCanvas); // kick off async work
return p
} //displayTrial
// ========== 1 ===========
```

**2 - Render new canvas into destination using drawImage:** Have a fixed foreground (destination) canvas. Use drawImage to render the new canvas into the destination canvas.
```javascript
// ========== 2 ===========  
// Promise: display trial images  
function displayTrial(sequence,tsequence){  
	var resolveFunc  
	var errFunc  
p = new Promise(function(resolve,reject){
	resolveFunc = resolve;
	errFunc = reject;  
}).then(function(){});  

	var start = null;
	function updateCanvas(timestamp){
	if (!start) start = timestamp;
	console.log((timestamp-start) + ' ms')
	if (timestamp - start > tsequence[frame.current]){

		var destinationCanvas=document.getElementById("canvas" + canvas.view)
		var destCtx = destinationCanvas.getContext('2d');

		if (sequence[frame.current] == canvas.sample || 
			sequence[frame.current] == canvas.test){
			destinationCanvas.width=windowWidth*canvasScale
			destinationCanvas.height=windowHeight*canvasScale
			destinationCanvas.style.width = windowWidth + "px";
			destinationCanvas.style.height = windowHeight + "px";
		}
		else {
			destinationCanvas.width=windowWidth
			destinationCanvas.height=windowHeight
		}
			destCtx.drawImage(curr_canvasobj,0,0);
			canvas.front = sequence[frame.current];
			
			frame.shown[frame.current]=1;
			console.log("******Frame" + frame.current + " t=" + (timestamp-start))
			frame.current++;
	}; // if show new frame
}

//requestAnimationFrame advantages: goes on next screen refresh and syncs to browsers refresh rate on separate clock (not js clock)
window.requestAnimationFrame(updateCanvas); // kick off async work
return p
} //displayTrial  
//=========== 2 =============
```

**3 - Move new canvases into foreground only. In later cleanup, move to background:** Only move new canvases to foreground. Once display sequence is done, move all canvases to background prior to next display issue.
```javascript
// ========== 3 ===========  
function displayTrial(sequence,tsequence){  
	var resolveFunc  
	var errFunc  
	p = new Promise(function(resolve,reject){
	resolveFunc = resolve;
	errFunc = reject;  
}).then(moveCanvasesToBack());
  
	var start = null;
	function updateCanvas(timestamp){
		if (!start) start = timestamp;
		console.log((timestamp-start) + ' ms')
		if (timestamp - start > tsequence[frame.current]){
			//console.log('displaying frame' + currframe + ' ' + timestamp);

			// Move canvas in front
			var curr_canvasobj=document.getElementById("canvas"+sequence[frame.current])
			var zCanvas = 21 + frame.current
			curr_canvasobj.style.zIndex = zCanvas.toString();
			canvas.front = sequence[frame.current];
			
			frame.shown[frame.current]=1;
			frame.current++
			console.log("******Frame" + frame.current + " t=" + (timestamp-start))
		} // if show new frame

		// continue if not all frames shown
		if (frame.shown[frame.shown.length-1] != 1){
			window.requestAnimationFrame(updateCanvas);
		}
		else{
			resolveFunc(1)
		}
	}

//requestAnimationFrame advantages: goes on next screen refresh and syncs to browsers refresh rate on separate clock (not js clock)
window.requestAnimationFrame(updateCanvas); // kick off async work
return p
} //displayTrial
  
function moveCanvasesToBack(){
var resolveFunc
var errFunc  
p = new Promise(function(resolve,reject){
	resolveFunc = resolve;
	errFunc = reject;
}).then(function(){  
});
  
	//move all canvases except front canvas to default background position  
	function updateCanvasStack(timestamp){
		console.log('sending canvases to back')
		for (var i = 0; i <= canvas.blank; i++){
			if (i != canvas.front){
				var curr_canvasobj=document.getElementById("canvas"+i)
				curr_canvasobj.style.zIndex = i.toString()
			}
		}

		//move front canvas to default foreground position
		var curr_canvasobj=document.getElementById("canvas"+canvas.front)
		var zCanvas = 11 + canvas.front
		curr_canvasobj.style.zIndex = zCanvas.toString()
		resolveFunc(1)
	}  
window.requestAnimationFrame(updateCanvasStack); // kick off async work
return p  
} //moveCanvasesToBack  
// ========== 3 ===========
```

# Future Directions
For basic image draws, the current implementation #1 is sufficient. In the future, [offscreen canvases](https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas) should be used once they become available. This feature gives _true concurrency_ as rendering is done in a separate thread off screen and then the bitmap is transferred onscreen. Current implementations lack true concurrency, so that the main thread has to handle canvas operations and can become bottlenecked.

https://hacks.mozilla.org/2016/01/webgl-off-the-main-thread/

https://html.spec.whatwg.org/multipage/canvas.html#the-offscreencanvas-interface

Rendering webgl using the commit API - 
https://github.com/jdashg/misc/tree/master/webgl-from-worker

Using one webgl to render many canvases - 
https://github.com/jdashg/misc/blob/master/webgl-one-to-many/index.html

Discussion of use of synch/async offscreen:
https://github.com/w3ctag/design-reviews/issues/141

Proposal for future changes to make various animations possible - 
https://github.com/junov/OffscreenCanvasAnimation/blob/master/OffscreenCanvasAnimation.md

VERY GOOD video overviewing canvas optimization (image loading, animation) - especially see last slide summary - 
https://www.youtube.com/watch?v=wkDd-x0EkFU