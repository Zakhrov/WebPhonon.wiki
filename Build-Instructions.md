Linux:
WebPhonon requires Qt 4.6 or higher, Phonon with the VLC backend, WebKit and MySQL client libraries to be installed beforeyou can compile it.
First download the and extract source tarball from the github page or clone the repository.

``git clone https://www.github.com/Zakrov/WebPhonon.git``
Then change the directory to the directory of the cloned repository or to the directory you extracted the source archive.
Here, create a build directory for storing the build files.

`mkdir build`
`cd build`
`qmake ..`

If your distribution has both qt4 and qt5 you may need to issue this command instead:

`qmake-qt4 ..`
`make`
`sudo make install`
