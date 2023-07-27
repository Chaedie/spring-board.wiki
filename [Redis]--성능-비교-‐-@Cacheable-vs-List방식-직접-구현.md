## 결론
- 유의미한 차이는 보이지 않음
- 다만 개념적으로 생각해보면 @Cachable 방식의 경우 insert delete가 발생하는 시점에 select이 다수 발생하면 cache miss가 갑자기 많아지고, DB콜이 비정상적으로 많아질 가능성이 있다. 따라서 insert, delete 후 바로 push, remove를 통해 cache를 update해주는 list 방식이 더 좋다고 생각한다.

#### 성능 측정

flushall
select (cache miss)
select (cache hit)
insert
delete
select (cache miss)
select (cache hit)

##### @Cacheable

```
Hibernate: select team0_.team_id as team_id1_3_, team0_.team_korean_name as team_kor2_3_, team0_.team_name as team_nam3_3_ from team team0_
StopWatch '': running time = 34615291 ns
---------------------------------------------
ns         %     Task name
---------------------------------------------
034615291  100%  

StopWatch '': running time = 22318250 ns
---------------------------------------------
ns         %     Task name
---------------------------------------------
022318250  100%  

Hibernate: insert into team (team_korean_name, team_name) values (?, ?)
2023-07-21 16:07:48  INFO 13626 --- [io-9090-exec-10] c.e.s.g.aop.QueryExecutionTimeAspect     : Execution time of save(): 16 ms
StopWatch '': running time = 39185625 ns
---------------------------------------------
ns         %     Task name
---------------------------------------------
039185625  100%  

Hibernate: select team0_.team_id as team_id1_3_0_, team0_.team_korean_name as team_kor2_3_0_, team0_.team_name as team_nam3_3_0_ from team team0_ where team0_.team_id=?
2023-07-21 16:07:52  INFO 13626 --- [nio-9090-exec-1] c.e.s.g.aop.QueryExecutionTimeAspect     : Execution time of findById(): 16 ms
Hibernate: delete from team where team_id=?
2023-07-21 16:07:52  INFO 13626 --- [nio-9090-exec-1] c.e.s.g.aop.QueryExecutionTimeAspect     : Execution time of delete(): 15 ms
StopWatch '': running time = 36495708 ns
---------------------------------------------
ns         %     Task name
---------------------------------------------
036495708  100%  

Hibernate: select team0_.team_id as team_id1_3_, team0_.team_korean_name as team_kor2_3_, team0_.team_name as team_nam3_3_ from team team0_
StopWatch '': running time = 29366250 ns
---------------------------------------------
ns         %     Task name
---------------------------------------------
029366250  100%  

StopWatch '': running time = 11224000 ns
---------------------------------------------
ns         %     Task name
---------------------------------------------
011224000  100%  

##### list

StopWatch '': running time = 48741666 ns
---------------------------------------------
ns         %     Task name
---------------------------------------------
048741666  100%  

StopWatch '': running time = 25797459 ns
---------------------------------------------
ns         %     Task name
---------------------------------------------
025797459  100%  

Hibernate: insert into team (team_korean_name, team_name) values (?, ?)
2023-07-21 16:07:15  INFO 13655 --- [io-9090-exec-10] c.e.s.g.aop.QueryExecutionTimeAspect     : Execution time of save(): 15 ms
StopWatch '': running time = 27862958 ns
---------------------------------------------
ns         %     Task name
---------------------------------------------
027862958  100%  

Hibernate: select team0_.team_id as team_id1_3_0_, team0_.team_korean_name as team_kor2_3_0_, team0_.team_name as team_nam3_3_0_ from team team0_ where team0_.team_id=?
2023-07-21 16:07:19  INFO 13655 --- [nio-9090-exec-1] c.e.s.g.aop.QueryExecutionTimeAspect     : Execution time of findById(): 18 ms
Hibernate: delete from team where team_id=?
2023-07-21 16:07:19  INFO 13655 --- [nio-9090-exec-1] c.e.s.g.aop.QueryExecutionTimeAspect     : Execution time of delete(): 19 ms
StopWatch '': running time = 40060791 ns
---------------------------------------------
ns         %     Task name
---------------------------------------------
040060791  100%  

StopWatch '': running time = 16600208 ns
---------------------------------------------
ns         %     Task name
---------------------------------------------
016600208  100%  

StopWatch '': running time = 13001125 ns
---------------------------------------------
ns         %     Task name
---------------------------------------------
013001125  100%  

```
