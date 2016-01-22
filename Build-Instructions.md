Linux:
WebPhonon requires Qt 4.7 or higher, Phonon with the GStreamer backend and MySQL client libraries to be installed beforeyou can compile it.
First download the and extract source tarball from the github page or clone the repository.

``git clone https://www.github.com/Zakrov/WebPhonon.git``
Then change the directory to the directory of the cloned repository or to the directory you extracted the source archive.
Here, create a build directory for storing the build files.

`mkdir build`
`cd build`
`cmake .. -DCMAKE_INSTALL_PREFIX=/usr`

`make`
`sudo make install`
WebPhonon can is also available as RPM DEB and Windows EXE binaries on Sourceforge [here](http://sourceforge.net/projects/webphonon/)
