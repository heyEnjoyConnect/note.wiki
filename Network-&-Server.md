## network
data를 교환하는 시스템의 모음  
여러 규약들은 아래에서 살펴보자.

http 1.0

- 단순 req/res 지원
- 1.0+ 가 되면서 kepp-alive 헤더 지원

http 1.1

- keep-alive 헤더가 없어도 연결 지속

- 커넥션 파이프라인 제공

http 2.0(spdy)

- 연결 지속, 파이프라인, 하나의 커넥션에 멀티 비동기 req 가능
- https 사용

cache
http res code중 하나인 304는 반드시 제거
서버측의 ETag 제거 및 큰 max-age 설정 필수

몇가지 용어

http 요청 방식 중 get, post 차이점
* get: URL에 변수 포함, 데이터 노출, 길이 제한 있음, 캐시될 수 있음. 
* post: 데이터가 BODY 에 포함, URL에 데이터 노출 안됨, 길이 제한 없음, 캐시되지 않음.  

host: 인터넷을 통해 여러 컴퓨터들과 쌍방향 통신이 가능한 컴퓨터!

ex) https://google.co.kr/search?q=web
URL: https://google.co.kr/search
URI: https://google.co.kr/search?q=web

client: use service
server: provide service
protocol: ssh, http, https ftp, smtp etc..
cookie: 파일 저장
session: 메모리 저장(브라우저 클로즈되면 날라감)
restful: 오픈된 api - 보안, 인증이 늘 따라다닌다.

상태 코드 클래스

- 1xx 리퀘스트 받아서 처리중

- 2xx 리퀘스트 처리 완료

- 3xx redirection, 리퀘스트 처리 완료 후 추가 동작 필요

- 4xx client error

- 5xx server error

- 304 리소스는 있는데 너가 보낸 조건과 다르자나!

- 403 액세스 거부

- 503 서버 과부하, 점검중

OSI 7 Layer (view image)

- 물리 계층
    - data 전송을 위해 매체가 필요하다.
    - host를 전송 매체와 연결하기 위한 규칙 담당.

- 데이터 링크 계층
    - data 전송을 위해 여러 중개 시스템 필요.

    - 어떤 중개 시스템을 거쳐야 하는지 담당. (router)

- 전송 계층

    - 송,수신 사이의 연결 기능 담당.

- 세션 계층

    - 전송 계층보다 상위의 논리적인 연결 담당.

- 표현 계층

    - 올바른 data를 표현 담당.

    - 압축, 암호화 등의 기능 수행.

- 응용 계층

    - 사용자를 위한 다양한 네트워크 응용 환경 지원

조건부 GET

web cache 와 관련이 있다.
origin server의 data는 최신 것으로 업데이트가 되어 있는데 web cache에 있는 복사본 data 는
업데이트 이전에 생성된 복사본 data 일 수 있다.

- expire

- 불필요한 req 방지
- etag 다 제거해야 조건부 get 이 안날라가고 가벼워진다.

상대에게 데이터를 확실하게 보내는 일

TCP는 three way handshaking 방법으로 패킷을 보낸 후 잘 보내졌는지 상대에게 확인하러 간다.

송신측 ——— SYN(패킷을 보냅니다) ———> 수신측
송신측 <——— SYN/ACK(응 잘받았어) ——— 수신측
송신측 ——— ACK(알겠어) ———> 수신측

서버에 임무 부여 HTTP 메소드

- GET: 리소스 요구
- POST: 메소드 엔티티 전송
- PUT: 파일 전송
- HEAD: 메세지 헤더 취득(메세지 바디는 돌려주지 않음)

proxy, gateway

- protocol (http, https…) <——proxy—> 동일 protocol (http, https…) => 스위키, NGC, CDN(아카마이)
- protocol (http, https…) <——gateway—> 다른 protocol (https, http…) => thrift 통신 (Nginx: proxy server)

edge server 컨텐츠 정적

- L4: IP 기준 (health check) - redis 여러개
- L7: IP + port 둘다 (Redis: key, value 로 이루어짐, 굉장히 빠름(메모리에서 처리하기 때문) HDD 에 백업)

HTTPS## port 번호 443 => 서버의 인증서가 존재해야 하는데 단일 도메인 인증서의 경우 웹호스팅에서 문제가 발생한다.

SSL

ssl(secure socket layer) 프로토콜은 처음에 netscape사에서 웹서버와 브라우저 사이의 보안을 위해 만들었다. ssl은 certification authority(ca)라 불리는 서드파티로부터 서버와 클라이언트의 인증을 하는데 사용.


## Redis (Remote Dictionary Server)
- NoSQL(Not only SQL), 단순 검색, 추가가 쉽다.  
- key, value 형태의 Database.  
- 처리 속도가 빠르다. 메모리, DISK에 저장하지만 속도는 Memcached 와 큰 차이가 없다.  
- 프로세스가 죽거나 장비가 Shutdown 되도 Data 복구가 가능하다.  
- 만료일 지정하여 데이터 삭제 가능하다.  
- 저장소 메모리를 재사용하지 않는다.  
- 문자열, Set, Sorted Set, Hash, List 등의 다양한 Data Type을 지원한다.  

## Memcached
- 처리 속도가 빠르다. 속도가 느린 DISK 를 거치지 않고 메모리에만 저장되므로 빠르다.  
- 프로세스가 죽거나 장비가 Shutdown 되면 데이터가 사라진다.  
- 만료일 지정하여 데이터 삭제 가능하다.  
- 메모리 재사용 가능, 메모리가 부족하면 LRU(Least recently used) 알고리즘에 의해 데이터가 삭제된다.  
- 문자열만 지원한다.  
