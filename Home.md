Welcome to the mkturk wiki!

### Original idea & implementation:
  Build the simplest possible code to run psychophysics remotely on a tablet. The result was a couple client side files in html/javascript that run a delayed match to sample (DMS in **index.html**) task and an automator for automatically updating the task parameters (**mturkautomator.js**). The server side was left to dropbox which not only hosted the webpage but also stored the images and data for the task.

The implemented code is very linear and very long and by no means clean or efficient. Now that this proof-of-concept system works, it requires revampling. See MMturk by shayo for a more recent implementation.


### Desirables for mkturk_v2 in order
- `Update dropbox functionality:` dropbox has released a cleaned up version of its API. mkturk will need to transition to this version. The advantage of using dropbox is that have a stable place to store data that requires little administrative overhead.

More on dropbox API v2: http://www.hnwatcher.com/r/2788001/Dropbox-API-v2-Tutorial-Benefits-of-version-2-and-how-to-integrate-it-Android

- `Image hashing:` refer to images by hashes, create single folder with image files with hashes as filenames.
- `Bluetooth capability:` integrate bluetooth capability using chrome API. Requires android marshmallow.
- `Add database functionality:` write a script to transfer data from storage location into a database. This step happens offline and may depend on server side hardware that requires within lab administrative effort.
- `long-term:` Create plugins for future RFID and weight sensors

