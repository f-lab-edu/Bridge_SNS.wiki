# 📁 Bridge-SNS의 Non Functional Features

## 📝 Request Per Second?
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 대략 동시 사용자가 10,000명인 SNS를 목표로 한다.   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 대략 초당 1,000개의 요청을 처리해야 한다고 가정   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 요청에 대한 응답 시간은 게시물 작성 및 조회에 100ms 그 외에 3s를 목표로 한다.   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 자바 WAS서버는 대략 초당 수 백개의 요청을 처리 가능하므로, 4 ~ 5 개의 서버를 클러스터 방식으로 구성하여 RPS를 처리   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 가능하다면 Tomcat 서버의 최적화(서버의 스레드 풀 크기, 메모리 할당량, 커넥터 구성 등을 조절)를 시도하여 RPS나 TPS 처리에 효과적인 서버 구성을 목표   


## 📝 Authentication
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 인증 방식에는 세션과 토큰 방식이 크게 존재한다.   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 처음엔 토큰 방식이 성능과 확장성에 보다 유리하다 생각하여 JWT토큰 방식을 사용하려 하였으나 보안에 취약한 측면이 있어 세션 방식을 선택하기로 선회   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 세션 방식은 확장성과 성능이 떨어지는 대신 보안과 사용자 관리에 보다 용이하다고 판단.   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 스티키 세션, 세션 클러스터링, 세션 스토리지 방식 중 세션 스토리지 방식이 이 중에 서비스에 적합하다고 판단.   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 우선 세션 방식을 도입하되, 추후 가능하다면 토큰 방식을 일부 사용해서 사용성과 성능 측면에서도 향상을 꾀하기로 함.   


## 📝 Caching Layer
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: DB에 매 번 접근하여 자료를 갖고오는 것은 성능 측면에서 매우 비효율적이라고 판단   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 따라서 Caching Layer를 두어 자주 사용되는 자료에 빠르게 접근하는 것이 성능 향상에 기여한다고 생각하였다        
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 여기서 선택지로 Redis와 Memcached를 찾았음      
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: Web SNS에는 다양한 데이터 구조를 사용 가능하고 영구 저장소, 데이터 셋의 복제와 샤딩 등을 지원하는 Redis가 보다 적합하다고 판단   


## 📝 Query Optimization
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 메인 페이지의 기능은 서로 다른 테이블들을 Join해야 하는데 이 과정에서 성능이 떨어질 수 있다.   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: Inner Join방식과 Indexing기능을 활용하여 성능 향상을 시켜보기로 하였다.   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 이를 위해서는 다음의 테이블 컬럼들이 필수 정보로 판단되었다.   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 팔로워 테이블: 팔로워 ID, 다른 사용자 ID   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 사용자 테이블: ID   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 포스트 테이블: ID, 작성일, 수정일   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 사진 테이블: 포스트 번호   
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 좋아요 테이블: 포스트 번호   


## 📝 Synchronizing?
&nbsp;&nbsp;&nbsp;&nbsp;:radio_button: 동일한 게시물에 사용자들이 동시에 접근을 한 경우, 어떻게 처리해야 할까?   