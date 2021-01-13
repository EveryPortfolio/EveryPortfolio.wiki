# 소개

Refresh JWT(JSON Web Token)이란 일반적으로 사용하는 JWT에서 보안 이슈를 어느정도 해결하기 위해서 나온 Token 방식의 인증/인가 기법을 말합니다. Refresh JWT 기법에 대해 말하기 전에 JWT 기법에 대해 먼저 소개를 해보겠습니다.

![](https://user-images.githubusercontent.com/25100166/104397521-52ef5400-5590-11eb-9b99-3dfd0735c20f.JPG)

JWT는 Session으로 말하는 Server Side 인증/인가와 달리 Client에게 관련된 정보를 넘겨서 API 호출시마다 JWT를 주며 인증/인가를 위한 Data를 Server측에 남겨두지 않을려고 하는 기법입니다. 쉽게 말하자면 Client Side 인증/인가 서비스라고 말할 수 있습니다. 하지만 언제나 Client 측에 많은 정보를 맡기게 되면 보안 이슈가 항상 터지게 되어있습니다.

![](https://user-images.githubusercontent.com/25100166/104398602-6a2f4100-5592-11eb-8d4e-cd3ae469bb15.JPG)

만약 JWT 방식으로 인증/인가를 하는데 인증/인가하는 Token을 탈취한다면 탈취자 입장에선 Token만 Server에게 주면 마치 정당한 사용자 인양 서버와 통신을 할 수 있습니다. 그것을 막기 위해서 Token의 만료 시간을 짧게하여 자주 로그인 하게 만든다면 서비스를 이용하는 사용자 입장에서 번거로움을 느낄 수 밖에 없습니다. 이러한 단점을 어느정도 보안해 주기 위해서 Refresh용 Token을 제작하여 사용하는 방식이 바로 Refresh JWT 방식입니다.

![](https://user-images.githubusercontent.com/25100166/104399716-964bc180-5594-11eb-95e8-f8292136bc32.JPG)

Refresh JWT는 2가지 Token으로 분리됩니다. 첫번째 Token은 Access Token으로 기존의 Token의 역할처럼 API와 통신시 사용합니다. 두번째 Token은 Refresh Token으로 Access Token이 만료되었을 때 새롭게 Access Token을 발급받기 위해서 사용되는 Token입니다.    
이 Refresh JWT 방식은 기존에 Access Token의 탈취의 부작용 때문에 만료 시간을 짧게 만들어도 사용자 입장에선 큰 불편함을 느끼지 않도록 만들어 줍니다. 왜냐하면 Access Token이 만료되어도 Refresh Token을 통해 새롭게 Access Token을 받으면 되기 때문입니다. 하지만 Refresh Token 또한 탈취 위험이 있기에 Refresh Token은 Server Side의 인증 서버에 저장하여 Access Token을 발급 받을때마다 확인하도록 합니다.    
 Refresh Token이 만약 탈취 됬다고 생각이 들면 인증 서버 입장에선 Refresh Token을 지워 버리면 새롭게 Access Token을 발급받지 못하기에 탈취자 입장에선 큰 소득이 없을 것이기에 보안상으로 일반 JWT보단 좋다고 할 수 있습니다. 하지만 Access Token이 탈취 당했을 때 기존의 JWT와 마찬가지로 이것을 강제로 만료 시킬 방법은 없기에 짧은 유효기간 동안 탈취자 입장에선 이득을 볼 수 있기에 완벽한 보안이라곤 말할 수 없습니다. 완벽한 보안을 위해선 사용자의 번거로움이 수반되기에 결국 사용자의 번거로움과 서버 보안성의 균형을 찾아야 되고 그 중앙이 제 생각엔 Refresh Token이라고 생각합니다.

그래서 아래 다시 장단점을 정리해 보겠습니다.

 - Refresh JWT 장점
  1. Session과 달리 Server 입장에서 DB에 자주 접근하지 않아 좋습니다.
  2. Rest API 입장에서 Session을 굳이 크게 신경쓰지 않아도 됩니다.
  3. Token 관리하기가 용이합니다.

 - Refresh JWT 단점
  1. 어느정도 보안성을 제공하지만 완벽한 보안을 제공하진 못합니다.
  2. Token에 정보를 많이 담으면 담을수록 트래픽 부담이 커집니다.

 
# 도입 이유

 우리 서버는 현재 MSA 방식으로 동작시킬려고 합니다. 이때 API Gateway입장에서 중간에 사용자 로그인 검증이 들어가게 될텐데 기존의 Session과 방식의 Server Side 방식은 Session 확인을 위해 Redis와 같은 메모리 DB에 접근을 해야 됬습니다. 하지만 API Gateway를 Spring Cloud Gateway로 구현하기로 결정했으며 이 Spring Cloud Gateway는 Netty 서버를 이용하고 비동기 방식으로 작동합니다.

 API Gateway가 비동기 방식으로 작동하기에 최대한 Blocking 하는 작업을 피하고 싶었으며, 이러한 작업들 중에 대표적인 DB와의 통신을 하고 싶지 않아 Session 방식은 포기하게 되었습니다. 그렇기에 API Gateway 입장에서 굳이 Server의 자원에 접근하지 않고 인증 / 인가 서비스를 제공할 수 있는 JWT 방식을 사용하게 되었으며 그중에서도 보안적으로 더 우수한 Refresh JWT를 도입하고 직접 구현을 해보도록 생각 했습니다.


# 구현

 ![인증서버 Controller](https://user-images.githubusercontent.com/25100166/104400106-56d1a500-5595-11eb-8048-d687e89ff54f.JPG)
![Token 발급 Utility](https://user-images.githubusercontent.com/25100166/104400202-7cf74500-5595-11eb-8afd-6606bc303b1f.JPG)
 1. 인증 서버에 Access Token, Refresh Token 발급 클래스를 만들어서 나름대로 정의한 방식대로 발급합니다. 전 임시로 Access Token엔 {id, auth, expired} 형식의 JSON으로 구성하기로 했으며, Refresh Token은 {id, expired, token} 형식으로 구성하기로 했습니다. 이떄 Refresh Token의 token은 생성 할때 마다 Random하게 동작하며 User DB에 ID와 매핑되게 저장하도록 하였습니다.

![](https://user-images.githubusercontent.com/25100166/104400351-b5971e80-5595-11eb-872a-83ce92cdb795.JPG)

 2. API Gateway에서 Response Header에 Access Token, Refresh Token이 존재하는지 확인합니다. 만약 존재하면 HMAC을 추가해서 변형되었는지 확인하며, AES256을 통해 암호화해서 배포합니다. 여기서 AES256의 키와 IV는 API Gateway가 처음 동작할때 랜덤하게 정해집니다.

![]((https://user-images.githubusercontent.com/25100166/104400510-ed05cb00-5595-11eb-90fa-d28f765d627d.JPG)

 3. Request Header에 Access Token, Refresh Token이 존재하면 암호를 복호화하여 HMAC과 Expired를 조사해 적절한지 검사합니다. 만약 적절하지 않다면 오류 메세지를 Return하여 재 발급 받도록 유도합니다. 

 4. Access Token이 적절하다면 Request Header에 복호화된 Access Token을 써넣고 Routing 해줍니다. Refresh Token은 Request Header의 refresh-token에 넣어서 Routing 해줍니다.

 5. API 입장에선 굳이 token 검증을 하지 않아도 id와 auth를 통해 현 사용자가 누구인지 확인 할 수 있습니다. 이 정보를 바탕으로 정보를 제공해줍니다.

![](https://user-images.githubusercontent.com/25100166/104400728-3e15bf00-5596-11eb-9001-7dd1644c5ade.JPG)
 6. Access Token을 재발급 받기위해 요청하면 User API 에서 Refresh Token을 DB와 비교하고 Access Token을 재발급 해줍니다.
