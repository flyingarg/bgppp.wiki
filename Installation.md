#Checkout
Checkout the code using git. The checkout folder will be bgppp. 
`git clone "https://github.com/flyingarg/bgppp.git"`

#Build
1. Install java(preferably sun jdk_1.7 and NOT open_jdk).
2. Install maven.
3. Check installations, must output be similar to the following. irrespective of windows or linux.
`rajumoh@rajumoh-laptop protoprocessor$ java -version
java version "1.7.0_60"
Java(TM) SE Runtime Environment (build 1.7.0_60-b19)
Java HotSpot(TM) 64-Bit Server VM (build 24.60-b09, mixed mode)
rajumoh@rajumoh-laptop protoprocessor$ mvn --version
Apache Maven 3.1.1 (0728685237757ffbf44136acec0402957f723d9a; 2013-09-17 18:22:22+0300)
Maven home: /repo/Executables/apache-maven-3.1.1
Java version: 1.7.0_60, vendor: Oracle Corporation
Java home: /repo/Executables/jdk1.7.0_60/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "3.13.0-44-generic", arch: "amd64", family: "unix"`
4. `cd bgppp`
5. Download all the important jars to run eclipse. Use the following command 
`mvn eclipse:eclipse`
6. Build the project
`mvn clean install`

#Running the applications
Once the application build successfully, we can run the application in linux in the following manner.
`cd bgppp/protocolprocessing`
`cp config-bgp target/; cd target/`
`sudo java -jar protocolprocessing-1.0-SNAPSHOT-jar-with-dependencies.jar`

**WARNING:** The application at present runs only in linux, one can make it run in windows, but then we will have to make changes to `WrappedHash.java` on lines 37 and 67 and make sure that the network interfaces get created in windows when the application runs. Once might need to run it as admin in windows. If interested one can explore the [netsh](http://www.microsoft.com/resources/documentation/windows/xp/all/proddocs/en-us/netsh.mspx?mfr=true) project.