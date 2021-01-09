# MSA 란?

![](https://media.vlpt.us/post-images/tedigom/575c07d0-f980-11e9-ac2c-696993348d8a/pic1.png)   

 MSA란 마이크로서비스 아키텍처를 의미한다. 기존의 모노톨릭한 구조와 달리 하나의 서비스에 대해 하나의 서버를 가지고 큰 서비스들을 제공할려고 하는 아키텍처이다.   
예를 들면, 게시판 기능을 제공하는 서버가 존재할때, 이 서버엔 크게 보면 유저 관리 기능, 게시판 기능 두 가지가 있을 것이다. 이 두가지를 따로 구현하여 User API와 Board API로 나누어 이 두 API를 Client에서 적절히 호출해서 원하는 서비스를 제공하는 방식의 설계이다.   
   
MSA는 기존의 설계 방식에 비해 몇가지 장점이 있다. 특히 아래의 두가지 장점이 크다.
 1. 서버의 확장성이 정말 좋다. 필요한 기능이 있으면 그때 API 서버를 구현해서 붙여 넣기만 한다면 기존의 서버와 상관없이 기능을 구현할 수 있다.
 2. 서비스의 fault tolerance가 좋아진다. 하나의 API 서버가 죽는다고 모든 서비스의 기능이 죽진 않기에 어느 정도 서비스를 유지할 수 있다.
  
하지만 아래와 같은 단점도 존재한다.
 1. Transcation 관리가 굉장히 힘들다. 예를 들면 하나의 Contents를 삭제 했을때, 이 Contents에 붙어 있는 Reply와 같은 것도 삭제 해야 하는데, 만약 Contents와 Reply를 따로 API로 관리한다면 서로 Transaction 묶어서 삭제를 해야한다. 많은 서버가 붙을 수록 이러한 Transaction 관계가 복잡해 질 수 있다.
 2. 복잡성이 증가한다. 서버간 Dependency가 존재할 경우 어떻게 서버간 통신을 해야 하는지 정해줘야 하기에 많은 API 서버가 존재하면 할 수록 복잡도가 증가할 것이다. 그렇기에 서버 API간 독립성이 굉장히 중요하다고 할 수 있다.

우리 프로젝트는 이와같은 MSA를 이용해서 디자인 해 볼 것이다.

# Spring boot와 docker
![](https://e4developer.com/wp-content/uploads/2018/01/spring-boot.png)

 Spring boot란 기존의 Spring MVC와 같은 라이브러리의 큰 단점 중 하나인 수 많은 셋팅들을 간소화 시켜 편하게 서버를 구축할 수 있도록 만들어준 라이브러리이다. 특히 내장되어 있는 tomcat과 같은 것을 이용해 작성한 서버 코드를 돌리기만 하면 되기에 MSA 방식의 서비스에서 하나의 API를 만들때 간편하게 구성할 수 있을 것이다.

![](https://blog.kakaocdn.net/dn/dygYqS/btqAGb0f2hT/ZvrsYAkqacHgpkBilkiAYk/img.png)

 docker는 기존 Vitural Box나 vmware와 같은 가상화 툴을 간단히 만들어둔 것이라고 할 수 있다. 우리가 만든 서버를 docker images에 쉽게 올려서 어느 곳이든 docker가 설치되어 있다면 편하게 실행할 수 있도록 만들었다.

Spring boot와 docker를 이용해서 하나의 API 서버를 구성하고 images를 만들어서 AWS 인스턴스에 올릴 계획이다. 그리고 API간 통신도 Docker network를 이용해 서로간 통신하도록 설정하여 통신에 큰 부담을 주지 않을 수 있다.

# 구현 (간단하게 소개)

 1. [AWS 셋팅](https://github.com/EveryPortfolio/EveryPortfolio/wiki/AWS-%EC%85%8B%ED%8C%85(%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EC%83%9D%EC%84%B1-%EB%B6%80%ED%84%B0-DB-%EC%83%9D%EC%84%B1-%EA%B9%8C%EC%A7%80)) 에서 AWS 인스턴스 및 각종 셋팅을 먼저 했다.
 2. 각종 인증 / 인가 서비스를 위한 API Gateway를 Spring Cloud Gateway를 통해 구현했다. SCG는 기존의 Servlet과 달리 비동기로 작동하는 Netty 서버를 사용하였으며, 그렇기에 DB 연결과 같은 Blocking이 나는 코드들을 쓰는것을 지양했다.
 3. User API 서버에서 Refresh JWT(JSON Web Tokens) 방식으로 구현하였다. [Refresh JWT](https://github.com/EveryPortfolio/EveryPortfolio/wiki/Refresh-JWT) 에서 자세한 내용을 확인 할 수 있다.
 4. 서버간 통신을 위해 Docker-compose을 이용해 통합하고 호출했다.
 