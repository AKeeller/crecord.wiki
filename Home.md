# crecord - record video streams from IP cameras

v0.4.3, 2018 November 12

## Synopsys

**crecord**
_record_
[`-h` | `--help`]
[`-c`] [`-L`] [`-q` | `--quiet`] [`-l` | `--log`]
[`-r` | `--dry-run`]
[`-t` _segment\_time_]
[`-p` _port_]
[`-d` _destination\_folder_]
[`-s` _segment\_start\_number_]
[`-P` _path_]
[`-u` | `--username` _username_]
[`-w` | `--password` _password_]
[`-f` | `--filename` _filename_]
_IP_Address_

**crecord**
_delete_
[`-h` | `--help`] [`-y`]
[`-d` _destination\_folder_]
[`-m` _min_]
[`-f` _format_]

**crecord**
_uninstall_

## Description

**crecord** (camera-record) is a utility meant to record video streams from security IP cameras. However, you can use it to record any kind of video stream from the web.  
**crecord** has three verbs: _record_, _delete_, _uninstall_. We are going to discuss each of them in this section; you can find some examples below.

### record

_record_ is the main verb. It's purpose is to record a video stream from a given ip address or url. It supports many options and you can find them all later in this document.

### delete

Use this if you want to delete your recordings. I suggest to use _delete_ in crontab.

### uninstall

Use this verb to completely uninstall **crecord**. Note that this won't delete your recordings.

## Options


### record


* **-h, --help**  
  Print help message.
* **-t segment_time**  
  Split recordings in different files of _segment\_time_ seconds.
* **-p _port_**  
  Set network destination port number. Default is 554 (RTSP).
* **-d _destination\_folder_**  
  Set where to output recording files. Default is _._
* **-c**  
  If _destination\_folder_ does not exist, create it.
* **-l, --log**  
  Enable logging to a file called log.txt. You can find it in _destination\_folder_.
* **-s _segment\_start\_number_**  
  File names have an iterate number which starts from 0 by default. You can change this behaviour and start from any number.
* **-P _path_**  
  Set the RTSP path.
* **-L**  
  Enable loop execution. It is useful for infinite length streams or if the stream has frequent interruptions, in this case, **crecord** restarts automatically and immediatly retry to record the stream.
* **-u, --username _username_**  
  Set RTSP username.
* **-w, --password _password_**  
  Set RTSP password.
* **-f, --filename _filename_**  
  Set output filename. Default to IP_Address.
* **-q, --quiet**  
  Enable quiet mode.
* **-r, --dry-run**  
  Run a simulation of crecord.

### delete


* **-h, --help**  
  Print help message.
* **-y**  
  Say yes to all.
* **-d _destination\_folder_**  
  Say where files to delete are located.
* **-m _min_**  
  Delete files older than _min_.
* **-f _format_**  
  Delete files with extension _format_. Default is mp4.

## Examples

To record a video stream from `192.168.0.42`

    $ crecord record 192.168.0.42


Nifty, huh?

To record a video stream from `192.168.0.42/v1`

    $ crecord record -P 'v1' 192.168.0.42

To record a video stream for 15 minutes from `192.168.0.42/v1_hd` and save recordings to `/mnt/HDD/street/`

    $ crecord record -P 'v1_hd' -t 900 -d '/mnt/HDD/street/' 192.168.0.42

To record a video stream of infinite length from `192.168.0.42` and split it in chunks of 30 minutes.

    $ crecord record -t 1800 -L 192.168.0.42

To delete recordings older than 24 hours (=1440 minutes) from `/mnt/HDD/bathroom/`

    $crecord delete -m 1440 -d /mnt/HDD/bathroom/

## Author

Written by Alberto Amoruso.

## Reporting Bugs

Report bugs to <alberto@amoruso.dev>.