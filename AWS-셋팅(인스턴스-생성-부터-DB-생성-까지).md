# 미리보기 - AWS 셋팅 순서

1. EC2 인스턴스 생성
2. Domain Name(everyportfolio.com) 발급
3. SSL 인증서 생성
4. HTTPS용 로드밸런서 생성
5. DNS 호스팅 설정
6. 인스턴스 Docker 와 Docker-compose 설정
7. Amazon RDS DB 설정 및 통신 확인



# 들어가기 앞서
 
 들어가기 앞서 간단히 알아야 될 것들을 요약해 보았다.

 - AWS 네트워크 구조

![](https://www.rackspace.com/sites/default/files/article-images/blog_297.jpg)

 1. Region : AWS 인스턴스가 존재할 위치이다. 우리의 서버와 같은 경우 태평양-서울에 위치할 것이다.
 2. Availability zone : 한 Region 내엔 여러 가용 공간이 존재하여 이 공간을 선택하여 인스턴스를 올릴수 있으며, 한 리전에 최소 2개의 가용공간이 존재하여 각 가용공간은 분리되어 있다. 장애가 났을 때 서로 분리되어있어 여러 가용공간에 인스턴스를 만들어 두면 안정성이 올라 갈 것이다.
 3. VPC(Virtual Private Cloud) : 위와 달리 사용자가 정한 가상 네트워크 공간이다. 서로 연관된 인스턴스를 이 공간에 묶어두고 작업하면 보안적인 측면에서 좋아 질 것이다.

 즉 AWS 서버를 셋팅할 때 먼저 Region을 고르고 그 안에 AZ(가용 공간)을 설정하며, 뒤에 설정할 DB나 로드 밸런서가 같은 가용 영역에 활동하도록 설정해주어야 한다.

   
 - AWS에서 HTTPS 설정

 AWS에서는 HTTPS 통신을 두가지 방식으로 제공하고 있다.
 1. 인스턴스에서 직접 인증서를 가지고 HTTPS 통신을 하도록 만드는 방법
 2. 가용공간에 들어오기 전에는 HTTPS용 로드밸런서가 통신해서 암호화 시키고 가용공간 내부에선 HTTP로 통신하게 하는 방법

우린 2번째 방법을 이용해서 HTTPS 통신용 로드밸런서를 사용했다. 특히, 아마존에서 SSL 인증서를 받아서 사용하는 경우 아마존이 인증서를 내려받게 해주지 않기에 2번째 방법을 이용해 아마존이 제공하는 로드밸런서를 통해서 HTTPS 설정하도록 강제해 두었다.

그래도 2번째 방법을 사용하면 AWS 인스턴스 내부에서 HTTPS 설정을 하지않고 일반적인 HTTP 설정만 해도 되고, 가용공간 내부에서 통신시에는 패킷들이 외부로 새어나갈 염려가 없으니깐 보안적으로도 문제가 없어 보인다.

# AWS 인스턴스 생성

![](https://user-images.githubusercontent.com/25100166/103523918-033dc800-4ec0-11eb-9845-ede9de077397.JPG)

접속시 먼저 리전 위치를 선택해 준다

![](https://user-images.githubusercontent.com/25100166/103521572-5746ad80-4ebc-11eb-8f3a-10db269c0ec0.JPG)

위의 빨간 박스의 인스턴스 시작을 눌러준다

![](https://user-images.githubusercontent.com/25100166/103521690-85c48880-4ebc-11eb-8f52-c370107bf9b1.JPG)

원하는 운영체제를 선택한다. 우리 서버용 인스턴스는 Amazon Linux 2를 선택했다.

![](https://user-images.githubusercontent.com/25100166/103521838-c58b7000-4ebc-11eb-9596-0320be5708eb.JPG)

원하는 인스턴스 유형을 선택한다. 우린 공짜인 프리티어를 사용하기에 선택권이 없었다.

이후 인스턴스를 시작하면 된다.

이때 생성된 인스턴스에 접속하는 방법은 아래와 같다.

![](https://user-images.githubusercontent.com/25100166/103523497-451a3e80-4ebf-11eb-9e63-47152a6b47e1.JPG)

1. 서버 접속용 클라이언트 키를 받는다. 
2. SSH를 위와 같이 사용해서 접속한다. -i는 자신이 받은 서버 접속용 클라이언트 키 파일 위치이며, -l(not i)은 유저 이름, -p는 SSH 포트 번호 22 이다.
3. 잘되는지 확인해 본다

# Domain Name 발급

![](https://user-images.githubusercontent.com/25100166/103523995-2e281c00-4ec0-11eb-9135-5ddc03f476a3.JPG)

AWS Route 53에 접속해서 도메인 등록에 들어간다.

![](https://user-images.githubusercontent.com/25100166/103526911-e657c380-4ec4-11eb-90df-f667a9fa10d8.JPG)

도메인 등록에 들어가서 원하는 도메인을 발급받는다.

기다리면 도메인이 등록됬다는 메일을 받을 수 있다.


# SSL 인증서 발급

![](https://user-images.githubusercontent.com/25100166/103527247-62eaa200-4ec5-11eb-9e24-751a9ea4ef95.JPG)

AWS Certificate Manager에 들어가서 인증서 요청을 누른다.

![](https://user-images.githubusercontent.com/25100166/103603780-c0790000-4f52-11eb-950d-88775d5a1923.JPG)

공인 인증서 발급을 누른다.

![](https://user-images.githubusercontent.com/25100166/103603852-eacabd80-4f52-11eb-9fea-7d671a62459b.JPG)

발급받은 Domain Name을 넣는다. 우리 서버는 everyportfolio.com 이기에 그 이름을 넣었다.

![](https://user-images.githubusercontent.com/25100166/103603928-16e63e80-4f53-11eb-8adb-1668a04cae5e.JPG)

이 Domain Name의 주인이 맞는지 검증하는 방법을 묻고 있는 것이다. 아까 Domain Name을 샀을 때 아마 각자의 이메일을 넣었을 텐데 난 그 이메일을 통해 인증하는 방법을 선택했다.

이러고 태그를 달고 검토 요청을 보내면 등록된 메일로 인증하라는 메일이 날라오고 인증하면 SSL 인증서가 생성된다.

# HTTPS용 로드 밸런서 설정

![](https://user-images.githubusercontent.com/25100166/103604523-b48e3d80-4f54-11eb-9089-d11bed2d678d.JPG)

Amazon EC2 서비스에 들어가서 로드밸런서로 가서 로드밸런서 생성을 누른다.

![](https://user-images.githubusercontent.com/25100166/103604566-cb349480-4f54-11eb-8819-4fab2cef6cbb.JPG)

여러 로드밸런서가 있지만 우린 Application 로드밸런서를 이용하기에 그것을 생성해준다.

![](https://user-images.githubusercontent.com/25100166/103604641-0afb7c00-4f55-11eb-8d46-7dbf843107a8.JPG)

이름과 리스너 설정, 가용 영역을 선택해주자.    
리스너는 HTTPS 용이니 HTTPS는 무조건 들어가 있어야 하며, 만약 HTTP로 요청이 들어오면 강제로 HTTPS로 리다이렉트 시키는 방법을 이용하기 위해서 HTTP도 설정했다.   
가용영역은 최소 2개 이상 설정해 주어야 하며 !!무조건!! 하나의 가용영역엔 우리가 만든 인스턴스가 속해있어야 한다. (우린 ap-northeast-2c에 있어서 그것을 선택했다.)

![](https://user-images.githubusercontent.com/25100166/103604835-8ceba500-4f55-11eb-81fb-0b07624d3d50.JPG)

ACM(Amazon Certificate Management) 인증서 선택을 누르자. 그러면 이전에 만든 SSL 인증서를 선택할 수 있을 것이다.
보안 정책은 어떤 방식의 프로토콜을 사용할 것인지 인데, 이 부분은 자세히 모르니 기본 셋팅이 되어 있는 것을 눌렀다.

![](https://user-images.githubusercontent.com/25100166/103604977-e358e380-4f55-11eb-808f-0f4e505e50c5.JPG)

방화벽을 위해서 어떤 보안 그룹에 속할 것인지 선택하는 부분인데 개인적으론 이전에 만들었던 인스턴스와 같은 보안 그룹에 속하도록 하면 좋은 것 같다.

![](https://user-images.githubusercontent.com/25100166/103605030-0e433780-4f56-11eb-90a2-74fb3ee2e125.JPG)

받아들인 패킷을 어떤 방식으로 라우팅 할 것인지 선택하는 것인데, 외부망에서 로드밸런서론 HTTPS, 내부 망에선 HTTP로 하기로 했으니 HTTP 설정을 하면 된다.

![](https://user-images.githubusercontent.com/25100166/103605089-4185c680-4f56-11eb-870d-0f570d48c695.JPG)

이젠 라우팅 될 대상을 선택해 주는 것이다. 내부망은 HTTP로 하기로 했으니 우리가 받길 원하는 인스턴스에 HTTP용 포트인 80포트를 설정해서 추가 해주면 된다.

이러면 설정이 끝나고 HTTPS용 로드밸런서가 생성이 될 것이다.

# DNS 호스팅 설정

![](https://user-images.githubusercontent.com/25100166/103605318-f0c29d80-4f56-11eb-8382-67ec1efcdceb.JPG)

Amazon Route 53 서비스에서 호스팅 영역을 눌러준다.

![](https://user-images.githubusercontent.com/25100166/103605383-1ea7e200-4f57-11eb-8f3f-ae3b2f9e3a24.JPG)

우리가 호스팅을 원하는 Domain Name을 누른다.

![](https://user-images.githubusercontent.com/25100166/103605449-426b2800-4f57-11eb-9c56-56f139e2096e.JPG)

레코드 생성을 누르자

![](https://user-images.githubusercontent.com/25100166/103605489-5878e880-4f57-11eb-8291-2588182523a4.JPG)

단순 라우팅을 선택하자

![](https://user-images.githubusercontent.com/25100166/103605531-734b5d00-4f57-11eb-8884-8b1a76474363.JPG)

단순 레코드 정의를 눌러서 어떻게 라우팅 할지 설정해 주자

![](https://user-images.githubusercontent.com/25100166/103605573-983fd000-4f57-11eb-8ca8-db5f9eed2ded.JPG)

라우팅 할 자세한 Domain Name을 적고 Application/Classic Load Balancer 를 선택해 이전에 SSL 인증서를 넣어둔 로드밸런서를 선택해주자.

이렇게 레코드를 생성하면 우리가 아는 Domain Name으로 들어가면 접속이 잘 되는 것을 확인할 수 있다.

# 인스턴스 Docker와 Docker-compose 설정

![](https://user-images.githubusercontent.com/25100166/103523497-451a3e80-4ebf-11eb-9e63-47152a6b47e1.JPG)

이전에 소개했던 방법대로 인스턴스에 들어가자

![](https://user-images.githubusercontent.com/25100166/103605905-7266fb00-4f58-11eb-8d80-5ab8d984074f.JPG)

이렇게 치면 Docker가 설치 된다.

![](https://user-images.githubusercontent.com/25100166/103605944-890d5200-4f58-11eb-8cc9-224ccdcc14fa.JPG)

Docker Service를 시작해 주자. 이러면 Docker 설치가 끝이다.

![](https://user-images.githubusercontent.com/25100166/103606018-c1149500-4f58-11eb-96ae-86839fdf33d5.JPG)

Docker-compose를 위와 같은 방식으로 설치해주자. 이후 Docker-compose 명령어를 통해 설치가 잘되었는지 확인해 보자.
참고로, [링크](https://somjang.tistory.com/entry/Docker-Amazon-Linux2-AMI-%EC%97%90%EC%84%9C-docker-compose-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0)를 참조하였다.

# Amazon RDS DB 설정과 통신

![](https://user-images.githubusercontent.com/25100166/103606269-53b53400-4f59-11eb-87f7-b452de1daa15.JPG)

Amazon RDS 서비스에 들어가서 데이터베이스 생성을 누르자.

![](https://user-images.githubusercontent.com/25100166/103606354-865f2c80-4f59-11eb-849a-cdbc220add2e.JPG)

원하는 DB를 만들어 주자. 우린 MYSQL DB를 이용했다. 그리고 아래 템플릿을 정해주자. 우린 프리티어 사용자이기에 프리티어로 했다.

![](https://user-images.githubusercontent.com/25100166/103606426-b4447100-4f59-11eb-81b3-2dcb9a7e50e8.JPG)

원하는 이름, 계정, 비밀번호를 설정해주고 밑에 DB 크기도 설정해주자.

![](https://user-images.githubusercontent.com/25100166/103606693-65e3a200-4f5a-11eb-9630-5c1bfc90ccf6.JPG)

네트워크 연결 설정을 해주자. VPC도 정하고, 가용영역도 정했다. 왠만하면 통신할 인스턴스와 같은 곳에 해두자.   
그리고 우린 DB를 외부로 노출시키기 싫기에 퍼블릭 엑세스를 금지했다. 그리고 DB용 보안그룹을 따로 만들어서 설정했다.

![](https://user-images.githubusercontent.com/25100166/103606639-451b4c80-4f5a-11eb-89ff-747abd95473d.JPG)

위와 같이 DB용 보안그룹을 따로 만들고 인스턴스가 속한 그룹에서의 패킷을 받아드리도록 설정해 놓았다.

이제 설정을 완료하고 대기하면 DB가 완성되어 있다. 그러면 이 DB를 어떻게 접속하는지 확인해보자.

![](https://user-images.githubusercontent.com/25100166/103523497-451a3e80-4ebf-11eb-9e63-47152a6b47e1.JPG)

다시 인스턴스로 들어가자. 참고로 퍼블릭 엑세스를 막아두었으면 로컬 컴퓨터에선 접근을 할 수 없다. 네트워크 인터페이스를 확인해보면 외부 IP가 존재하지 않는다.

![](https://user-images.githubusercontent.com/25100166/103606831-c4a91b80-4f5a-11eb-8474-58556ac07d6a.JPG)

AWS RDS의 DB 정보에 가면 엔드포인트에 DB 접속 Domain Name이 적혀있다. 그 이름을 이용해서 인스턴스에서 접근하자.

![](https://user-images.githubusercontent.com/25100166/103606943-1487e280-4f5b-11eb-93d2-b2babb7450c4.JPG)

위 명령어를 통해서 인스턴스에 Mysql client를 설치하자.

![](https://user-images.githubusercontent.com/25100166/103607075-70eb0200-4f5b-11eb-93bb-15923b9e1e2a.JPG)

위와 같은 명령어로 접속할 수 있다. 이때 DB Domain Name은 Amazon RDS의 DB 정보에 엔드포인트에 적혀있는 Domain Name이다.
   
이렇게 하면 AWS 셋팅이 마무리되고 원하는 기능들을 구현할 수 있을 것이다.