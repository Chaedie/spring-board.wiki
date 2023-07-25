

### N+1 문제

JPA의 N+1 문제에 대한 아티클을 3번 정도 읽은 것 같다.
1개의 findAll 쿼리 + N개의 연관관계 찾는 쿼리가 실행된다는 이야기, Fetch Join으로 해결한다는 내용, JPA가 제공하는 Pagination은 사용못한다는 내용, 면접에서 꼭 질문하고, 요즘은 다들 대답한다는 이야기 등등등...
그런데 실제로 개발하면서 만나는 것과 한번 읽어보는 건 많이 다른가보다.

더미데이터를 위해 1만건의 게시글 insert 이후 리스트 페이지를 열었는데 왠 쿼리가 아래처럼 너무 많은걸 확인했다. 처음엔 아 10개 정도 되나보다. 라고 가볍게 넘겼는데 생각해보면 10번 쿼리를 치는게 아니라 List<Post>로 한번의 쿼리로 가져오는건데 이상하더라. 

그리고 깨달았다. 아 이게 N+1이구나..!

<img width="1612" alt="Screenshot 2023-07-20 at 8 30 06 PM" src="https://github.com/Chaedie/spring-board/assets/88099590/608fe2c9-046c-4605-9ec5-48f960360072">


#### 해결

유명한 문제라 문제 발견을 금방한 것처럼 해결방법도 금방 찾을 수 있었다.

- `spring.jpa.properties.hibernate.default_batch_fetch_size=1000` 이렇게 배치 페치 사이즈를 늘려주는것, 기존의 코드 상 10번의 댓글 카운트, 10번의 파일 유무 확인으로 20번의 쿼리가 추가로 실행되었었다.
- `default_batch_fetch_size=2`로 늘려주면 5번 + 5번의 쿼리를 실행
- `default_batch_fetch_size=5`의 경우 2번 + 2번의 쿼리 실행

<img width="760" alt="Screenshot 2023-07-20 at 9 08 24 PM" src="https://github.com/Chaedie/spring-board/assets/88099590/69cbab96-2bb1-4bce-96be-7b1a6f46de90">

#### 생각

- N+1 문제의 경우 워낙 유명하고, JPA를 시작하자마자 들었던 말이라 금방 원인을 찾을 수 있었다. 
- 평소에 다양한 문제 케이스에 대한 아티클을 읽어 두면 문제 발생 시 그냥 넘기지 않고 조기에 발견할 수 있다.
- 다만 직접 겪어 보지 않으면 와닿지 않을 수 있다는 점도 염두에 둬야한다. ㅎㅎ 
- Nit: 스크린샷을 찍고 보니 teamList 처럼 조회는 잦지만 변경은 잘 되지 않는 쿼리는 캐싱을 적용해야겠다... teamList는 RedisTemplate이 아닌 어노테이션으로 적용해봐야겠다.

### 영속성 컨텍스트와 Update 로직

- 이동욱 님 책을 보는데 update 로직에 `repository.save()`가 없더라.
- `@Transactional` 내부에서 DB에서 데이터를 가져오면 영속성 컨텍스트가 유지되고, 값을 변경하면 트랜잭션이 끝나는 시점에 해당 테이블에 변경분을 반영한다. -> Update 쿼리 날릴 필요없다. (더티 체킹)