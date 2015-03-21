# apache spark

### Complex Event Processing
실시간 처리를 위한 아키텍쳐 개념이다. 데이터를 이벤트 관점에서 바라보며, 데이터를 실시간으로 분석하고 패턴 인지, 반응하는 시스템이다. 다양한 고속의 이벤트 스트림을 **In-Memory 기반 **으로 Real-Time 처리가 가능하다.

#### SPARK?
인메모리 처리가 기본으로 빠르다. RDD(Resilent Distributed Datasets)라는 읽기 전용(immutable) 데이터 구조를 기반으로 연산은 RDD에서 RDD 변환을 연쇄적으로 처리한다. 이를 이용해 클러스터 노드에서 오류가 발생하여 데이터가 손실된 경우, 연쇄적 변환에 대한 정보를 바탕으로 남아있는 RDD에서 다시 계산하는 방식으로 장애를 대처한다.

이러한 장점으로 인해 iterative algorithm과 interactive data mining에 효과적이다.

#### coares-grained vs fine-grained
[병렬 컴퓨팅](http://ko.wikipedia.org/wiki/%EB%B3%91%EB%A0%AC_%EC%BB%B4%ED%93%A8%ED%8C%85)

> coarse-grained 
특정 프로세스를 큰 덩어리로 나눈다. functional operator

> fine-grained
잘개 쪼갠다.

### RDDs : re-silent distributed datasets
RDD의 목적은 fault-tolerance를 효율적으로 제공하는 것이다.

distributed shared memory나 key-value store, db, picollo와 같은 기존 방식은 fined-grained update 기반이다. 이러한 방법은 각 머신에서 로그를 업데이트하거나 머신간 데이터를 replicate하는 방법으로 fault-tolerance를 유지한다. 두 방법 모두 비용이 많이 든다.

RDD는 coarse-grained transformation이다. 같은 ooperation을 여러 데이터에 적용한다. transformation을 logging하고, 이를 이용해 데이터셋을 만든다(lineage). 실제 데이터보다는. RDD의 partition이 유실된다고 하더라도 다른 RDD로부터복구할 수 있다. replication을 할 필요가 없다.

###### RDD Abstraction
RDD는 read-only다. 
persistence
partitioning

#### Applications Not Suitable for RDDs
 RDDs are best suited for batch applications that apply the same operation to all elements of a dataset.
 less suitable for applications that make asynchronous fine-grained updates to shared state, such as a storage system for a web application or an incremental web crawler





###### 참고
- [Spark 활용하기 : 빅데이터 어플리케이션용 고속 인메모리 컴퓨팅](http://whiteiness.tistory.com/3)
- [SPARK/SHARK](http://www.slideshare.net/DaegeunKim/spark-and-shark-16055072)
- [빅데이터 플랫폼 아키텍쳐 두 가지](http://hochul.net/blog/bigdata-architecture-realtime-batch-hadoopeco/)
- [빅데이터 분석의 또 다른 패러다임 - 실시간](http://www.dbguide.net/knowledge.db?cmd=specialist_view&boardUid=180895&boardConfigUid=108&boardStep=0&categoryUid=)
- [실시간 빅데이터는 어떻게 분석할까](http://helloworld.naver.com/helloworld/textyle/694050)