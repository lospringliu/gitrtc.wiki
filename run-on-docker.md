# run on docker
1. docker pull lospringliu/gitrtc
2. docker run -it -m 4G -p 8000:8000 lospringliu/gitrtc /bin/bash
3. install proper version of scmtool to /root/bin/
4. git clone https://github.com/lospringliu/gitrtc.git
5. cd gitrtc
6. follow the [document](https://github.com/lospringliu/gitrtc.git) to analyze and / or migrate rtc components to git repositories
7. important. copy the migrated git repository to somewhere on your server or network