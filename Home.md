# spring‐board 프로젝트

- Spring Boot, JPA, Redis, DB 학습을 위한 프로젝트입니다.
- 기간 23.07.11 ~ 23.08.01 (3주)

## 프로젝트 목적
- Java/Spring-boot를 활용한 백엔드 개발 학습
- JPA, DB 학습 (성능 최적화)
- Test Code 학습
- Redis 학습
- 책 독파를 위한 명분 제공
    - 자바 ORM 표준 JPA 프로그래밍
    - 스프링 부트 핵심 가이드        
    - Real MySQL 8.0
    - 가상 면접 사례로 배우는 대규모 시스템 설계 기초
    - (스프링 시큐리티 인 액션) <- 안 좋은 책
    - 도메인 주도 개발 시작하기: DDD 핵심 개념 정리부터 구현까지
- 이력서 첨부, 면접 질답 생성
 
## 요구사항 및 계획

- 게시글 CRUD
    - [x] 글 작성 CRUD
    - [x] 페이지네이션
    - [x] AWS S3 활용 사진 1개 첨부
    - [x] [JPA 연관관계 매핑 학습 후 사진 여러 건 추가 및 수정](https://github.com/Chaedie/spring-board/wiki/AWS-S3%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%A0%80%EC%9E%A5,-%EC%88%98%EC%A0%95-(23.07.12-~-23.07.14))
    - [ ] 글 수정 시 이미지 수정 기능 추가
- 댓글 CRUD
    - [x] 댓글 CRUD
- 비회원 기능
    - [x] 비회원 글 작성 시 이름 비밀번호 추가
    - [x] 비회원 글 수정
    - [x] 비회원 글 삭제
    - [x] 비회원 댓글 작성 시 이름 비밀먼호
    - [ ] 비회원 댓글 삭제 - (같은 로직이므로 보류)
- 회원 기능
    - [x] [[인증] 회원 가입, 로그인](https://github.com/Chaedie/spring-board/pull/23)
        - @Transactional을 select에도 넣는 이유
        - [x] 밸리데이션 추가
        - [ ] 테스트 코드 작성
        - [x] 회원 가입 시 메일 인증 또는 문자 인증
            - [ ] [쿼리 속도 비교, 대용량 배치 Insert](https://github.com/Chaedie/spring-board/wiki/%EC%9D%B8%EC%A6%9D%EB%A9%94%EC%9D%BC-%EC%BF%BC%EB%A6%AC-%EC%86%8D%EB%8F%84-%EB%B9%84%EA%B5%90,-%EB%B0%B0%EC%B9%98-%EB%8C%80%EC%9A%A9%EB%9F%89-Insert-(%EA%B0%91%EC%9E%90%EA%B8%B0-%EA%B6%81%EA%B8%88%ED%95%B4%EC%84%9C-%ED%95%B4%EB%B3%B8))
            - [ ] 이메일 인증, 코드 테이블 Redis로 이동
            - [ ] [이메일 인증 버튼 여러번 누를 경우 어떻게 처리 할건지??](https://github.com/Chaedie/spring-board/wiki/%ED%9A%8C%EC%9B%90-%EA%B0%80%EC%9E%85-%EC%8B%9C-%EB%A9%94%EC%9D%BC-%EC%9D%B8%EC%A6%9D-%EB%98%90%EB%8A%94-%EB%AC%B8%EC%9E%90-%EC%9D%B8%EC%A6%9D)
        - [ ] OAuth2, 소셜 로그인 적용
    - [ ] [인가] 로그인 된 팀에 따라 게시판 입장 가능 여부
    - [ ]  마이페이지 (프로필 사진, 로그인 수, 글 리스트, 댓글 리스트)
- 통계 기능
    - [x] [팀 게시판 추가](https://github.com/Chaedie/spring-board/wiki/%ED%8C%80-%EA%B2%8C%EC%8B%9C%ED%8C%90-%EC%B6%94%EA%B0%80)
    - [ ] 게시글 조회수
    - [ ] 게시판 별 조회수
    - [ ] 사이트 Today, Total
    - [ ] 회원 수, 게시글 수, 댓글 수
- 추가 학습
    - [x] lucy-xss-servlet 세팅
    - [x] logger 세팅
    - [x] [에러 처리 핸들러 설정](https://github.com/Chaedie/spring-board/wiki/ExceptionHandler-%EC%A0%95%EC%9D%98)
    - [ ] 부하 데이터 뽑기
    - [ ] [스케쥴] 지속적으로 게시글 작성 되도록
    - [ ] 게시글 많은 경우 최적화
        - [ ] Redis 세팅
        - [ ] navBar 팀 정보 캐싱
        - [ ] 리스트 페이지 캐싱
        - [ ] 통계 데이터 캐싱
    - [ ] 유량제어 학습
    - [ ] Data-JPA -> MyBatis 변경 (또는 Native Query 적용) SQL 실행 계획 확인 및 최적화
    - [ ] Java에서의 비동기 학습