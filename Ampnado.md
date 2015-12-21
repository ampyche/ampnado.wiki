Ampnado is database driven music/movie streaming server, written in python.  Ampnado is being developed to solve the problem of having a couple of TB's of mp3's and an unwillingness to pay $1000+ per year to host my mp3 collection in the cloud.  Ampnado is mainly intended for use on your home WiFi system, so you can listen to all those mp3's on your desktop, tablet or phones web browser.  If you are running a modern version of Chrome or FireFox, for example, there is no need to download any special app or program, just simply use the devices web browser. 

Ampnado has been developed on Debian and Ubuntu, and deploys easily on the Raspberry Pi running Raspbian.  I'm sure Ampnado can run on other distribution, however I have not tested this.  Windows users your on your own, I haven't used Windows since the release of XP so...

**Requirements:**
1 You will need to install the following additional packages.
2 Python3 (if not already installed, ampnado will not run on python2)
3 pymongo (bindings to the database)
4 mongodb (the database)
5 python-tornado (asyn web server)
6 python-PIL (for image processing)
7 python-mutagen (for music tags reading)
8 FFmpeg (for music and movie transcoding)

**## Screen Shots:**

[Login](https://drive.google.com/file/d/0Bz-1vjr36iXqTFBxOURrMUg0S28/view?usp=sharing), [Home Page](https://drive.google.com/file/d/0Bz-1vjr36iXqMWJsajFsWlQ2azQ/view?usp=sharing)