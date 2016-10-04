Welcome to the mkturk wiki!

# ### # Original idea & implementation:
  Build the simplest possible code to run psychophysics remotely on a tablet. The result was a couple client side files in html/javascript that run a delayed match to sample (DMS in **index.html**) task and an automator for automatically updating the task parameters (**mturkautomator.js**). The server side was left to dropbox which not only hosted the webpage but also stored the images and data for the task.

The implemented code is very linear and very long and by no means clean or efficient. Now that this proof-of-concept system works, it requires revampling. See MMturk by shayo for a more recent implementation.