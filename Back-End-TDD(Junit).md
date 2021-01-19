# Junit 소개

 Junit은 Java에서 한 Unit마다 테스트를 할 수 있도록 지원해 주는 라이브러리다. Junit 4.0 이후론 @Test와 같은 Annotation을 이용해서 하나의 Unit을 만들어서 테스트 할 수 있도록 만들었다. 테스트 시엔 assert 함수들을 이용해서 결과 값을 체크하도록 만들었다.
   
 Junit엔 단위 테스트와 통합 테스트가 존재한다. 단위 테스트는 @Test를 이용하여 필요한 메소드들을 설정하고 값을 넣어서 우리가 원하는 결과값이 나오는지 확인하는 테스트이며 통합 테스트는 Spring Boot를 사용시 Spring Boot의 Servlet들을 직접 로딩하고 테스트 하고 Request와 Response를 만들어서 입력 / 출력 값을 비교해 보는 작업을 말한다.
   
 단위 테스트를 진행할 땐 Mock 라이브러리를 많이 사용한다. Mock 라이브러리를 이용하면 현재 구현하지 않거나 구현하는데 많은 필요가 드는 메소드나 클래스를 가짜로 만들어 낼 수 있다. 예를 들면 DB와 연결된 DAO와 같은 클래스는 DB를 구축해야 사용할 수 있기에 Mock 라이브러리를 이용해서 DAO 클래스를 가짜로 만들어 낼 수 있다. 이렇게 가짜로 만들어낸 Mock 인스턴스는 특정 입력에 대해 반환값을 설정할 수 있어 단위 테스트를 진행할 시에 큰 도움을 줄 것이다.
   
 통합 테스트를 진행할 땐 Mock 중에서 MockMVC를 사용한다. MockMVC는 HTTP 서버에 필요한 Request와 Response를 가짜로 만들어서 날리게 해주는 라이브러리 이다. 이 것을 사용하면 통합 테스트때 우리가 필요한 Request를 날려 정확한 Response가 오는지 확인하는데 큰 도움을 줄 것이다.
  
# 단위 테스트

 단위 테스트는 하나의 메소드나 클래스의 동작을 확인할 때 사용할 수 있다. Junit 4.0 이후엔 @Test당 하나의 Unit 테스트가 동작하고 Intellij와 같은 IDE 에서 테스트를 도와준다. 또한 Mock 라이브러리를 통해 가짜 인스턴스를 활용해 현재 구현하기 어려운 메소드들을 대체할 수 있다.

![](https://user-images.githubusercontent.com/25100166/104867686-ce804500-5984-11eb-88ab-816818b68614.JPG)

위 예시에서 UserMapper엔 DB와 연동되는 각종 쿼리들이 들어가 있지만 현재 DB와 연동되지 않게하기 위해서 Mock 라이브러리를 이용해 가짜 인스턴스를 제작했다. 그리고 특정 메소드의 입력에 대한 값을 정의해두고 동작하게 하여 테스트엔 무리가 없도록 만들었다.

![](https://user-images.githubusercontent.com/25100166/104867854-2fa81880-5985-11eb-8393-ab62fd999046.png)

 Intellij에서 위와 같이 실행하면 단위 테스트를 실행할 수 있을 것이다.

![](https://user-images.githubusercontent.com/25100166/104867953-667e2e80-5985-11eb-8f12-df70eadd0eec.JPG)

 위 테스트의 결과이다. System.print를 이용했기에 true라는 값도 나왔으며 assert 함수도 정상적으로 이상없다고 통과 시켜 주었다.

 위 예시는 하나의 메소드 나 클래스에 대한 단위 테스트이며 Spring boot에서 하나의 기능을 테스트 해주기 위해서 Junit에서 여러 Annotation을 지원해준다.

1. @WebMVCTest
 통합 테스트에선 모든 Bean을 Load하지만 여기선 Web과 관련된 Bean만을 Load시켜 테스트 하는 방식이다. 그래서 빠르지만 사실 테스트할때 빠른게 크게 중요한진 잘 모르겠다..

2. @WebFluxTest
 Spring WebFlux라는 비동기 서버에 대해서 Test를 해주는 Annotation이다. Servlet과 구조가 상당히 다르기에 유의를 해야된다.

3. @DataJpaTest
 Database에 대해서만 테스트 해보기 위해서 사용되는 Annotation이다. 기본적으로 in-memory embedded database에서 테스트 하지만 자신이 원하는 DB에서 테스트 하기 위해선 @AutoConfigureTestDatabase를 이용해 볼 수 있다.

여러가지 존재하지만 제대로 사용해 본적이 없다. 일단 [공식 문서](https://docs.spring.io/spring-boot/docs/current/reference/html/appendix-test-auto-configuration.html#test-auto-configuration) 에서 확인하면서 직접 사용해 보고 부족한 부분이 있으면 더 채워 넣겠다.

# 통합 테스트

 Spring Boot의 모든 기능을 사용해서 테스트를 할 수 있다. Junit에서 @SpringBootTest를 이용해서 진행할 수 있으며, mockMVC를 통해서 request와 response를 구성할 수 있다.

![](https://user-images.githubusercontent.com/25100166/104868458-bc9fa180-5986-11eb-8c9d-34a52ba1cf24.JPG)

간단히 테스트 해본 예시이다. mockMVC를 받아오고 Request와 Response의 값들을 비교하고 있다. 또한 Spring boot 프로젝트를 만들면 기본적으로 들어있는 contextLoad를 통해 설정 파일들이 제대로 로딩되는지 확인 해볼 수 있다.

![](https://user-images.githubusercontent.com/25100166/104868584-1738fd80-5987-11eb-8813-3aacd80869bc.png)

단위 테스트에서 진행했던 방식과 마찬가지로 Run 버튼을 누르면 테스트 해볼수 있다.

![](https://user-images.githubusercontent.com/25100166/104868617-3c2d7080-5987-11eb-8e59-47f0c62ada80.JPG)

단위 테스트와 비슷한 테스트 결과를 확인할 수 있는데, 단위 테스트때보단 오래 걸린다. 아마 Spring boot의 모든 내용을 loading하기에 그런것 같다.