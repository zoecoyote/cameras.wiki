Welcome to the cameras wiki!
## Preamble
This code was written a long time ago in bash and perl and hasn't been updated or changed because it manages all my cameras with little effort on my part.

The code I'm sharing should be completely rewritten from ground up and simplified. I'll try and explain it the best I can.

## Introduction
This github project will hopefully explain the process and code that captures video snippets used by the @leavitt_palmer twitter account. The code shared here will need to be modified manually somewhat to run on a different system and camera angle.

This project will be split into 4 chapters:

* Chapter 1: Moving Files
* Chapter 2: Filtering Approaches
* Chapter 3: Reviewing
* Chapter 4: Slice,Dice,and Database

The camera used for the stop sign is made by Amcrest and it's their 2M 1080p internal camera pointed out a window. It can't be mounted outside because it has no weather protection. I have many other Amcrest cameras doing other tasks. All cameras utilize Chapter 1 of this project to present files in an orderly fashipn for subsequent scripts to process. Chapters 2-4 are used only by the stop sign camera.

Amcrest are easy to find on Amazon and relatively cheap, $50 for indoor models, $60 for POE external. Their quality has improved over the years and for the most part they work but their most important feature; they allow for all video to be stored locally. They are firewalled from sending anything to the Internet.

The stop sign at Leavitt and Palmer is very low traffic, about 100-150 approaches per operating day, higher in the summer lower in the winter. This allows using the on camera zone motion detect. Once the camera detects a motion it takes 5 jpeg snapshots one second apart and creates a .mp4 video file starting around 5 seconds before the motion detect and around 10-30 seconds after.

The camera gets confused in high traffic situations and can freeze and drop motion detects. If you have a situation where there's a lot of activity it would be better to not use the camera motion detect and process the entire feed on a server. This would require a different set of software which probably can be found somewhere here on github.

## Setup

Amcrest cameras can store files to a local removable SD card on the camera or it can send files to an FTP server off camera. FTP which will be explained more in Chapter 1 section of the code. The code listed here uses a Linux server running vsftpd daemon which is the most common FTP server for Linux. Any Linux distro can do this.

You can get FTP server software for Windows and run a Linux subsystem that might run bash and perl scripts but I don't know how to do that. The rest of this wiki will assume a Linux/Unix setup.

FTP allows the camera to transfer files automatically to a server that can further process them unattended. FTP credentials are sent in the clear (unencrypted) meaning anyone who snoops the network can become a camera user. Unix is designed to be multi user and there are ways to make it more secure but it is a risk. The upside of FTP is in its simplicity. 

The first step is to create a camera user so as root you would type:

`adduser cameras`

It will ask for a password which you'll have to enter into the camera's FTP setup section. Since this password can be easily snooped it doesn't have to be secure, just easy to remember. All cameras will FTP into this account using this password. 

Next you want to add your user to the cameras group:

`usermod -a -G cameras myuserid`

Now myuserid can read and write and file in /home/cameras which is where all the .mp4 and .jpeg files will be stored via FTP. The myuserid account needs to write in order to move those files instead of simply copying them. This assumes FTP is configures with group write permissions. Configuring FTP server is outside the scope of this wiki.

I always connect cameras via wires. Wireless works most of the time but fails a lot. Cutting wireless out of the equation using a physical wire to a server or network switch is very reliable. If on a non-wifi subnet that lessens the chance of someone snooping usernames and passwords.

Assume the cameras account password is compromised because it sends it in the clear via FTP. You can shut off ssh access by adding this to /etc/ssh/sshd_config

`DenyUsers cameras`


### Amcrest 2M 1080p camera 
You can get on Amazon for $50. I always set a static IP on a 192.168.x. private subnet. Static IPs simplifies things for the network server. I pick an IP range for the cameras. For example: Camera number 6 would be base camera IP + 6. If base camera IP was 192.168.0.200 then IP for camera number 6 would be 192.168.0.206. Keep it Simple.

Next you have to set in the camera the FTP server IP address as well as the camera user that you created there. Click Test and hope it says passed. More on setting up FTP on the server will be updated here.

Once you have your angle set then go to the Motion Detect and choose a small area to trigger the motion detect. You don't want it too sensitive so that it triggers all the time, Filtering approaches will be covered in Chapter 2 of the code explainer.

### An FTP server
Linux is the easiest since vsftpd, an FTP server, is included in almost every base distro. All linux distros have bash and perl. There's nothing exotic in any of these scripts so old versions of perl and bash will probably work. Most this code was developed under Ubuntu 18.04. 

Will need to install the DBI module for perl for later chapters. <insert instructions here>

Windows can run an FTP server and theoretically run bash and perl scripts but don't know how that would be done.

Sqlite3, or some kind of sql database is required for Chapter 4 of the scripts: Slice,Dice,and Database.

Each of the four Chapters will be code that reads from a disk, processes that data, then writes to a disk for the next Chapter to deal with. 

## Chaper 1: Moving files.
Moving files off where the cameras puts them and renaming them in civilized fashion for subsequent scripts to process is the most important aspect of this github. All my cameras use this script. Only the stop sign camera proceeds to Chapters 2-4.

The camera stores video files in .mp4 format that almost all video editing software can read. They're stored however in a very deep, very counterintuitive directory structure. Here is an example filename from the stop sign camera:

`/home/cameras/camera6/AMC000E9_26BK8H/2023-08-15/001/dav/09/09.23.04-09.23.26[M][0@0][0].mp4`

This is a complete path from root down. AMC000E9_26BK8H is the camera's serial number so unique. We convert date to a dateid in the format YYYYMMDD so this dateid would be 20230815. The time sequence number here would be 092304 which is 4 seconds after 9:23AM. We need to move this file path to a file in the format:

`dateid_seqnum.mp4` or `20230815_092304.mp4`



This Chapter will describe the cmove program which stands for camera move. It's usage is:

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

```
if [ ! -z $1 ] ; then CAMNUM=$1 ;
else echo "$LOGTXT no argument for cmove4.sh" >> $LOG ; usage ;
fi

```
This script needs an argument in the form of camera4 or camera14. This is because older Amcrest cameras stored data differently. We'll only cover the newer model section which eliminates a lot of code if you don't have to support the older cameras.

```
DESTREPO="$BASE/$CAMNUM/new" 
SRCREPO="/home/cameras/$CAMNUM" ;
```

DESTREPO is the directory where everything gets dumped into. This directory will be divided into day subdirectories identified by dateid (YYYYMMDD). The cmove script will create all of these.

SRCREPO is the root directory for the cameras. These root directories need to be made manually as the cameras user. I name  them camera#. You must specify that directory configuring FTP in the camera.

```
mp4files=$( find $SRCREPO | grep "\.${mytype}$" ) ;
```
This command will find complete paths below $SRCREPO of all mp4 file. The variable mytype is carried over from when files could be .mkv or .dav or whatever. Amcrest cameras settled on mp4 awhile ago. Other cameras however ...?

```
MIN_MP4_SIZE=2500000 ;
for file2 in $mp4files
do
```
Here we start a big do loop going through the mp4 files file by file to parse day and time according to the camera. It also makes a dateid directory if one hasn't been created to dump all the snippet directories identified by dateid_seqnum.

Let's move mp4 files.
```
VIDREPO=$DESTREPO/$myday ; # $DESTREPO has been checked above
if [ $debug == "off" ] ; then
        mv -n $file2 "$VIDREPO/${myday}_${mytime}.${mytype}" ;
        echo "$LOGTXT mv $file2 $VIDREPO/${myday}_${mytime}.mp4" >> $CAMLOG ;
else
        echo "$LOGTXT mv $file2 $VIDREPO/${myday}_${mytime}.mp4" >> $CAMLOG ;
fi
```
The mp4 files get moved from under cameras username to ...new/dateid directory with filename of dateid_seqnum.mp4 where seqnum is hhmmss. Dateid is an integer as well as seqnum after removing leading zeros. Useful for databases.

Now we need to process jpegs.
```
jpegfiles=$( find $SRCREPO | grep "\.jpg$" ) ;
for file2 in $jpegfiles
do
```
This do loop is a mess. Assume you're camera14 and you get this:
```
        elif [ $CAMNUM == "camera7" ] || [ $CAMNUM == "camera2" ] || [ $CAMNUM == "camera14" ] || [ $CAMNUM == "camera11" ] || [ $CAMNUM == "camera10" ] || [ $CAMNUM == "camera12" ] ; then
                myday=$( echo $file2 | awk 'BEGIN{ FS="/" }{print $(NF-3) }' | sed -e "s/-//g" ) ;
                xfile2=$( basename $file2) ;
                mytime=$( echo "${xfile2:0:8}" | sed -e "s/\.//g" ) ;
```

The extraction of myday and mytime will be their filename as myday_mytime.jpg.
```
        JPEGREPO=$DESTREPO/$myday/snaps ;
        if [ ! -d $JPEGREPO ] ; then
                if [ $debug == "off" ] ; then
                        echo "$LOGTXT mkdir $JPEGREPO" >> $LOG ;
                        echo "$LOGTXT mkdir $JPEGREPO" >> $CAMLOG  ;
                        mkdir $JPEGREPO ;
                fi
        fi
```
The JPEGREPO is where all the snapshots go which is in a subdirectory called snaps under each dateid directory in the new root directory for this camera transfer.
```
        if [ $debug == "on" ] ; then
                echo "$LOGTXT mv $file2 $JPEGREPO/${myday}_${mytime}.jpg" >> $CAMLOG ;
                echo "$LOGTXT mv $file2 $JPEGREPO/${myday}_${mytime}.jpg" ;
        else
                echo "$LOGTXT mv $file2 $JPEGREPO/${myday}_${mytime}.jpg" >> $CAMLOG ;
                mv -n "$file2" $JPEGREPO/${myday}_${mytime}.jpg ;
        fi
```
The above moves the found file under cameras into the local ...new/dateid/snaps directory.
The new directory structure would look like this for a single example snippet.
```
/home/myuser/cams/camera6/new/20240601/20240601_030000.mp4
/home/myuser/cams/camera6/new/20240601/snaps/20240601_030002.jpg
/home/myuser/cams/camera6/new/20240601/snaps/20240601_030003.jpg
/home/myuser/cams/camera6/new/20240601/snaps/20240601_030004.jpg
/home/myuser/cams/camera6/new/20240601/snaps/20240601_030005.jpg
/home/myuser/cams/camera6/new/20240601/snaps/20240601_030006.jpg
```

From here you can branch out in many directions. One day I was going to wrap this into html forms showing snapshots on a web page which would make browsing dailies easy. Instead there's a shell script called play_3.0.sh that should work but I haven't cleaned it or made it user friendly.

The play script requires ffplay which comes with the ffmpeg package that is needed in later Chapters. The program feh is called to display snapshot jpegs. It is quick and simple and can be installed by:
```
apt install ffmpeg
apt install feh
```
That is all for now. The next chapter will cover filtering that is used by camera6, the stop sign camera. Filtering uses the 5 snapshots to determine if it's an approach or something else. This normally eliminates around 2/3 of all camera snippets. In a normal summer day the stop sign camera gets 450 triggers and filtering cuts it down to around 150. In the winter that number is down to 100.

## Chapter 2 Filtering
### Preamble

The Unix Way is another way of saying Keep It Simple (KISS). Here's a good summary from Wikipedia.

![image](https://github.com/zoecoyote/cameras/assets/7065258/8afabe8b-57ab-4b53-a1bf-9763c7ee2716)

Each chapter is a set of programs that perform one function setting up data for the next set of programs. This chapter covers Filtering out all triggered events that aren't approaches. Half of all vehicles that trigger the camera will be traveling inbound.

I wrote these scripts many years ago and they work even though the code is a bit of a mess. I'm uploading as is, the code that works, and will try and explain it as best as possible here.

The code assumes a setup where camera root directories are stored in /home/mea/cams/camera6 ( for the stop sign camera ).
The filtering code assumes you moved a day of .mp4 files into /home/mea/cams/camera6/new which is structured with .mp4 files underneath and a snap directory containing all the dateid_seqnum.jpg files.

This directory structure is used by the play_3.0.sh script that allows you to browse videos by displaying snapshots. All cameras follow this structure. When we move videos around to a another directory that directory will follow this structure so play_3.0.sh can be used on any of them, for reviewing of debugging purposes.

Filtering will take new 'new' directory and separate files into the following 2 directories
* $C6/postsort -- contains all the selected approaches 
* $C6/kicked-dateid -- contains snippets that aren't approaches and should be deleted. 

None of these scripts delete anything. Deletion has to be done manually, outside the scope of this project.

This chapter introduces the following files:
* clean.sh -- this script just moves files into /tmp/dump that are outside the time limits for the season.
* mkarray4.sh -- the main called shell script that should be rewritten in perl or python
* showdata.sh -- helper script to analyze compare data
* sortvdata.pl -- called by showdata.sh, used to determine which videos to kick and keep
* process.sh -- called by mkarray4.sh, used to process move statements made by showdata.sh (it's a mess!)
* n1.dat,n2.dat ... -- text example data for illustrative purposes

The cron job that runs at 11:25pm every night does Chapter 1 and 2 by doing this:
```
BASE="/home/mea/cams" ;
$BASE/camera6/clean.sh new ;
$BASE/cmove4.sh camera6 >> $LOG ;
$BASE/camera6/mkarray4.sh new >> $LOG ;
```
All the other cameras just do $BASE/cmove.sh and then run a rotate.sh script to clean out the old.

BTW: My scripts are all over the place and should be stored in one place which is not good but it is what it is. I'm uploading the code as is because it works and changing anything could make it not work and cause me headaches. So let's get to it starting with mkarray4.sh.

### mkarray4.sh
```
Usage: ./mkarray4.sh dirname
```

dirname is the root directory called 'new' in Chapter1 where all the .mp4 and .jpg files where moved to.

This script takes the first three snapshots called N N1 and N2 and divides them each into 10x10=100 sections, labeled schmoo_000.jpg to schmoo_099.jpg and stores them in /mnt/tmpfs.
```
sudo mkdir /mnt/tmpfs
sudo chown myuserid:myuserid /mnt/tmpfs
```
The above directory must be made manually. That directory can be anywhere. The code uses /tmp/tmpfs because awhile ago I was mounting a tmpfs RAM disk to speed things up a bit.

The below image shows how mkarray4.sh fits into the picture. 
![image](https://github.com/zoecoyote/cameras/assets/7065258/1aea6721-a4e3-4951-ab30-9185e046f7ac)

It takes the first three jpeg snapshots and runs them through convert, part of ImageMagick, as shown below.

![image](https://github.com/zoecoyote/cameras/assets/7065258/4cc789de-bee4-4606-a7c4-d8490f261ded)

You can install imagemagick on Ubuntu by typing this:
```
sudo apt install imagemagick
```

The convert command throws 100 jpegs into /mnt/tmpfs/N,N1,and N2 directories. The /mnt/tmpfs could be any directory you choose. It's just the directory in the code.

N is the trigger snapshot, N1 is +1 second, N2 +2 seconds. We only need to see two transitions. The N<->N1 transition and N1<->N2 transition are compared using the compare command in ImageMagick. 
```
mycmp=$(compare -metric MAE $file1 $file2  null: 2>&1 ) ;
```
This is done 100 times for each of the two transitions. The data for this is stored in an array directory called $ADIR in the code. The stop sign camera stores it in camera6 root directory which is called $C6. The array directory must be made manually and it must be there.

There is a lot of code surrounding the above compare statement to cycle through all the jpegs.

In each dateid_seqnum you end up with 4 files:
```
n1.dat
n1_visual.dat
n2.dat
n2_visual.dat
```
The n1.dat and n2.dat are used by the next program and look like this:

![image](https://github.com/zoecoyote/cameras/assets/7065258/5c65b29f-452f-4cdd-ad7f-c5a050f5d6f1)

These show the differences between the two images in their zone.

The n1_visual.dat and n2_visual.dat show the same data but easier to see.
![image](https://github.com/zoecoyote/cameras/assets/7065258/328b8749-d026-43f2-bc6c-51d936228349)

All 100 differences can be seen for this transition. The visual data was used to debug all of this as we move onto the script figuring what to keep and what to kick.

The mkarray4.sh script calls a script called showdata.sh. 
```
showdata_fh="$C6/mkarray4.dat
SHOWDATA="$C6/bin/showdata.sh" ; # showdata script
$SHOWDATA  $daydir  > $showdata_fh ;
```
This script will process n1.dat and n2.dat files and determine whether it's an incoming or outgoing car of something else. Incoming cars will have lots of disturbance on the right hand side of the image in the first transition and lots in the second.

Approaching cars will have lots of disturbance in the first transition and then second. We want the the approaching and not the incoming or something else. The showdata.sh script will do that with the help from sortvdata.pl
```
# $BASE is your camera root directory
SORTVDATA="$BASE/bin/sortvdata.pl" ;
cat $BASE/tmp.dat | $SORTVDATA   > $BASE/tmp1.dat ;
```
The tmp1.dat file will look something like this:
```
0 1 0 2 2 1 0 0 0 0 
0 0 1 1 1 1 0 0 0 0 
0 1 -1 1 1 0 0 0 0 0 
3 6 4 4 -3 2 6 4 2 0
kicked
reason: k2total=4
end ---------
```
This was a 2nd transition and you can see from the numbers output by sortvdata.pl there is disturbance on the left and little on the right which means incoming car so kick this .mp4. The showdata.sh script will then move the file to a kicked directory where it can be spot checked later if necessary.

The image above showing interaction between the script is somewhat misleading when it comes to moving files. Moving files was a big problem when getting all of this to work because if something went wrong and the script moved all the files I would have to untangle the mess by moving everything back and start over. So instead of moving the showdata.sh script simply write the move statements into a file for another script called process.sh to interpret later. This allowed me to debug without screwing up the filesystem.

If I were to rewrite this code I would eliminate process.sh and consolidate showdata.sh. But for some reason all of this works and I have had little incentive to screw it up by "fixing" it. :-)

![image](https://github.com/zoecoyote/cameras/assets/7065258/b62a40f0-0981-46a1-afbb-53e995161cd6)


This code was written so long ago I can't completely describe how it works but it took some time tuning the sortvdata.pl script. The showdata.sh script has debug commands 'show' and 'showarray' used to tune and debug sortvdata.pl. Rewriting all this from scratch could simplify things a lot.

I would rewrite the bash scripts and do it mostly in perl ( or python if you prefer ). Bash is good for managing file systems and executing OS commands but terrible when it comes to crunching data.

That is all for Filtering which takes ~450 triggered events down to 150 in the summer and ~300 events down to 100 in the winter months. Chapter 3 covers Reviewing the selected snippets in the 'postsort' directory.

## Chapter 3 Reviewing
Each day code from Chapters 1 and 2 are executed in a Unix cron job filling the postsort hopper with 100+ 20-30 second videos of all objects approaching the stop sign eliminating 2/3 of the total taken. And the code works well -- they almost all are approaches with few false positives and negatives.

The next chapter is very CPU intensive in that it breaks down each video into frames and counts how many from trigger to crosswalk. It takes ~20 seconds to process each video. The postsort set contains people, bikes, sometimes birds approaching and cars going slowly ( and sometimes they do stop ). We need to reduce this further to present chapter 4 with a clean set and we don't want to become a data hoarder. My arbitrary number was to get it down to around 20/day or 600/month.

Now that we have a good set of approaches this Chapter was supposed to run code to detect disturbance in the snapshot_2 <-> snapshot_3 transition. If a car hit this transition they were going very fast. Using the play_3.0.sh script already published in Chapter 1 I began to review this manually to get an idea how to code it.

The original purpose of this camera was to produce a monthly 3 minute video ( 30 6 second snippets or 1 snippet/day ) to Everyblock which always stirred controversy. Everyblock shuttered in 2018 right when I was coding this. Using the play_3.0.sh script I could manually fly through a day of snapshots in a couple of minutes and discovered the most interesting videos, the ones with pedestrians, would get filtered out never to be seen with an automated script.

This Chapter will simply cover the play_3.0.sh script the I still use to manually separate videos into buckets for Chapter 4. Chapter 4 code will be the most of all chapters in this project.

### play_3.0.sh

My versioning of code is rudimentary. The play_3.0.sh script is the third major revision written in bash. It is a mess and it should have been written in perl because bash is backwards for coding a UI but that's what I started with and simply let it evolve. I'm posting all this code as is because it works, I'm using it now, and if I wait until I rewrite it it will never get done.

In Unix I organize like this:
```
PATH=$PATH:$HOME/bin
ln -s $PATHTOCODE/play_3.0.sh $HOME/bin/play
```
PATH command should go into a .profile or something.  Then to run the code for the postsort hopper by
```
play postsort
```
You can run play on any directory structured as described in Chapter 2. Every directory videos get moved to by this and other scripts follow the same structure so you can use play on any of them. Here's an example menu using play.

![image](https://github.com/user-attachments/assets/170bd92a-ce67-45bc-9067-bce805f06132)

This is the bottom half of a screenshot taken today. Enter the number will bring up the list of videos for that day. Since I'm two weeks behind reviewing right now the latest day is #14. Let's start at the top and enter 1 into the dialog box.

![image](https://github.com/user-attachments/assets/91fcc72d-b886-448f-a1b2-a438f771deb4)

This is the bottom of the list where you enter the video start. Once you enter a start # it automatically shows the trigger snapshot. You can then hit the arrow key to move to the next or hit q which exits the snapshot view returning you this this prompt.

![image](https://github.com/user-attachments/assets/b2e69404-d00b-49cc-97d2-682115328777)

If you hit return here it sends the video into a tmp directory and brings up the next video automatically. This is how you can cycle through 100+ snapshots very quickly. If you click the letter d then return it sends the video into a directory called "cstop." The letter d was chosen because of its location on the keyboard making it easy to send fast cars into the cstop directory for Chapter 4 processing. A directory called bstop is used for pedestrian interactions but that must be typed in full. I also keep a directory of trucks, bikes, cargo bikes, me , etc.
If you type a name into the prompt it will send the video into a custom directory. 

**Note**: The current text menu is misleading with old stuff, like "tag twitter," not supported in play_3.0.sh. Tagging twitter vids comes in Chapter 4 "Slice,Dice,and Database."

So that's the UI. A little clunky but it works and how I quickly sort through ~150 videos/day in summer and ~100/day in winter. I can get through an entire week in about 15 minutes.

All of this can be easily converted into html for showing the first three snapshots in a form to choose fomr. You can easily set up an apache html server on any Linux box to host this internally. I might do this someday -- perhaps after writing up Chapter 4 of this project.

## play_3.0.sh walk through

Let's step through important sections of the play code.



















