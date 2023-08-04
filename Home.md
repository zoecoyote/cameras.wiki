Welcome to the cameras wiki!

## Introduction
The purpose of this github project is to explain the process used to create snippets used by the @leavitt_palmer twitter account. The code shared here needs to be modified manually to run on a different system. 

The camera used for the stop sign is made by Amcrest and it's their 2M 1080p internal camera pointed out a window. It can't be mounted outside because it has no weather protection. I also have several external Amcrest Power Over Ethernet cameras mounted outside. All cameras are run in some way by this set of software scripts.

I chose Amcrest because they're easy to find on Amazon and relatively cheap, $50 for indoor models, $60 for POE external. Their quality has improved over the years and for the most part they work.

The stop sign at Leavitt and Palmer is very low traffic, about 100-150 approaches per operating day, higher in the summer lower in the winter. This allows using the on camera zone motion detect. Once the camera detects a motion it takes 5 jpeg snapshots one second apart and creates a .mp4 video file starting around 5 seconds before the motion detect and around 10-20 seconds after.

The camera gets confused in high traffic situations and starts dropping out. If you have a situation where there's a lot of activity it would be better to not use the camera motion detect and process the entire feed on a server.

## Setup
Which brings us to setup. There are many ways to do this. Here's my current setup.

Amcrest 2M 1080p camera which you can get on Amazon for $50.

A Ubuntu 22.04 Linux FTP server.
The key to this entire operation is acquiring the video and snapshot file from the camera. There are two ways to do this on the Amcrest cameras: 1) Write to an SD Card plugged into the camera or 2) FTP the video and snapshot files to an FTP server.

Option 1 requires manual work. Option 2 allows for 


This wiki will explain the process in 4 chapters:

### Chaper 1: Moving files.

