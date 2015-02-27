## JPA STUDY 1

###### JPA 관심 가진 계기
 2013년에 개발을 처음 접하고 프로젝트를 시작하면서 개발 중심은 항상 DB였다. Xbatis는 기본으로 깔아두고 시작했다. 입사후에도 배정받은 팀에서도 spring myBatis 기반이다.
 의문이 든건 신입 교육에서였다. 교육도 별반 다르지 않게 myBatis에 spring 기반으로 진행했다. 마지막에 3일 시간을 주고 간단한 프로젝트를 만드는 과정을 거쳤다. 마지막 심사 때 저 팀은 데이터 설계 중심으로 프로젝트를 진행하는 것 같다, 라는 말을 들었다. 그 말을 듣고 무슨 의미인가 곰곰히 생각해보았다. 당연히 DB 설계부터 먼저하고 들어가는게 맞지 않나?

집에 와서 검색해보니 ORM이라는 방법이 있다고 한다. hibernate니 orm이니 들어보기는 했지만 뭔지 명확하게 잘 모르겠다. 인터넷을 검색하다보니 50분 가량의 동영상이 있다.

@[haroopad](https://www.youtube.com/watch?v=OOO4H3BAetU)

와, 듣다보니 굉장히 좋은 것 같다. 그런데 많이 알아야지 도입이 가능하단다. 외국에선 이렇게 많이 쓰이는 기술인데, 한국에서 잘 쓰이지 않는다는 점이 신기했다. 왜 잘 쓰이지 않을까? 당장 우리 팀만 해도 이런건 전혀 고려조차 하지 않고있다.

배우기가 쉽지 않다는데, 그 때문일까? 일단 외국에서 많이 씀 + 생산성이 좋음 이라는 말을 듣고보니 끌린다!!!


###### JPA가 뭘까
JPA는 Java Persistence API의 약자다. 영어 못함 + 초보 개발자인 나로서는 약자를 봐도 무슨 의미인지 이해가 되지 않는다. persistence의 의미는 `(없어지지 않고) 계속[지속]되다` 이다. 개발에선 `영속성`이란 의미로 쓰인다. 이런 영속성이 보장되지 않는다면 컴퓨터가 종료될 때 RAM에 있는 데이터도 사리진다. 따라서 파일이나 DB 등에 데이터를 저장해 프로그램의 `영속성을 보장`한다. 이를 persistence 화 라고 부른다.

아래그림과 같이 여러 레이어를 두어서 각 레이어가 해당 역할에 맡는 책임을 지는 것을[Multitier architecture](http://en.wikipedia.org/wiki/Multitier_architecture) 라고 한다. 
![layer](../img/layer.gif)
persistence layer는 프로그램의 persistence를 담당한다. 일반적으로는 database management system과 상단 layer를 연결해주는 역할을 한다. application은 data를 모으고, 다듬고, 바꾸고, 보여주는 것이 주된 역할이다. 그만큼 효율적으로 data를 저장소에 저장하고 인출하는 방법이 중요할 수 밖에 없다.

 JDBC는 1997년 jdk 1.1에 발표되었다. Object Database Connectivity의 java specification이다. JDBC의 interface는 simple하지만, sql 언어는 그렇지 않다. sql 표준화를 위한 노력에도 불구하고 여전히 sql을 작성하는 것은 복잡하며 db vendor에 따른 차이가 있다. 또한 java code와 SQL text간의 coupling 문제도 있다. ( DB가 바뀌면 죄다 바꿔줘야 한다 )

java에서 db에 접근하는 일반적인 방법은 JDBC다. 아래는 spring jdbc로 데이터를 조회하는 [예제](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/jdbc.html)다.
```java
Actor actor = this.jdbcTemplate.queryForObject(
        "select first_name, last_name from t_actor where id = ?",
        new Object[]{1212L},
        new RowMapper<Actor>() {
            public Actor mapRow(ResultSet rs, int rowNum) throws SQLException {
                Actor actor = new Actor();
                actor.setFirstName(rs.getString("first_name"));
                actor.setLastName(rs.getString("last_name"));
                return actor;
            }
        });
```

 sql을 직접 작성해야 하며 db의 row, column을 java object로 바꾸기 위해 많은 코드를 작성해야 한다. 간단한 쿼리라 망정이지 컬럼이 한 20개 정도 되는 테이블이라고 생각해보자. 머리 터진다. 이런 복잡도를 해결하기 위한 솔루션이 JPA다. RDB의 table과 domain model의 class를 mapping 해준다. Object-Relational Mapping(ORM) 이라고 한다.

 그렇다면 MyBatis와 JPA의 차이점이 궁금해진다. MyBatis는 persistence를 위한 data mapper다. data mapper는 JDBC와 full orm 사이에 있다. application developer가 raw sql 구문을 만들고 framework는 sql을 실행하고 데이터 결과를 매핑해주는 역할을 한다. 이러한 data mapper의 장점은 sql을 자유자재로 컨트롤 할 수 있다는 것이다. stored procedure나 다른 모든 sql 기능을 사용하는 것이 가능하다. 또한 full-blown ORM framework를 사용하는 것에 비해 framework 사용에 의한 overhead가 적다.
 하지만 sql을 하나하나 관리해야하고 data model에 변경이 생길 경우 sql 또한 바꿔줘야 하는 부담이 생긴다. 변화에 취약하다. 
 
 다른 java object와 마찬가지 방법으로 persistence API를 활용해 데이터를 persist 할 수 있다. 오븍제트가 일반 자바 객체이기 때문이다. 이런 persistence model을 POJO(Plain Old Java Object) persistence 라고 한다.
 
 JPA의 가장 중요한 측면은 object는 POJO라는 것이다. 
 








