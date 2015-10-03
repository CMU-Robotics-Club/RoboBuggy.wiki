Linux

Download the appropriate deb: https://packages.debian.org/jessie/librxtx-java
AMD64: https://packages.debian.org/sid/amd64/librxtx-java/download

Use `dpkg --install <filename>` to install

Per this: http://ubuntuforums.org/showthread.php?t=1747382 it looks like you'll need to then do the following:

Right click on the project, and add Jar/Folder to the build path:
`/usr/share/java/RXTXcomm.jar`

Then, within that very .jar, you'll need to point it to the native library (.so) folder located at:
`/usr/lib/ini`

Also, you might need this line:
`System.setProperty("gnu.io.rxtx.SerialPorts", PORT_NAME);`
which will make sure that rxtx is able to read the serial port. Otherwise you'll have to create a symlink.

Also, here's a link to the FAQ:
`http://rxtx.qbang.org/wiki/index.php/FAQ`