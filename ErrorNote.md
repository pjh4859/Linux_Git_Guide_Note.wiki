# Welcome to the Linux_ErrorNote wiki!
## System Error
###  1.WIFI Error Note
1. Raspberry pi 3B 라즈비안 OS 에서 수동 IP 를 받았을 때, DNS 서버를 못 받아와서 `apt-get` 등이 안되는 문제.  
 우선 고정 IP 를 받아오는 것은 `sudo nano /etc/dhcpcd.conf` 에서  
interface wlan0  
static ip_address=192.168.0.10/24  
static routers=192.168.0.1  
static domain_name_servers=192.168.0.1 8.8.8.8 8.8.4.4  
식으로 추가해 주면 된다.  
static domain_name_servers 에서 뒤에 8.8.8.8 과 8.8.4.4 를 붙여주지 않았을 때  
`/etc/resolv.conf` 안에 nameserver 에 8.8.8.8 과 8.8.4.4 가 매 부팅시 추가되지 않기 때문에 문제가 생긴다.  
즉, 해결방법은 `/etc/dhcpcd.conf` 에 static domain_name_servers 를 잘 추가해 주면 된다.  

### 2. root 계정 활성화 및 ssh 연결 방법
1. `sudo passwd root` 로 비밀번호를 설정하며 root 계정을 활성화시킨다.
2. `sudo vi /etc/ssh/sshd_config`  에 접속하여 `/Root`로 검색하면 `#PermitRootLogin ~~` 을 `PermitRootLogin yes #~~`로 바꿔준다.

### 3. 자원이 적은곳에서 compile 해야 할 때.
* 예를 들면 라즈베리파이와 일반 pc 가 있을 때, arm cpu 가 든 라즈베리파이에 크기가 큰 파일의 컴파일을 해야 한다면 pc 에서 CROSS COMPILE 이란 것을 해 컴파일된 자료를 옮겨 라즈베리파이에선 실행만 시킬 수 있다. 