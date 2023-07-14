Welcome to the spring-board wiki!

#### 게시글 작성 시 게시글 당 여러 파일 저장이 어려움 (JPA Mapping 개념 부족)

> 23.07.12. 20:09

- 이를 해결하기 위해 우선 한 게시글 당 하나의 파일만 저장되도록 구현할 예정
- 이후 SPRING 강의와 JPA 학습 후 다시 작성해볼 예정

---

> 23.07.13.

- `<자바 ORM 표준 JPA 프로그래밍>`에 아래와 같은 내용이 나왔다.
- 데이터 중심 설계의 문제점
    - 이 예제의 엔티티 설계가 이상하다는 생각이 들면 객체지향 설계를 의식하는 개발자
    - 자연스러웠다면 데이터 중심의 개발자일 것이다.
    - → 이 방식은 객체 설계를 테이블 설계에 맞춘 방법이다. 특히 테이블의 외래 키를 객체에 그대로 가져온 부분이 문제다. 왜냐면 RDB는 연관 객체를 찾을 때 외래 키를 사용해서 조인하면 되/지만 객체에는
      조인이라는 기능이 없다. “객체는 연관된 객체를 찾을 때 참조를 사용해야 한다.”

    ```java
    // Join 방식
    Order order = em.find(Order.class, orderId);
        
    //외래 키로 다시 조회
    Member member = em.find(Member.class, order.getMemberId());
    ```

    ```java
    // 객체 참조 방식
    Order order = em.find(Order.class, orderId);
    Member member = order.getMember(); // 참조 사용
    ```
- 위 내용이 내가 헷갈린 포인트와 맞닿아 있다.
- SQL 쿼리로 생각하면 JOIN을 하는게 당연한데 JPA에선 어떻게 조인을 하는지 (객체 참조를 하는지) 사고 흐름 자체가 달랐던 것 같다.
- 어느 정도 깨달음을 얻었지만 기초가 부족하니 책 완독 후 개발 진행할 예정.

---

> 23.07.14 00:00

- 책을 통해 다대일, 일대다 연관관계 매핑에 대해 공부하고 바로 개발을 진행했다.
- 하지만 그럼에도 불구하고 꽤 많은 시간을 헤매었다.
    - 1)양방향 연관관계 매핑을 제대로 해줘야 한다는 점,
    - 2)builder 패턴을 통해 post를 만드는 경우 `List<UploadFile>` 이 null이 나올 수 있다는 점을 몰랐다.
    - 3)또한 `@OneToMany(mappedBy = "post", cascade = CascadeType.ALL)`에서 CascadeType.ALL 또는 PERSIST를 통해 JPA에게 자동으로 매핑된
      엔티티들을 한번에 save해주라고 설정할 수 있음을 몰랐다.
- 꽤 많은 시간을 "연관관계", "파일첨부" 에 시간을 보냈는데 머리로는 간단한 작업들이 막상 개발할 때는 정확하게 모르고 있는 개념이 많다는걸 알게 됐고, 더 많은 문제를 만나고 해결하는 과정을 통해 겸손함과
  실력을 쌓고 싶다고 생각했다.


---

#### 공부한 책 

![image](https://github.com/Chaedie/spring-board/assets/88099590/fee46e24-69d4-4e15-96a8-bcc361d2d1a3)
