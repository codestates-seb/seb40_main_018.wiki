## Why? DDD

- 멘토님을 만나 설계에 대한 이야기를 듣게 되었고 거기서 DDD나 헥사고날 아키텍처라는 키워드를 알게 되었다.
- 변경하게 된 이유? DDD의 장점?

### 그래서 DDD가 뭐냐고??

- 높은 응집력과 낮은 결합도로 변경과 확장에 용이한 구조로 만들어주는 설계 방법

### Domain이란??

- 실세계에서 발생할 수 있는 사건 그 자체

- 전술 패턴
- 전략 패턴

## [DDD 스터디](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/a210e0b0-8fc8-4a12-9454-d162737f3ace/2019_DDD_LiteSpring.md?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20221125%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20221125T070128Z&X-Amz-Expires=86400&X-Amz-Signature=f2cbb341b3a4705c36895da988cb0bd188f7ad0a5bab0337a75db45c24ac836e&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%255B2019%255D%2520DDD%2520Lite%2540Spring.md%22&x-id=GetObject)

유스케이스 정의

회원가입을 하고 로그인 한 뒤 일기를 작성한다

(회원가입)회원가입 - (로그인)로그인 - (일기 쓰기)일기(날씨 선택)(일기 저장)

→ 헥사고날 패턴 유스케이스 → 엔티티 접근

인풋 어댑터 인풋 포트

아웃풋 포트 아웃풋 어댑터




유스케이스 정의

회원가입을 하고 로그인 한 뒤 일기를 작성한다

(회원가입)회원가입 - (로그인)로그인 - (일기 쓰기)일기(날씨 선택)(일기 저장)

→ 헥사고날 패턴 유스케이스 → 엔티티 접근

인풋 어댑터 인풋 포트

아웃풋 포트 아웃풋 어댑터

[[[2019] DDD Lite@Spring.md](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a210e0b0-8fc8-4a12-9454-d162737f3ace/2019_DDD_LiteSpring.md)](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a210e0b0-8fc8-4a12-9454-d162737f3ace/2019_DDD_LiteSpring.md)

### 이벤트 스토밍

![DDD 1차.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ffa6b42e-23b9-4e33-a711-7b868b72aef1/DDD_1%EC%B0%A8.png)

### 애그리거트 정의

![image](https://user-images.githubusercontent.com/102038283/203921077-3d6d0c99-d612-4c26-9107-feed97f9b24c.png)
![image](https://user-images.githubusercontent.com/102038283/203921103-60becfb4-567d-4e1f-800e-a62b4f913e0a.png)
![image](https://user-images.githubusercontent.com/102038283/203921126-83fadf58-1da2-4f3d-83a5-9df6265eda1f.png)
![image](https://user-images.githubusercontent.com/102038283/203921151-351a3a71-f920-4663-be56-c1540769a4b4.png)



