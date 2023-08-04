Welcome to the cameras wiki!

## Introduction
This github project will hopefully explain the process and code that captures video snippets used by the @leavitt_palmer twitter account. The code shared here will need to be modified manually somewhat to run on a different system and camera angle.  

The camera used for the stop sign is made by Amcrest and it's their 2M 1080p internal camera pointed out a window. It can't be mounted outside because it has no weather protection. I have about 12 Amcrest cameras using parts of this set of software scripts in some way to store motion detect snippets.

I chose Amcrest because they're easy to find on Amazon and relatively cheap, $50 for indoor models, $60 for POE external. Their quality has improved over the years and for the most part they work but their most important feature; all video is stored locally. They are firewalled from sending anything to the Internet.

The stop sign at Leavitt and Palmer is very low traffic, about 100-150 approaches per operating day, higher in the summer lower in the winter. This allows using the on camera zone motion detect. Once the camera detects a motion it takes 5 jpeg snapshots one second apart and creates a .mp4 video file starting around 5 seconds before the motion detect and around 10-20 seconds after.

The camera gets confused in high traffic situations and can freeze and drop motion detects. If you have a situation where there's a lot of activity it would be better to not use the camera motion detect and process the entire feed on a server. This would require a different set of software which is probably can be found somewhere here on github.

## Setup
Which brings us to setup.

Amcrest cameras can store file to a local removable SD card on the camera or it can send files to an FTP server off site. We use FTP which will be explained more in Chapter 1 section of the code. The code listed here uses a Linux server running vsftpd daemon which is the most common FTP server for Linux. Any Linux distro can do this. You can get FTP server software for Windows.

FTP allows the camera to transfer files automatically to a server that can further process them unattended. FTP credentials are sent in the clear (unencrypted) meaning anyone who snoops the network can become a camera user. Unix is designed to be multi user and there are ways to make it more secure but it is a risk. The upside of FTP is in its simplicity.

I always connect cameras via wires. Wireless works most of the time but fails a lot. Cutting wireless out of the equation using a physical wire to a server or network switch is very reliable. If on a non-wifi subnet that lessens the chance of someone snooping usernames and passwords.

### Amcrest 2M 1080p camera 
You can get on Amazon for $50. I always set a static IP on a 192.168.x. private subnet. Static IPs simplifies things for the network server. I pick an IP range for the cameras. For example: Camera number 6 would be base camera IP + 6. If base camera IP was 192.168.0.200 then IP for camera number 6 would be 192.168.0.206. Keep it Simple.

Next you have to set in the camera the FTP server IP address as well as the camera user that you created there. Click Test and hope it says passed. More on setting up FTP on the server will be updated here.

Once you have your angle set then go to the Motion Detect and choose a small area to trigger the motion detect. You don't want it too sensitive so that it triggers all the time, Filtering approaches will be covered in Chapter 2 of the code explainer.

### An FTP server
Linux is the easiest since vstftpd, and FTP server, is almost always included in every base distro. All linux distros have bash and perl. There's nothing exotic in any of these scripts so old versions of perl and bash will probably work. Most this code was developed under Ubuntu 18.04. 

Will need to install the DBI module for perl <insert instructions here>

Windows can run an FTP server and theoretically run bash and perl scripts but don't know how that would be done.

Sqlite3, or some kind of sql database is required for Chapter 4 of the scripts: Slice,Dice,and Database.

Each of the four Chapters will be code that reads from a disk, processes that data, then writes to a disk for the next Chapter to deal with. 

## Chaper 1: Moving files.
A nice thing about this camera is that they store them in an .mp4 format that almost all video editing software can read. The not so nice is where and how they store it. This Chapter will describe the cmove program which stands for camera move. It's usage is:

`cmove camera#`

The uploaded file is called `cmove4.sh` and is the most current version of `cmove`. The script starts out like this which you'll need to edit. Since script works I'm uploading as is and will try and explain it here.
```
     BASE="/home/mea/cams" 
     LOG=$BASE/cron.log ;
     CAMLOG=$BASE/none.log ; # init this!
     mydate=$( date +%Y%m%d%H%M ) ;
     CAMNUM="none" ; # this is arged
     mytype="mp4" ;
     DUMP="/tmp/dump/dump" ;
```

BASE is where your all your camera directories are located. Camera6 directory would be at $BASE/camera6.
LOG and CAMLOG are log files. Since this script is called by a Unix cron job the normal LOG writes appends cron.log.

The DUMP directory gets made if not there and used to move files needed for deletion. Moving is preferable to deletion in case of a bug in this script. The DUMP directory gets cleared out periodically via the OS.