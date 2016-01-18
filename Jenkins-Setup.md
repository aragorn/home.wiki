## installation

* install jenkins on ubuntu server  
  https://www.rosehosting.com/blog/install-jenkins-on-an-ubuntu-14-04-vps/
* setup ldap configuration

## plugins

* Git plugin
* Cron Column Plugin
* Build Pipeline Plugin
  * Delivery Pipeline Plugin ?
* Grails plugin
* user build vars plugin
* inheritance-plugin

### HTTP Proxy 설정

* Jenkins 관리 > 플러그인 관리 > 고급 메뉴에서 HTTP Proxy 를 설정할 수 있다.  
  서버, 포트 등을 지정한 후, 화면의 가장 아래 오른쪽에 보이는 "지금 확인" 버튼을 누르면, 업데이트 사이트로부터 갱신이 가능하다. 여기에서 설정한 프록시 설정은 이후 JDK, Grails 자동설치 등에서도 사용된다.

## ldap setup

* 사내 LDAP 설정 가이드를 따라 설정하면 Configure Global Security 설정으로 로그인 기능이 작동한다.

## git and credentials

* 사내 github 에서 source code 를 clone 하기 위해서는 접근권한을 얻어야 한다. 이를 위한 설정방법이 여러가지가 있으나, jenkins 가 설치된 서버에서 ssh-keygen 으로 ssh public/private key 를 생성하고, 이 public key 를 github repository 에 추가하는 방법을 사용한다.
  * jenkins 가 설치된 서버에서 ssh-keygen 을 실행한다.  
    ubuntu server 에서 위의 설치 가이드에 따라 jenkins 를 설치하면, jenkins 라는 계정이 생성되고, 홈디렉토리가 /var/lib/jenkins 로 지정된다. su - jenkins 로 jenkins 계정의 권한을 얻은 후, ssh-keygen 명령을 실행한다. /var/lib/jenkins/.ssh/id_rsa.pub 파일이 생성된 것을 확인한다.
  * github repository 에서 settings 메뉴에 들어가면, Deploy keys 를 추가할 수 있다.  
    Add deploy key 버튼을 선택하고, title 에는 jenkins@hostname 정도의 구분값을 입력하고, Key 에 방금 생성한 id_rsa.pub 의 값을 복사하여 넣는다.
  * jenkins 웹인터페이스의 Jenkins > Credentials > Global credentials (unrestricted) 메뉴에서 Add Credentials 를 통해 인증 정보를 입력한다.  
    Kind 는 SSH Username with private key, Scope 은 Global, Username 은 jenkins@hostname, Private Key 는 From the Jenkins master ~/.ssh 를 선택한다.
* jenkins 의 item configure 에서 앞에서 설정한 값들을 사용한다.  
  소스코드 관리를 Git 으로 선택한 후, Repository URL, Credentials 를 설정한다. 이후 빌드 테스트 과정에서 정상적으로 소스코드를 가져오는지 확인한다.

## JDK, Grails Setup

* Jenkins 관리 > 시스템설정 메뉴의 설정만으로 JDK, Grails 를 설치할 수 있다.

## Maven Project Configuration

* 내부 maven repository 에 접근하지 못한다는 에러 메시지가 발생할 수 있다.  
  ~/.m2/settings.xml 의 문제로 추측하고 여러가지 시도를 해 보았으나, 실제 문제의 원인은 proxy 서버의 접근제어 문제였다. Build With Grails 의 프로퍼티 설정에서 다음과 같이 http.nonProxyHosts 설정을 추가하여 내부서버는 proxy 서버를 통하지 않도록 설정한다.

  ```
grails.env=sandbox
https.proxyHost=proxy.daumkakao.io
https.proxyPort=3128
http.proxyHost=proxy.daumkakao.io
http.proxyPort=3128
http.nonProxyHosts=localhost|127.0.0.0/8|192.168.0.0/16|10.0.0.0/8|172.16.0.0/12|*.daumkakao.io|*.daumcorp.com|*.daum.net|*.kakao.com|*.iwilab.com|*.daumkakao.com
  ``` 

## JVM Options By Environment Variables

* JVM 실행 옵션을 추가하기 위해 환경변수를 설정할 필요가 있다. 예를 들어 target 을 war 로 하여 빌드를 진행하는 도중, 메모리 부족으로 빌드가 실패하는 경우가 발생할 수 있다. Grails Build 설정에서는 JVM 옵션을 변경하기 위한 설정을 제공하지 않는 것으로 보인다.
* Environment Injector Plugin 을 설치하면, Build Configure 에서 'Inject environment variables to the build process' 항목이 추가된다. 이 설정에서 아래와 같은 옵션을 추가할 수 있다.
  * ```JAVA_OPTS=-server -noverify -Xms2G -Xmx6G -XX:+UseParallelGC```
