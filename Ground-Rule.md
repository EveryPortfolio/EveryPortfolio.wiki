## 목차

> - [1. 함께하는 활동](#1-함께하는-활동)
>   - [1. 1. 스크럼](#1-1-스크럼)
>   - [1. 2. 회고](#1-2-회고)
>   - [1. 3. 오프라인 & 온라인 회의](#1-3-오프라인--온라인-회의)
> - [2. Git](#2-Git)
>   - [2. 1. Issue](#2-1-Issue)
>   - [2. 2. Commit](#2-2-Commit)
>   - [2. 3. Branch](#2-3-Branch)
>   - [2. 4. PR](#2-4-PR)
>   - [2. 5. Review](#2-5-Review)

<br>

## 1. 함께하는 활동

### 1. 1. 스크럼

- 아침마다 오전 10시 HackMD를 켜서 각자의 내용을 작성
  - 어제 했던 일,컨디션, 오늘 할 일
- 작성 완료후 Wiki 스크럼 페이지에 업로드

### 1. 2. 회고

- 매일 6시 45분에 만나서 함께 회고록 작성
- 개발일지 + 개인회고
    - 그날 개발한 내용, 어려웠던 점, 해결 과정 기록
    - 오늘 하루를 어떻게 보냈는지 소감 기록
    - 잘한 점이 있으면 스스로 칭찬해주고, 부족한 점은 개선점을 생각해보기

    
### 1. 3. 오프라인 & 온라인 회의
 - 시간 : 월요일
 - 장소 : 숭실대

<br> 
<br>

## 2. Git 

### 2. 1. Issue

- Backlog 작성
- Label : BE, FE, Common
- Milestone : 기능별 목표 (처음 2주, 이 후 1주)
- Kanban(Projects) : Back, Front
    - Issue(To do) -> In Progress -> Done -> Merged
- 작성방법
    - 스크럼 끝나고 본인의 오늘 할일을 작성하기
    - Bug는 그때 그때
- Issue Template
    - 제목
        - [FE] 기능이름-개발해야하는것..
        - [BE] 기능이름-개발해야하는것..
    - 내용
        ```
        ## :bulb: 이슈 내용
        - 해당 이슈의 내용과 기대되는 결과를 적어주세요.

        ## :white_check_mark: 작업 내용
        - [ ] Todo1
        - [ ] Todo2

        ## :rotating_light: 주의 사항
        - 작업 시 주의할 사항을 적어주세요.
        ```

### 2. 2. Commit

- 가능한 한글로 작성
- Commit Template
    ```
    # [TYPE]prefix: title-#01
    
    # 내용 
    
    #-------------------------
    # type can be
    #   FE : Frontend
    #   BE : Backend
    #-------------------------
    # prefix can be
    #   add : 기능 완성 X  
    #   feat : 기능 완성
    #   fix
    #   refactor
    #   chore
    #   docs
    #   test
    ```
    - 템플릿 적용하기 
    ```
    $ git config commit.template .템플릿파일.txt 
    ```

### 2. 3. Branch

- Upstream 
  - main
  - dev
  - release-FE
  - release-BE
- Origin
    - feat/...

### 2. 4. PR
- Pull Request Template
    - 제목
        - [FE] 내용..
        - [BE] 내용..
    - 내용
        ```
        ## :white_check_mark: 작업 내용
        - Todo1
        - Todo2

        ## :hammer: 변경로직 
        - 내용을 적어주세요. (리뷰 할 때 중요한 부분을 적어두도록 합시다.)

        ## :camera_flash: 스크린샷 (Optional)

        ## :lock: 관련 이슈(닫을 이슈)
        - close #issueNumber
        ```

### 2. 5. Review

- Web
    - 1명이상 리뷰했을 때 Merge가 가능
    - 리뷰 이후에 수정한 코드를 commit하여 스스로 Merge
<br>