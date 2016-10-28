Welcome to the mkturk wiki!

### Original idea & implementation:
  Build the simplest possible code to run psychophysics remotely on a tablet. The result was a couple client side files in html/javascript that run a delayed match to sample (DMS in **index.html**) task and an automator for automatically updating the task parameters (**mkturkautomator.js**). The server side was left to dropbox which not only hosted the webpage but also stored the images and data for the task.

The implemented code is very linear and very long and by no means clean or efficient. Now that this proof-of-concept system works, it requires revampling. See MMturk by shayo for a more recent implementation.


### Desirables for mkturk_v2 in order
- `Update dropbox functionality:` dropbox has released a cleaned up version of its API. mkturk will need to transition to this version. The advantage of using dropbox is that have a stable place to store data that requires little administrative overhead.

[More on dropbox API v2](http://www.hnwatcher.com/r/2788001/Dropbox-API-v2-Tutorial-Benefits-of-version-2-and-how-to-integrate-it-Android): http://www.hnwatcher.com/r/2788001/Dropbox-API-v2-Tutorial-Benefits-of-version-2-and-how-to-integrate-it-Android

- `Image hashing:` refer to images by hashes, create single _**images**_ folder (image repository) with image files with hashes as filenames.
- `Image-to-Task mapping:` Task specifies image groupings which are stored in a multi-image file called a pack. An arbitrary number of image to task mappings can be made and are stored separately in _**task_images**_ folder. Image packs thus express the task structure in a way that is more transparent much like image folders in mkturk_v1 but with the flexibility of a hashed image repository.
- `Inclusive Task Structuring:` Task is a set of screens with rules between screens. Each screen is a container of precisely specified images (x,y,t). This structure ideally will accommodate DMS, Go-No Go, SR, and N-back tasks.
- (COMPLETED) `Bluetooth capability:` integrate bluetooth capability using chrome API. Requires android marshmallow.
- `Async/Await:` syntax sugar on top of generators to make promise code more readable [google] (https://developers.google.com/web/fundamentals/getting-started/primers/async-functions), [microsoft](https://www.eternalcoding.com/?p=1942)
- `Add database functionality:` write a script to transfer data from storage location into a database. This step happens offline and may depend on server side hardware that requires within lab administrative effort.
- `Long-term:` Create plugins for future RFID and weight sensors

