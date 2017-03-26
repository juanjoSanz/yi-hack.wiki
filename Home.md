
# Possible changes: (evaluation / PoC needed)

## Integration of changes from other developers

### HTTP Control interface

https://github.com/SnakeSel/YiHome_camera_http/tree/master/test

View camera entries
Enable / disable some services (FTP, Telnet, RTSP)
Set watch time zone
Backup the camera


## crontab configuration in equip_test.sh


## Compile binaries for Yi Camera

    # uname -a
    Linux (none) 3.0.8 #1 Wed Apr 30 16:56:49 CST 2014 armv5tejl GNU/Linux
    
    # cat /proc/cpuinfo 
    Processor       : ARM926EJ-S rev 5 (v5l)
    BogoMIPS        : 218.72
    Features        : swp half thumb fastmult edsp java 
    CPU implementer : 0x41
    CPU architecture: 5TEJ
    CPU variant     : 0x0
    CPU part        : 0x926
    CPU revision    : 5
    Hardware        : hi3518
    Revision        : 0000
    Serial          : 0000000000000000

How to compile binaries?

    -march=armv5   ?
    static build   ?

http://stackoverflow.com/questions/18548230/cross-compiling-for-arm-armv5tejl

## Home Assistant Integration
ideas?

## sshd server 
To be able to send commands easily, it would be nice to have sshd server instead of unsecure telnetd (other option would be using expect language)
Dropbear ssh may be light enough to run on yi cameras
https://matt.ucc.asn.au/dropbear/dropbear.html

### Advantages of using sshd
1. Replacement for telnet 
2. Replacement for ftp  
3. sshfs - mount a remote filesystem?
4. Security
5. Easy automation, sh/scp commands can be called remotely in a secure and easy way

### Compile dropbear for armv5

    (test 1) ./configure --host=arm-linux-gnueabi --prefix=/ --disable-zlib CC=arm-linux-gnueabi-gcc LD=arm-linux-gnueabi-ld

    (test 2) ./configure --host=armv5tejl-linux-gnueabi --prefix=/ --disable-zlib CC=armv5tejl-linux-gnueabi-gcc LD=armv5tejl-linux-gnueabi-ld


    make

## Busybox

current version ( Hi Linux ) armv5 arch

    # uname -a
    Linux (none) 3.0.8 #1 Wed Apr 30 16:56:49 CST 2014 armv5tejl GNU/Linux
    # /bin/busybox | head -1
    BusyBox v1.16.1 (2012-10-22 16:45:54 CST) multi-call binary.

test -- binary https://busybox.net/downloads/binaries/

    # ./busybox-armv5l  | head -1
    BusyBox v1.26.2 (2017-01-10 16:10:07 GMT) multi-call binary.
    # ./busybox-armv5l ls
    Segmentation fault
    # ./busybox-armv5l ls -l
    Segmentation fault
    # ./busybox-armv5l echo 
    Segmentation fault

Segmentation fault --- why? (to-do)