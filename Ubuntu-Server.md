## Ubuntu 14.04 기준

일반적으로 서버 세팅과정에 필요한 절차를 정리해 본다.

### dpkg 기반 패키지 설정

* apt-get 준비
  * sudo apt-get update
  * sudo apt-get upgrade --yes
  * sudo apt-get install --yes tree

### JDK 8 설치하기

* 먼저 apt-get 을 위한 /etc/apt/apt.conf 설정파일에 proxy 서버를 설정한다.
```
Acquire::http::proxy "http://proxy.daumkakao.io:3128";
Acquire::http::proxy::iwilab.com "DIRECT";
Acquire::https::proxy "http://proxy.daumkakao.io:3128";
```
* add-apt-repository 명령으로 ppa:webupd8team/java 리포지토리를 apt-sources 에 추가한다. 이때, add-apt-repository 를 위한 http_proxy 환경변수를 적절히 설정해 주어야 한다.
```
export http_proxy="http://proxy.daumkakao.io:3128"
export https_proxy="http://proxy.daumkakao.io:3128"
sudo -E add-apt-repository ppa:webupd8team/java
```
  * sudo 에서 -E 옵션을 사용해야 현재 shell 의 환경변수가 sudo 에서 실행하는 명령으로 전달된다.
* sudo -E add-apt-repository ppa:webupd8team/java  
sudo apt-get update  
sudo apt-get install oracle-java8-installer  


## 참고할 자료

* 카카오픽 - Push Servers
* http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html
