Welcome to the mkturk wiki!

### Original idea & implementation:
  Build the simplest possible code to run psychophysics remotely on a tablet. The result was a couple client side files in html/javascript that run a delayed match to sample (DMS in **index.html**) task and an automator for automatically updating the task parameters (**mturkautomator.js**). The server side was left to dropbox which not only hosted the webpage but also stored the images and data for the task.

The implemented code is very linear and very long and by no means clean or efficient. Now that this proof-of-concept system works, it requires revampling. See MMturk by shayo for a more recent implementation.


### Desirables for mkturk_v2 in order
- `Maintain dropbox functionality:` dropbox has released a cleaned up version of its API. mkturk will need to transition to this version. The advantage of using dropbox is that have a stable place to store data that requires little administrative overhead.
- Image hashing: rely on a single folder with image files stored using hashes.
- Separation of subject & task parameter files: create a parameter file for each subject as well as a day-to-day task settings file
- Bluetooth capability: integrate bluetooth capability using chrome API. Requires android marshmallow.
- Expand to database functionality: write a script to transfer data from storage location into a database. This step happens offline and may depend on server side hardware that requires within lab administrative effort.
- Create plugins for future RFID and weight sensors

