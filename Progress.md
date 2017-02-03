# 2017-02-01 (WED)

* `PingResource` 를 만들었다.
 * org.glassfish.jersey.containers:jersey-container-servlet:2.25
* web server 를 띄우고 싶은데, 어떤 선택을 내리는게 좋을지 고민이다.
 * [Jersey User Guide](https://jersey.java.net/documentation/latest/user-guide.html#deployment.http) 에 HTTP Server 에 대한 부분이 있다.
 * 5가지 선택지가 있는데 어떤 기준으로 선택해야할지 모르겠다.
 * 밑에보면 servlet container 로서 배포하는건 선택지가 따로 더 있다.
* 일단 Grizzly HTTP 서버로 최소 구현해놨다.

# 2017-02-02 (THU)

* CoucbBase 를 설치해봤다.

# 2017-02-03 (FRI)

* Facebook authentication 으로만 가입/로그인하는 간단한 프로세스를 생각했다.
* Jersey 에 결합할만한 참고할만한 자료나 라이브러리가 있을까 싶어 찾아봤다. 마땅히 라이브러리가 있어보이지는 않고, [블로그 포스트](http://javapapers.com/java/java-facebook-login-with-oauth-authentication/)를 하나 찾았다.
* Couchbase web console 로그인에 문제가 있어서 지우고 다시 설치했다.
* Couchbase SDK 문서를 따라 default bucket 에 document 를 하나 추가하고, 이걸 다시 get 해오는 코드를 작성하고 실행되는걸 확인했다. NoSQL 을 직접 써보는건 처음인 셈인데 간편하다. `CouchbaseClient` 클래스에 적었다.
* **task 들은 Couchbase 에 차곡차곡 insert 되고, 어떤 유저의 어떤 플로우에서 현시점에 처리해야 하는 (유일한) task 를 반환하는 작업은 Couchbase 의 view 를 활용하면 좋지 않을까 생각해봤다.**