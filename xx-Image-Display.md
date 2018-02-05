## Goal for image display
Our goal for a visual psychophysics experiment is to display images or frames of a movie with high temporal precision, ideally at the refresh rate of the screen. We would like to do this with minimal usage of memory and cpu resources on the main thread. As it turns, as of the date of writing, this is not entirely possible for pixel based frames or 2D contexts but is possible for webgl contexts. This presents a fork in the road in terms of implementation. For showing pixel based images, we will utilize 2D contexts running on the main thread, though this is slower, this is the most precise way to display images. In the future, webgl is an option for 3D rendering of object environments where now we can do operations off of the main thread in a web worker working on an offscreen canvas and transfer into the onscreen canvas using a transferrable (no copy) object.

### 2D Image Context -- canvas.getContext('2d')
The drawImage command will load an image into a 2D canvas context = canvas.getContext('2d'). This is how images are rendered. When showing a sequence of images, it would be nice to load the upcoming image offscreen and concurrently (parallel thread) while the current image displays. However, both features are currently not implemented to produce the desired behavior exactly.  
1. For one thing, the offscreenCanvas API only works by transferring bitmaps to the visible canvas context=visiblecanvas.getContext('bitmaprenderer'). This bitmap transfer works fine until you have a device with a retina display (e.g. 2:1 physical:logical pixel ratio). Here, you get aliasing because the bitmap gets rescaled to match the physical pixel size of the retina display. Normally, this would have been handled by the scale operation on the 2d canvas context's backingStore, but when you use a bitmaprenderer context, you don't have access to this rescaling functionality.
2. 

### Webgl Context

The issues involved in producing fast, light image presentations
Where web workers and transferrable objects come in
The canvas way of doing things
Retina Display Sampling Strategy
Device Pixel Ratio
Backing Store Ratio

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