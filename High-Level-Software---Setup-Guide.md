Note that you should do everything in 64-bit. If it doesn't work, talk to @msebek. 

<s>## Installing Eclipse Luna and the JDK</s>

<s>Eclipse: http://www.eclipse.org/luna/</s>

<s>Pro-tips: Copy the extracted folder into C:\Program Files\Eclipse, in order to make it look like a normal program. </s>

<s>JDK: Install the JDK, latest version of 7. </s>

<s>## RxTx</s>
<s>We use rxtx for communicating between the arduino and the java program over serial. </s>

<s>To install this, locate rxtx-2.1-7-bins-r2.zip on the interwebs through googling. </s>

<s>Suggested link: http://www.jcontrol.org/download/rxtx_en.html</s>

---
**2016 Guide**

1. Install the Java 8 version of the JDK
2. Install [IntelliJ IDEA Ultimate Student Edition][1] (or download the community edition)
3. `git clone https://github.com/CMU-Robotics-Club/RoboBuggy.git`
4. `cd Robobuggy/real_time/surface_src/java_src`
5. `./gradlew eclipse`
6. Follow the steps at [Eclipse -> Intellij Migration][2] to open the project in Intellij IDEA

[1]:https://www.jetbrains.com/shop/eform/students
[2]:http://stackoverflow.com/documentation/intellij-idea/1734/introduction-to-intellij-idea/8457/migrating-from-eclipse#t=201609182143390995395

