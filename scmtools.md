#https://github.com/rtcTo/rtc2git/wiki/configure-RTC-CLI

### install scmtools
1. browse https://jazz.net/downloads/rational-team-concert
2. click the proper version suitable for your server
    1. then click "All Downloads"
    2. browse to "Plain .zip Files", "SCM Tools"
    3. download regarding your platform
3. unzip download .zip file
4. copy everything in jazz/scmtools/eclipse/ to ~/bin/
5. edit ~/bin/scm.ini , uncomment line #2 and #3, replace line #3 as: /opt/ibm/java/jre/bin/java
6. edit ~/bin/scm.ini , replace java heap size 512M to 3072M

### Scmtools requires IBM JDK to work properly
- on Mac OS X, install IBM JDK 1.6
- on Linux, install IBM JDK 1.8, and modify scmtools/eclipse/scm.ini to use IBM version of java (-vm
 /opt/ibm/java-x86_64-80/bin/java for example)

### increase java heap size for big streams
- on Mac OS X, change scmtools/eclipse/scm to -Xmx3072m
- on Linux, change scmtools/eclipse/scm.ini to -Xmx3072m

### lscm COMMAND -j 
- return JSON result