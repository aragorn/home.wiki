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

## 
