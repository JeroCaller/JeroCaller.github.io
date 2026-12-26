---
title: "[Nginx] Nginx 개요"
category: "Infra & Cloud"
tag: ["Nginx", "Web server", "Server", "Network", "Concurrency", "동시성", "Apache", "httpd", "Socket", "Event", "Event loop", "Event driven programming", "EDP", "I/O multiplexing", "I/O", "multiplexing", "Structure", "Architecture", "Linux", "C10K", "Process", "Thread", "Multi-process", "Multi-threading"]
---

참고하면 좋을 이전 글들

- “[**[Docker] 웹 앱을 로컬에서 도커로 띄워보기 예시**](/infra%20&%20cloud/docker-web-app-deployment-example/)”
- “[**[Node.js] Node.js 개요 - 개요**](/node.js/nodejs-%EA%B0%9C%EC%9A%94/#%EA%B0%9C%EC%9A%94)”
- “[**[지식/이론] 운영체제의 프로세스 관리**](/knowledge/cs-process-management-by-os/)”
- “[**[OS] 운영체제의 구조**](/infra%20&%20cloud/os-structure-of-os/)”
- “[**[OS] 리눅스 개요**](/infra%20&%20cloud/os-overview-of-Linux/)”

지난 “[**[Docker] 웹 앱을 로컬에서 도커로 띄워보기 예시**](/infra%20&%20cloud/docker-web-app-deployment-example/)”라는 글에서는 도커로 웹 앱을 배포해보는 연습을 진행해보았었다. 여기서 웹 서버를 마련하기 위해 Nginx를 사용했었다. 이 과정에서 Nginx에 대해 들어보긴 했지만 실제로 사용해보는 것과 관련 개념들을 접하는 건 처음이었기 때문에 이 기회에 Nginx 웹 서버에 대해 정리하고자 하여 이 글을 작성한다[^1]. 

이 글에서는 Nginx란 무엇인지, 그리고 어떠한 기능들이 있는지에 대해 짧게 살펴보고, Nginx 웹 서버의 동작 구조 및 원리에 대해 집중적으로 살펴보도록 하겠다. Nginx에 대해 파헤치다보니 네트워크를 통한 동시 사용자의 요청 처리를 위해 어떤 구조를 가졌었는지, 그리고 동시 사용자 수가 늘어남에 따라 기존 구조에 한계가 드러남으로써 새로운 해결책이 등장하는 등, 그냥 넘기기에는 중요해보이는 그 역사와 서버 구조의 변화에 대해 접했기 때문이다. 이를 알아봄으로써 단순히 Nginx라는 웹 서버가 높은 동시 요청을 처리할 수 있게된 원리 뿐만 아니라 운영체제와 네트워크에 대한 지식도 함께 살펴볼 수 있는 좋은 기회라 생각하여 이렇게 글로 정리하게 되었다. 

그 외에 필자가 앞서 소개한 이전 글대로 실습을 하면서 Nginx에 대해 별도로 궁금해졌던 설정 파일 관련 내용, reverse proxy 등의 다른 개념들은 분량상 나중에 다른 글에서 별도로 다뤄볼 예정이다. 

# Nginx

Nginx는 2004년에 처음으로 세상에 나온 웹 서버이다. 정적 파일 제공이라는 웹 서버 본연의 기능뿐만 아니라 reverse proxy, proxy server, content cache, load balancing 등의 다양한 기능들도 제공한다. 

본래 기존에 Apache라는 웹 서버(httpd라고도 불린다)가 이미 존재하고 있었다. 이 Apache보다 더 나중에 나왔지만 더 낮은 메모리 사용량, 더 높은 성능과 동시성을 보여줘 나중에는 Apache보다 Nginx가 더 많이 쓰이기 시작했다. 본래 Nginx는 Apache의 단점을 보완하고 함께 사용하기 위해 만들어진 프로그램이란 걸 생각하면 아이러니한 점이기도 하다. 

<div style="text-align:center; margin:1em;">
  <img src="/images/2026-12-27/web-server-introduction-of-nginx/1.png" alt="image">
</div>

참고 사진 1-1. 2026년 10월 기준 웹 서버 사용 통계 자료. Nginx와 Apache의 수치(Overall)를 비교해보면 Nginx가 더 점유율이 높은 것을 알 수 있다. 이전 몇 년 전의 여러 통계 자료들에서도 Apache보다 Nginx의 점유율이 더 높게 나타나는 경향이 있어왔다. 출처: [https://w3techs.com/technologies/cross/web_server/ranking](https://w3techs.com/technologies/cross/web_server/ranking)

Apache 웹 서버가 처음 나온 1995년 이래로 시간이 지날수록 인터넷의 보급과 스마트폰, 태블릿 등의 모바일 기기의 등장으로 웹 사이트에 접속하는 사용자 수가 늘어나기 시작했다. 이로 인해 웹 서버는 더더욱 많은 동시 접속자의 요청을 처리할 수 있는 성능을 요구받게 된다[^2]. 1999년에는 소프트웨어 엔지니어인 Dan Kegal에 의해 “이제 웹 서버는 만 명(10K)의 동시 접속자들과의 연결을 유지하고 그 요청을 처리할 수 있어야 한다”는 C10K[^3] 문제가 제시되기도 하였다. 지금은 유명한 사이트들의 평균 동시 접속자 수가 이를 훌쩍 뛰어넘었겠지만 그 때 당시에는 만 명도 큰 숫자였다고 한다. 

<div class="single-image">
  <img width="80%" src="/images/2026-12-27/web-server-introduction-of-nginx/2.png" alt="image">
  <p>그림 1-1. 멀티 프로세싱 / 멀티 스레딩 방식으로 네트워크 연결 및 요청 처리하는 구조.</p>
</div>

예전 Apache 웹 서버를 비롯한 기존의 여러 웹 서버들은 접속자가 한 명씩 늘어날 때마다 별도의 프로세스 또는 스레드를 생성하여 접속자의 요청을 처리하는 멀티 프로세스, 멀티 스레딩 방식을 사용하였다. 즉, 하나의 connection을 하나의 프로세스 또는 스레드가 맡아 처리하는 구조였다. 이러한 방식은 동시 접속자를 처리하는 방법 중 떠올리기 쉬운 방법이기도 하고, 이를 구현하는 개발자 입장에서도 비교적 편리한 방식이지만 앞서 언급한 C10K 문제처럼 동시 접속자 수가 늘어남에 따라 그 한계를 보였다. 구체적으로는 다음과 같은 문제점들이 발생했다. 

- 프로세스, 스레드가 서버의 메모리 용량을 너무 크게 잡아먹는다. 프로세스보다 가벼운 스레드라 할지라도 stack 영역 확보를 위해서라도 메모리 용량을 요구하는데, 스레드 하나당 차지하는 메모리 용량이 1MB라 하더라도 동시 접속자 수가 만 명이 되면 10GB 정도의 RAM 용량이 필요하게 된다. 이는 C10K 이슈가 처음 제기되었던 그때 당시나, 지금은 훨씬 더 많은 동시 접속자 수가 당연해진 지금이나 용도에 비해 너무 큰 용량이다. 메모리 용량을 벗어날 정도로 너무 많은 동시 요청이 들어오면 “Out of Memory(OOM)”으로 인해 서버가 다운될 수 있고, 그렇지 않더라도 더 많은 동시 네트워크 요청을 수용할 수 없게 된다는 뜻이 된다.
    - 아파치 웹 서버의 경우, 여러 기능들을 제공하다보니 그 자체로 프로그램이 점점 무거워져 더더욱 더 높은 동시성을 처리하기 힘들어졌다.
- 하나의 CPU는 여러 개의 프로세스 또는 스레드들의 작업을 처리하기 위해 매우 빠르게 여러 프로세스/스레드들을 번갈아가며 처리해야하는데, 이 과정에서 발생하는 context switching의 비용이 크다. 즉, 여러 프로세스, 스레드들을 처리하는 속도가 느려진다.
- 프로세스(또는 스레드)의 수가 너무 많으면 한정된 메모리 위에 모든 프로세스를 올려놓기는 힘들다. 이 때, CPU가 필요로 하는 프로세스가 메모리에 적재되지 않은 경우, 디스크로부터 이를 가져와 메모리에 적재부터 해야하는데, 이 과정에서도 시간이 걸린다. 이러한 현상이 반복되는 것을 스레싱(thrashing)이라 하는데, 이 스레싱이 발생하면 그만큼 처리 속도도 느려질 수밖에 없다.
- 이 외에도 프로세스/스레드 생성 자체에도 시간이 든다. 새 프로세스, 스레드를 생성할 때마다 heap, stack 등의 메모리 영역들을 할당해야하고, 각자 실행 환경도 마련해야해서 이 과정에서 시간이 든다.

이러한 높은 동시성 문제를 해결한 것은 Nginx였다. Nginx는 애초에 앞서 설명한 전통적인 멀티 프로세스/스레드 방식과는 전혀 다른 구조를 택하여 이 문제를 해결하였다. 

# Nginx 아키텍처를 이해하기 위한 배경 지식들

높은 동시성을 처리할 수 있는 Nginx의 동작 원리를 알기 위해선 운영체제와 네트워크 이 두 분야에 대한 지식이 동시에 필요해 단번에 이해하기 쉽지 않다. 더군다나 필자가 참고했던 자료들에서도 Nginx 웹 서버의 동작 원리에 대해 설명할 때 이러한 배경 지식에 대한 언급이 생각보다 적거나 간략화되어 있어 필자 개인적으로도 큰 숲을 지도로 그리기가 쉽지 않았다. 따라서 이번 챕터에서는 Nginx 웹 서버가 높은 동시성을 처리할 수 있게 한 그 아키텍처를 파헤치기에 앞서 이를 제대로 이해하기 위해 여러 관련 배경 지식들을 먼저 정리해보고자 한다. 

## 네트워크 소켓과 리눅스

Socket이란 영단어의 의미는 콘센트 또는 이를 꽂기 위한 구멍을 의미한다. Network socket(internet socket이라고도 부르며, 간단히 socket이라고도 부른다)은 서버-클라이언트와 같이 둘 이상의 컴퓨터들끼리 네트워크 상에서 데이터를 주고받는 통신을 위한 인터페이스(API)이다. 일종의 데이터 통신 창구(endpoint)라 봐도 되겠다. 

네트워크 소켓은 네트워크 프로토콜[^4](TCP, UDP 등 전송 계층(transport layer)[^5]에 속한 프로토콜, 또는 IP 프로토콜), IP 주소(IP address), 포트(port)로 구성된다. 

소켓은 컴퓨터 내 애플리케이션의 프로세스가 동작하는 동안 존재하며, 프로세스가 사라지면 그에 따른 소켓도 사라진다. 

서버 - 클라이언트 간 네트워크 통신 상에서의 소켓의 생명주기를 살펴보면 다음과 같다. 참고로 다음에 나오는 모든 함수, 즉 API들은 system call이다. 

<div class="single-image">
  <img width="40%" src="/images/2026-12-27/web-server-introduction-of-nginx/3.png" alt="image">
  <p markdown="1">참고 사진 2-1. 서버 - 클라이언트 구조에서의 네트워크 통신 시 소켓 API를 중심으로 살펴본 흐름도. 출처: [https://www.ibm.com/docs/en/i/7.4.0?topic=programming-how-sockets-work](https://www.ibm.com/docs/en/i/7.4.0?topic=programming-how-sockets-work)</p>
</div>

1. `socket()` API를 호출하여 네트워크 통신을 위한 소켓 객체를 생성한다. 해당 API 호출 시 socket descriptor라고 하는 소켓을 구분하는 참조 번호가 반환된다. 이 번호를 통해 이후에도 해당 소켓을 애플리케이션에서 참조할 수 있게 된다. 
2. 서버 측에서는 `bind()` API를 이용하여 앞서 생성한 소켓에 IP 주소 및 port 번호를 부여해야한다. 그래야 클라이언트 입장에서 서버 주소를 알고 요청을 하거나 응답을 받을 수 있기 때문이다. 
3. 서버 측에서 `listen()` API를 호출하여 클라이언트로부터 들어올 네트워크 연결 요청을 받을 준비를 한다. 이 상태에 놓인 소켓은 클라이언트로부터 네트워크 연결 요청을 받을 때까지 대기한다. 
4. 클라이언트 측에서는 서버와의 연결을 위해 `connect()` API를 호출한다. 이를 통해 클라이언트는 서버에 네트워크 연결 요청을 보내게 된다. 
5. `connect()` 를 통해 클라이언트로부터 네트워크 연결 요청을 받은 서버에서는 `accept()` API를 호출하여 해당 요청을 받아들이고 클라이언트 - 서버 간의 네트워크 연결을 수립한다. 
6. 이 이후로는 클라이언트 - 서버 간 데이터 전송을 위한 API들을 사용할 수 있게 된다. I/O 작업에 등장하는 `read()`, `write()` [^6], 그리고 소켓 한정으로 존재하는 데이터 송수신을 위한 `send()` , `recv()` [^7]API를 호출함으로써 클라이언트 - 서버 간의 데이터 송수신이 가능해진다. 
7. 통신을 종료할 때가 되면, 클라이언트와 서버 모두 각자 자신의 소켓들을 `close()` API를 통해 닫음으로써 소켓이 점유하고 있던 컴퓨팅 자원을 반납한다. 이로써 두 컴퓨터 간의 네트워크 통신이 종료된다. 

리눅스를 포함하는 UNIX 기반 OS에서는 모든 것을 파일로 다루며, 소켓도 예외는 아니다. 소켓을 구분하기 위해 고유한 번호를 부여하는 socket descriptor를 UNIX 계열 OS에서는 file descriptor(보통 줄여서 FD로 표현한다)로 다룬다. file descriptor는 파일을 고유하게 구분하고 참조하기 위해 파일에 부여되는 음수가 아닌 정수 값을 가지는 참조값이다. 이 file descriptor를 통해 리눅스 운영체제가 파일들을 관리한다. 즉, 리눅스 운영체제에서는 소켓도 파일처럼 다루며, 임의의 정수값인 file descriptor를 이용하여 소켓을 구분, 참조한다. 

위에서 서술된 내용들을 보면 알겠지만, 소켓을 이용한 데이터 송수신도 I/O 작업 중의 하나다. 네트워크 통신에 참여하는 하나의 컴퓨터 입장에서 보면 외부에서 데이터가 들어오기도(read) 하고, 반대로 외부의 다른 컴퓨터로 데이터를 송신(write)하기도 때문이다. 

### 네트워크 소켓에 데이터가 들어온 후 애플리케이션에 전달되기까지

클라이언트가 서버에 HTTP request를 보내는 등의 이유로 서버 컴퓨터 입장에서 네트워크를 통해 외부로부터 데이터를 수신받는 상황을 떠올려보자. 네트워크 소켓은 운영체제의 커널이 관리하는 영역이며, 운영체제의 특성상 kernel space와 user space로 나뉘어져 있다. 이로 인해 단순히 소켓에 데이터가 들어왔다고 해서 애플리케이션이 바로 이 데이터를 가져다 쓸 수 있는 것도, 네트워크 I/O 작업이 완료된 것이 아니다. 

소켓으로 들어온 데이터는 커널 공간 내부의 buffer라는 공간에 임시로 저장된다. 그러다가 user space에 있던 애플리케이션이 `read()` 등의 시스템 콜을 호출하여 데이터 전송을 요청하면 커널 버퍼에 있던 데이터가 사용자 공간의 버퍼로 이동된다. 여기까지 진행되어야 네트워크 I/O 작업이 완료된 것이고, 그제서야 애플리케이션은 이 데이터를 가져와 이를 기반으로 하는 작업을 진행할 수 있게 되는 것이다. 

<div class="single-image">
  <img width="80%" src="/images/2026-12-27/web-server-introduction-of-nginx/4.png" alt="image">
  <p markdown="1">그림 2-1. 네트워크를 통해 데이터가 서버 컴퓨터에 들어올 때의 데이터의 흐름 과정. </p>
</div>

## Sync/Async와 Blocking/Non-blocking 구분

간혹 헷갈려서 “민주주의와 공산주의 비교”와 같은 표현이 쓰이곤 하는데, 엄연히 말하면 저 두 개념은 서로 비교 자체가 성립 불가능한 다른 개념들이다. 경제 체제에 대해 논할 때에는 자본주의와 공산주의를 비교하는 것이 맞고, 정치 체제에 대해 논할 때는 민주주의와 권위주의(또는 독재)끼리 비교하는 것이 맞을 것이다. 

이처럼 동기/비동기와 blocking/non-blocking이란 두 개념도 사실 엄연히 다르다. 

동기/비동기(synchronous/asynchronous)는 여러 작업들이 있을 때 이 작업들의 순서가 보장되느냐를 기준으로 한다. 만약 작업들이 순서대로 처리된다면 이는 동기이고, 그렇지 않고 병렬적으로, 각자 독립적으로 실행되면 이는 비동기이다. 

한 편, blocking/non-blocking을 가르는 기준은 실행 흐름, 즉 스레드가 작업의 실행 결과를 받을 때까지 대기하느냐 아니냐로 가른다. 만약 스레드가 작업 결과를 기다린다면 이는 blocking이고[^8], 그렇지 않고 작업 결과를 기다리지 않는다면 non-blocking이다. 당연한 이야기겠지만 작업을 기다리는 동안에는 그 어떤 다른 작업도 진행할 수 없게 된다. Non-blocking의 경우, 작업 결과를 반환할 함수를 호출할 때 아직 작업 처리가 완료되지 않은 상태라면 이를 알리는 값을 즉시 반환하도록 함으로써 실행 흐름이 대기 상태에 놓이지 않도록 하는 방식이다. 따라서 스레드는 바로 다음 작업을 진행할 수 있는 구조이다. Blocking의 경우라면 해당 함수는 작업 결과가 나올 때까지 아무런 값도 반환하지 않고, 스레드는 계속 대기 상태에 놓이는 것과 대조되는 부분이다. 

동기/비동기 및 blocking/non-blocking에 대한 구분은 이쯤으로 간략히 정리하고, 이 두 개념이 서로 만날 때, 즉 sync/blocking, sync/non-blocking 등의 조합에서는 구체적으로 어떻게 작업이 처리되는 것인지에 대해서는 뒤에서 I/O 작업과 연결지어 자세히 설명하도록 하겠다. 

# Nginx가 높은 동시성을 가질 수 있는 이유 - Nginx의 아키텍처

예전 아파치를 비롯한 기존의 웹 서버들은[^9] 동시성 처리를 위해 멀티 프로세스/멀티 스레딩 방식을 택했다고 하였다. 그리고 이러한 방식은 동시 접속자 수가 더 많아질수록 메모리 용량 부족 등 웹 서버의 성능을 낮추는 문제점을 안고 있다고 하였다. Nginx는 이와는 전혀 다른 구조를 가진다. 그 구조는 복잡하지만 대신 더 높은 성능과 동시성 처리, 더 낮은 메모리 사용 등의 이점을 얻을 수 있었다. 

Nginx에서는 기본적으로 하나의 master process와 여러 개의 worker process들로 구성된다. 이 둘의 역할은 각각 다음과 같다.

- master process
    - Nginx 설정 파일을 읽고 검증한다.
    - 소켓 생성, binding, 닫기 등의 작업을 수행한다. 즉, 소켓의 생명주기에 관여한다.
    - 설정 파일에 명시된 worker process의 수를 관리하고, worker process를 시작 또는 종료시킨다. 즉, worker process의 생명주기에도 관여한다.
- worker process
    - master process가 하는 일을 제외한 나머지 거의 모든 일을 한다고 보면 된다.
    - 클라이언트로부터 connection 요청을 받아 수립, 요청 및 응답 데이터를 송수신한다.
    - reverse proxying, 필터링 등의 여러 기능들을 수행한다.

<div class="single-image">
  <img width="70%" src="/images/2026-12-27/web-server-introduction-of-nginx/5.png" alt="image">
  <p markdown="1">그림 3-1. Nginx의 process 구조. 하나의 master process로부터 필요한 만큼의 worker process들을 생성, 관리하며, 이 worker process들이 여러 네트워크 요청들을 동시에 처리할 수 있다.</p>
</div>

사실상 master process는 worker process를 관리하는 역할이 주라고 보면 되겠고, 실질적인 클라이언트로부터의 요청 및 응답 처리는 worker process가 한다고 보면 되겠다. 따라서 Nginx 서버를 모니터링하고자 한다면 worker process에 대해 수행하면 된다. 

참고로, master process는 root 사용자 권한으로 실행되며, worker를 비롯한 나머지 프로세스[^10]들은 권한 없는 사용자(unprivileged user)로서 실행된다. 

Nginx의 모든 프로세스들은 모두 단일 스레드(single-threaded)만을 가지며, 이 단일 스레드만으로 여러 HTTP 요청을 처리한다. 기존에 하나의 프로세스/스레드 당 하나의 connection을 담당하여 요청 처리하는 것과 대조되는 부분이다. 즉, Nginx에서는 동시 요청이 많아진다 하더라도 그만큼 프로세스 또는 스레드를 늘리지 않는다. 그렇기에 기존의 멀티 프로세스, 멀티 스레딩 방식에 비해 메모리 용량을 덜 차지하고, context swiching 발생 빈도도 적어서 상대적으로 성능이 더 좋을 수밖에 없다. 참고로 이러한 context switching으로 인한 성능 저하를 방지하기 위해 Nginx에서는 해당 웹 서버가 동작될 컴퓨터의 CPU 코어 개수만큼만 worker 프로세스를 생성하는 걸 권고하고 있다. 

그렇다면 어떻게 단일 스레드에서 여러 커넥션들을 처리할 수 있는 걸까? 우선 먼저 알아야할 것은, master process는 처음 Nginx 서버가 구동될 때 여러 개의 listen socket들을 미리 생성하여 worker process들에게 제공한다는 점이다. 즉, 하나의 worker process는 여러 개의 socket들을 제공받기에 한 번에 여러 네트워크 요청들을 받아들일 수 있는 것이다. 

여기에 더해, Nginx에서는 이벤트 기반 프로그래밍(Event Driven Programming, EDP)과 I/O multiplexing이란 두 패러다임을 이용하여 높은 동시성 처리를 가능하게 하였다. 

## Event

컴퓨터, 소프트웨어 분야에서의 이벤트(event)라는 것은, 시스템에서 모니터링하고자 하는(달리 말하자면, 관심 대상인) 어떤 사건의 발생 내지 상태의 변화(change in state)를 의미한다. 예를 들어 온라인 주문 서비스가 있다고 가정해보자. 여기서 판매처가 판매하고자 창고에 쌓아둔 물품은 여러 상태를 가질 수 있다. 만약 고객이 해당 물품을 주문했다면 “주문” 상태, 판매처에서 고객이 결제했음을 확인하고 발송했으면 “발송” 상태, 고객이 물품을 받으면 “판매 완료” 상태, 물품을 받은 고객이 반품, 교환 처리를 원할 경우 “반품, 교환” 상태로 표시할 수 있다. 이렇게 동일한 물품이라도 그 상태가 변경될 때마다 이벤트가 발생하는 것이다. 

위 예에서는 주로 비즈니스적 관점에서 이벤트를 설명했는데, 사실 GUI 프로그램에서 사용자가 마우스 클릭을 했다든가, 키보드를 입력했다든가 하는 기술적인 수준에서의 사건들도 이벤트로 정의할 수 있다[^11]. 

상태 변화라는 것은 시스템 내에서 무수히 많은 종류와 함께 발생하므로 이 모든 걸 event로 정의하고 처리하는 건 무리일 것이다. 그래서 시스템에서 주로 감시하고자 하는 것, 다른 구성 요소들도 알아야할 정도의 중요한 변화만을 event로 정의한다. Nginx 웹 서버의 경우, 네트워크를 통해 들어오는 네트워크 연결(connection) 요청, 데이터 송수신, 연결 종료 등을 이벤트로 다룬다. 

이벤트 기반 프로그래밍(Event Driven Programming, EDP)은 프로그램의 실행 흐름이 이벤트에 의해 결정되도록 소프트웨어를 설계하는 프로그래밍 방식이다[^12]. 

이러한 이벤트 기반 구조에는 주로 다음과 같은 구성 요소들이 있다.  

- Event source: 이벤트의 원천이 되는 것들. 버튼 클릭, 데이터가 들어왔거나 송출함 등이 그 예가 되겠다.
- Event listener: 이벤트를 감시하고, 감지된 이벤트를 적절한 핸들러에 위임시키는 역할.
- Event handler: event listener에 의해 특정 종류의 이벤트를 받으면 이를 처리하는 역할. 함수, 메서드 형태로 작성된다.
- Event loop: 새 이벤트가 들어왔는지를 지속적으로 감시한다. `while` 루프에서 특정 조건을 만족시키지 않는 이상 계속 무한 루프를 돌며 이벤트를 감시하는 구조이다.

<div class="single-image">
  <img width="70%" src="/images/2026-12-27/web-server-introduction-of-nginx/6.png" alt="image">
  <p markdown="1">그림 4-1. 이벤트 루프 구조와 이벤트가 처리되는 과정을 간략하게 그린 그림. 이벤트 루프는 이벤트 발생 여부를 계속 감시하며, 감시된 이벤트를 발견하면 이 이벤트를 처리할 적절한 이벤트 핸들러에 위임시킨다.</p>
</div>

EDP가 적용된 애플리케이션에서는 이벤트 루프가 EDP의 뼈대를 이룬다. 이 루프 안에서 event listener는 끊임없이 새 이벤트가 들어왔는지를 감시한다. 새 이벤트가 감지되었다면 이를 처리할 수 있는 적절한 핸들러에 위임시킨다. 그러면 해당 핸들러가 실질적으로 이벤트를 처리한다. 이러한 과정은 event loop에 의해 계속 반복되기에 이벤트에 기반한 동작이 앱 종료까지 지속될 수 있는 것이다. 이러한 이벤트 루프가 없었더라면 이벤트 감지 및 처리 작업은 앱 동작 동안 단 한 번만 실행되었을 것이고, 이는 이벤트 중심으로 프로그램 실행 흐름을 제어하는 것을 프로그램 종료까지 지속시키는 이벤트 기반 프로그래밍의 철학에 부합하지 못했을 것이다. 

이벤트 루프 입장에서는 자신이 직접 이벤트 처리를 하는 것이 아니기에 비동기적 구조를 갖출 수 있다. 예를 들어 서로 다른 성격의 이벤트 A, B가 순차적으로 발생했다면, 이벤트 루프는 이를 각각 이벤트 핸들러 A, B에 위임시킨다. 각 핸들러들은 각자 비동기적으로 동작하기에 서로의 작업이 완료되기를 기다리지 않고 각자의 작업을 진행시킬 수 있다. 만약 이벤트 루프가 직접 이벤트를 처리하는 구조였다면 혼자서 A, B를 순차적으로 처리해야해서 비동기적인 특성을 가질 수 없었을 것이다. 

참고로 이벤트는 그저 발생하는 것이지 그 자체로는 움직이는 동적인 대상이 아니다. 이벤트를 기다리는 대상에게 이벤트가 발생했음을 알리는 행위 자체는 이벤트라 부르지 않고 이벤트 알림(event notification)이라고 구분짓는다. 즉, 이벤트라는 것은 “어떤 사건이 발생한 것” 또는 “상태 변화를 기록”하는 것에만 초점이 맞춰져 있는 개념이고, 이러한 이벤트가 특정 대상에게 전달하는 것은 “알림” 또는 “통지”라고 구분한다. 다만 실무에서는 이벤트와 알림 이 둘을 엄격하게 구분하지 않는 경우도 있다고 한다. 

Nginx의 경우 앞서 언급했던 것처럼 네트워크 연결 요청 및 수립, 서버 - 클라이언트 간의 데이터 송수신 등과 같이 네트워크 I/O 작업과 관련된 일들을 이벤트로 다룬다. Worker process 안에서 event loop가 실행되어 클라이언트로부터 HTTP 연결 및 데이터 요청이 오는지를 감시한다. 정확히는 worker process가 감시하는 socket으로부터 데이터가 들어왔는지를 이벤트로 삼아 감시하는 것이다. 

이에 대해 조금 더 자세히 살펴보자면 다음과 같다.

1. Worker process 내 단일 스레드 내에서 event loop가 동작하여 worker process가 감시하는 네트워크 소켓으로부터 데이터가 들어오는지를 감시한다. 즉, 네트워크 소켓에 데이터가 들어오는 것이 이벤트인 것이다. 
2. Listen socket으로부터 클라이언트의 네트워크 연결 요청이 들어온 경우, 이를 수락하여 연결을 수립한다. 이로부터 connection socket이 생성된다. 이 connection socket을 통해 본격적으로 서버와 클라이언트가 HTTP request & response를 주고 받을 수 있게 된다. 
3. 이 connection socket으로부터 HTTP request가 들어오면 Nginx가 이를 읽고 이를 처리할 적절한 핸들러에 위임시킨다. 정적 파일을 요청하는 것이라면 Nginx가 설치된 물리적 컴퓨터의 디스크로부터 해당 파일을 불러오는 disk I/O 작업이 진행될 것이다. 만약 동적 요청이라면 이를 백엔드 서버에 위임시킨다. 
    1. 이 때 socket 자체를 non-blocking으로 설계하면 이러한 I/O 작업의 완료를 Nginx는 기다리지 않고 바로 다음에 들어오는 이벤트를 처리할 수 있게 된다. 즉, A 소켓에 들어온 데이터에 대한 I/O 작업 완료를 기다리느라 B 소켓에 들어온 요청을 처리할 수 없는 불상사가 발생하지 않는 것이다. 

만약 blocking I/O 구조였다면 어떻게 되었을까? 앞서 언급했듯 하나의 worker process에는 여러 개의 네트워크 소켓이 주어진다고 하였다. 여기서 여러 소켓들로부터 데이터가 들어온다 하더라도 worker는 이들을 한 번에 하나씩만 해결할 수밖에 없을 것이다. Worker가 어떤 소켓으로부터 데이터가 들어와 이를 처리하여 응답을 보내고, 여기서 또 클라이언트로부터의 데이터 송신을 기다리는 구조라면 그 동안 다른 소켓으로 들어온 다른 클라이언트의 요청을 처리할 수 없게 된다. 참고로 I/O 작업은 CPU를 거의 사용하지 않기 때문에 I/O 작업 하나 기다리기 위해 CPU가 다른 곳에 쓰이지 못하도록 하는 것은 굉장한 CPU 낭비라 볼 수 있다. 

이러한 설계 구조 덕분에 Nginx는 하나의 네트워크 커넥션 당 프로세스 또는 스레드를 생성하는 방식을 사용하지 않더라도 여러 네트워크 요청들을 더 빠르게 처리할 수 있는 것이다. 

다만 이러한 구조에서도 Nginx 서버의 성능이 떨어질 수 있는 가능성이 있는데, 다음과 같다.

- Nginx가 설치된 물리적 컴퓨터의 disk I/O 성능 자체가 떨어지는 경우.
    - 즉, 클라이언트가 요청한 정적 컨텐츠를 가져오는 것 자체가 느린 경우.
- CPU 연산을 과하게 요구하는 작업일 경우.
    - 예를 들어, 클라이언트 - 서버 간의 통신을 위해 전달되는 데이터는 보안을 위해 암호화되어야 하는데, 이를 Nginx 서버 측이 맡게 될 경우, 이러한 암호화(또는 무사히 도착한 데이터의 복호화) 과정에서도 CPU 연산을 요구하기에 최악의 경우 오랜 기간동안 CPU가 이 암호화 작업에만 묶여 blocking 될 수도 있다.

이러한 문제의 경우, 아예 별도의 스레드 풀을 마련하여 이러한 작업들을 해당 스레드 풀로 위임시키는 방식으로 해결한다고 한다. 

## I/O multiplexing

I/O multiplexing이란 말을 그대로 직역해보자면 “입출력 다중화”이다. 좀 더 자세히 말하자면 I/O multiplexing은 하나의 프로세스 또는 스레드가 여러 입출력 작업들을 동시에 감시, 처리할 수 있도록 하는 기술이다. 이러한 기술 덕분에 기존의 멀티 프로세스, 멀티 스레딩 방식에서 벗어나 좀 더 효율적으로 동시성을 처리할 수 있게 된 것이다. Nginx 웹 서버의 관점에서 보면, 하나의 스레드가 여러 네트워크 소켓들에 데이터 입출력이란 이벤트가 발생했는지를 감시할 수 있는 기술인 것이다. 

네트워크 소켓에 데이터가 들어와 읽을 수 있는 상태인지를 감시하는 주체는 프로세스가 아닌 운영체제의 커널이 담당하는 부분이다. 네트워크 I/O도 단일 컴퓨터 내에서 벌어지는 파일 저장 및 불러오기 작업처럼 커널이 담당하는 영역이기 때문이다. 따라서 네트워크 I/O에서도 운영체제에서 user mode와 kernel mode를 왔다갔다하는 일이 빈번할 수밖에 없다. 

Worker process는 소켓에 있는 데이터를 가져와 읽기 위해 `read()` 라는 system call을 호출한다[^13]. 이후로는 kernel mode로 넘어간다. 여기서 소켓에 읽을 데이터가 있다면 이를 user space로 이동시키고 user mode로 전환된다. 이런 식으로 데이터를 받은 worker process가 이후 이 데이터를 처리하게 된다. 

여기서 만약 소켓에 읽을 데이터가 없을 때가 관건이다. 설계 방식에 따라 프로세스가 소켓에 데이터에 들어오기만을 계속 기다리게 할 수도 있고, 또는 읽을 데이터가 없다는 의미의 값을 바로 반환시켜 제어권을 다시 user space, 즉 프로세스로 넘기도록 할 수도 있다. 전자의 경우 운영체제는 데이터가 들어올 때까지 계속 kernel mode에 있게 되어 프로세스는 그 동안 다른 작업을 할 수 없게 되고, 후자의 경우 바로 user mode로 돌아오기에 프로세스는 다른 일을 할 수 있게 된다. 여기서 blocking/non-blocking의 개념이 이미 들어갔음을 볼 수 있다[^14]. 

여기서 네트워크 소켓에 데이터가 들어올 때까지 기다릴 것인지, 그리고 하나의 소켓에 들어온 데이터를 처리한 다음에야 다음 소켓을 처리할 수 있는 구조인지에 따라 sync/async와 blocking/non-blocking I/O 개념이 섞이게 된다. 

<div class="single-image">
  <img width="70%" src="/images/2026-12-27/web-server-introduction-of-nginx/7.png" alt="image">
  <p markdown="1">참고 사진 3-1. IBM에서 분류한 동기/비동기 및 blocking/non-blocking 기준에 따른 I/O model. 출처: [https://developer.ibm.com/articles/l-async/](https://developer.ibm.com/articles/l-async/)</p>
</div>

다음의 I/O 모델 구분은 IBM([이 아티클](https://developer.ibm.com/articles/l-async/)을 참조) 관점을 기준으로 하였다. 

**1**. Sync/blocking I/O 모델

<div class="single-image">
  <img width="70%" src="/images/2026-12-27/web-server-introduction-of-nginx/8.png" alt="image">
  <p markdown="1">참고 사진 3-2. Synchronous blocking model에서의 app(user space), kernel 간 데이터 통신 흐름도. 출처: [https://developer.ibm.com/articles/l-async/](https://developer.ibm.com/articles/l-async/)</p>
</div>

기본이 되는 I/O 모델이다. 우선 user mode 상태에서 프로세스는 `read()` 라는 시스템 콜을 호출하여 소켓으로부터 데이터를 가져오려고 시도한다. 이 때 kernel mode로 변경되어 OS kernel이 실질적으로 이 작업을 수행한다. 그런데 소켓이 blocking 상태라면, `read()` 함수는 소켓에 읽을 데이터가 들어올 때까지는 아무런 값도 반환하지 않는다. 그래서 소켓에 읽을 데이터가 올 때까지는 계속 kernel mode로 유지되어 있어 그 동안 프로세스는 아무런 작업도 하지 못하게 된다. 

이 모델에서는 synchrounous하므로 여러 소켓들의 요청, 즉 여러 I/O 요청들을 동시에 처리하고자 한다면 멀티 프로세스 또는 멀티 스레딩 방식을 사용해야 한다. 이러한 방식은 이전에 살펴보았듯 성능적인 문제점을 안고 있어 비효율적이다. 게다가 blocking 방식이라 non-blocking 방식보다 더 오래 kernel의 응답만 기다리게 되어 높은 동시성 처리를 요구하는 상황에서는 굉장히 비효율적인 모델이라 할 수 있겠다. 

**2**. Sync/non-blocking I/O 모델

<div class="single-image">
  <img width="70%" src="/images/2026-12-27/web-server-introduction-of-nginx/9.png" alt="image">
  <p markdown="1">참고 사진 3-3. Synchoronous non-blocking 모델에서의 app-kernel 간 데이터 통신 흐름도. 출처: [https://developer.ibm.com/articles/l-async/](https://developer.ibm.com/articles/l-async/)</p>
</div>

이번에는 소켓을 non-blocking으로 설정했을 때의 I/O 모델이다. 이 경우 아까와 같이 프로세스에서 `read()` 와 같은 시스템 콜 호출 시 kernel mode로 넘어가는데, 만약 소켓에 아직 읽을 데이터가 없다면 이를 알리는 별도의 값을 반환하거나 일부러 에러를 내도록 하는 방식이다. 소켓에 읽을 데이터가 있건 없건 바로 그 결과를 반환하여 프로세스가 다시 제어권을 가지도록 하는 방식이므로, 프로세스의 입장에서는 I/O 작업을 무한정 기다릴 필요가 없게 된다. 

다만 이 모델에서도 몇 가지 문제점이 존재한다.

- 소켓에 데이터가 언제 들어오는지 확인하기 위한 시스템 콜 빈도를 정하기 어렵다. 이렇게 시스템 콜을 통해 소켓에 데이터가 들어왔는지 중간에 확인하는 것을 polling이라고 하는데, 이 polling을 너무 자주 하면 user mode와 kernel mode를 자주 왔다갔다하기에 I/O 작업이 지연될 수 있다. 참고로 이렇게 시스템 콜 결과를 자주 확인하는 것을 busy-wait라고 부른다. 즉, “너무 바쁘게 기다린다”라는 것이다. 그렇다고 너무 빈도를 적게 호출하도록 하면 읽을 데이터가 준비되었음에도 뒤늦게 확인하게 되어 결과적으로는 I/O 작업을 늦게 처리하게 되는 셈이다.
- Blocking 여부와 상관없이 이 모델은 여전히 synchronous하므로 둘 이상의 네트워크 요청 작업을 순차적으로 처리할 수밖에 없다. 따라서 이 모델에서는 동시성을 확보하기 위해선 여전히 멀티 프로세스 또는 멀티 스레딩 방식을 사용해야 한다.

**3**. I/O multiplexing

<div class="single-image">
  <img width="70%" src="/images/2026-12-27/web-server-introduction-of-nginx/10.png" alt="image">
  <p markdown="1">참고 사진 3-4. Asynchoronous blocking 모델에서의 app-kernel 간 데이터 통신 흐름도. 출처: [https://developer.ibm.com/articles/l-async/](https://developer.ibm.com/articles/l-async/)</p>
</div>

사실 I/O multiplexing은 sync인지 async인지, blocking인지조차도 관점에 따라 달라 sync/async 및 blocking/non-blocking이라는 두 기준으로 명확하게 설명하기에는 어느 정도 논쟁이 있는 모델이다. 그래서 어떻게 보면 이 모델은 아예 “I/O multiplexing” 그 자체로 받아들이는 게 나을지도 모른다. 어찌되었건 이에 대해 IBM 관점과, Richard Stevens 저자의 “Unix Network Programming Volume 1”[^15]라는 책에서 설명하는 관점이 존재한다. 여기서는 IBM 관점을 중심으로 살펴보도록 하겠다. 

IBM의 관점에서 보면 I/O multiplexing을 asynchronous - blocking I/O 모델로 분류할 수 있다. 

우선 이 I/O multiplexing 모델의 작동 원리는 다음과 같다. 프로세스에서는 소켓 데이터를 읽어오는 `read()` 와 같은 데이터 입출력 함수를 처음부터 바로 호출하지 않는다. 대신 `select()` , `epoll()` 과 같이 I/O multiplexing을 구현한 시스템 콜을 호출한다. 이 함수들은 여러 소켓들에 데이터가 들어오는지를 동시에 감시하고, 데이터가 들어왔다면 “소켓에 읽을 데이터가 준비되었다”라는 결과를 프로세스에게 전달한다[^16]. 이를 통해 프로세스에서는 `read()` 와 같은 함수를 직접 호출하여 소켓에 있는 데이터를 프로세스가 상주하고 있는 user space로 받아온다. 

즉, 이전 I/O 모델들과의 큰 차이점은, 프로세스가 `read()` 를 호출하여 소켓에 데이터가 준비되었는지 여부를 직접 묻지 않고, 대신 커널에 “소켓에 데이터가 들어오면 알려줘”라고 위임시킨다는 것이다. 그것도 여러 소켓들을 동시에 감시하도록 말이다. 

이러한 여러 소켓을 감시하고 프로세스에게 이벤트 발생(즉, 소켓에 데이터가 들어옴)을 통지하는 I/O multiplexing을 구현하는 함수들은 운영체제마다 다르며, 하나의 운영체제 안에서도 시간이 지나며 기술이 발전함에 따라 여러 개의 함수들이 등장한다. Windows 운영체제에서는 `IOCP` 가 있고, 리눅스에서는 `select`, `poll` , `epoll` 등이, FreeBSD, macOS 등의 운영체제에서는 `kqueue` 등의 함수가 존재한다. 

이 모델에서는 사실 `read()` 와 같이 직접 데이터를 읽어오거나 출력하는 함수를 호출하는 것 자체는 non-blocking 방식으로 동작한다. 즉, 소켓에 읽을 데이터가 없다고 해서 프로세스가 이를 기다리지 않는다는 것이다. 다만 이 모델이 blocking I/O로 분류되는 이유는, 여러 소켓들을 감시하는 `select()`, `epoll()` 과 같은 multiplexing 구현 함수들이 blocking 방식으로 동작하기 때문이다. 즉, 커널이 감시하는 소켓들 중 하나라도 데이터가 들어오지 않는다면 데이터가 들어오길 계속 기다리기 때문에 그 동안 프로세스는 아무것도 할 수 없기 때문이다. 그럼에도 불구, 둘 이상의 소켓들을 동시에 감시, 관리할 수 있다는 측면에서는 asynchronous로 분류할 수 있으며, 이러한 특성 덕분에 결국 여러 클라이언트들이 원활하게 서버와 통신할 수 있게 된다는 점에는 변함없다. 기존에 하나의 프로세스/스레드가 단 하나의 네트워크 연결만 다룰 수 있던 것에 비하면 큰 발전이라 할 수 있다. 

**4**. Async/non-blocking I/O 모델 (AIO)

<div class="single-image">
  <img width="70%" src="/images/2026-12-27/web-server-introduction-of-nginx/11.png" alt="image">
  <p markdown="1">참고 사진 3-5. Asynchoronous non-blocking 모델에서의 app-kernel 간 데이터 통신 흐름도. 출처: [https://developer.ibm.com/articles/l-async/](https://developer.ibm.com/articles/l-async/)</p>
</div>

Asynchronous I/O, 즉 AIO라고 불리는 이 모델에서의 동작 방법은 다음과 같다. 먼저 프로세스가 데이터 읽기 작업에 대한 I/O system call을 한다. 여기선 별도로 `aio_read()` 라는 함수를 호출한다. 이 때 보통 system call을 하자마자 읽을 데이터가 소켓에 준비되어있는 경우가 잘 없을 것이므로 해당 함수는 바로 리턴하여 프로세스에게 제어권을 바로 넘겨준다. 이를 통해 프로세스는 그 동안 다른 작업을 진행할 수 있다. 그와 동시에 커널 시스템 쪽에서는 소켓에 데이터가 들어오길 계속 기다린다. 그러다가 소켓에 읽을 데이터가 준비되면 이를 바로 커널에서 프로세스가 존재하는 user space로 복사한다. 이렇게 완료된 I/O 작업에 대해 커널 측에서는 프로세스에게 해당 I/O 작업이 완료되었다고 통지한다. 

이 과정에서 앞서 보았던 I/O multiplexing 기법과의 차이점은 I/O multiplexing 기법에서는 소켓이 읽기 준비 상태인지만 커널이 알려주고, I/O 작업은 프로세스가 별도의 API를 호출하여 직접 수행하던 readiness 기반인 것에 비해, AIO 기법에서는 프로세스가 별도로 system call을 하지 않아도 커널 시스템이 I/O 작업을 모두 자동으로 처리해주며, 이러한 I/O 작업이 완료되면 그제서야 이 사실을 프로세스에게 알리는 completion 기반이라는 점이다. 이러한 특성 덕분에, 프로세스는 처음 `aio_read()` 호출을 한 뒤에도 바로 제어권을 받기에, 다른 I/O 작업을 처리할 수 있어 효율적인 동시성을 챙길 수 있다. 

이처럼 AIO 모델에서는 multiplexing 기법에 비해 user mode와 kernel mode를 왔다갔다하는 횟수가 상대적으로 적기도 해서 동시성 및 성능적인 측면에서는 AIO가 더 뛰어나다고 볼 수 있다. 

그러나 실무에서는 AIO보다는 multiplexing 기법이 더 흔하게 사용된다고 한다. AIO가 상대적으로 더 최신에 나온 기술인데, 이는 반대로 말해 multiplexing 기법이 더 오래되어 그 동안 Nginx를 비롯한 여러 소프트웨어들이 이 기법 위에서 발전되어 왔다는 뜻이기도 하다. 즉 오랫동안 성숙해지고 안정적인 기술 채택으로 인해 multiplexing 기법이 상대적으로 더 많이 쓰여왔다는 것이다. 또한 AIO는 그 구현체가 아직 불완전하거나 구현하기에 더 복잡하다는 등의 여러 문제가 있어, 즉 불안정적인 측면이 있다는 것도 하나의 이유일 것이다[^17]. 그리고 정말로 속도에 엄청 민감해야하는 상황이 아니라면 일반적인 네트워크 서버에서는 `epoll` 기반의 웹 서버만으로도 충분한 성능을 낸다고 한다. 

참고로 멀티플렉싱 기법은 주로 네트워크 I/O에 강점인 반면, AIO 기법은 네트워크뿐만 아니라 스토리지/파일 I/O 작업에서도 높은 성능을 낸다고 한다. 그래서 DB, 스토리지 I/O에서 고성능을 필요로 할 때 AIO를 도입하는 사례도 존재한다고 한다. 

### 리눅스에서의 I/O multiplexing 구현 함수들

필자가 참고한 다수의 자료에서는 아무래도 Nginx를 비롯한 대부분의 서버용 소프트웨어들이 보통 리눅스 운영체제와 함께 사용해서인지 여러 운영체제 중에서도 리눅스에 초점을 맞춰 멀티플렉싱 구현 함수들을 소개하고 있었다. 따라서 필자도 해당 운영체제에서의 멀티플렉싱 구현 함수들에 대해 간단히 소개하겠다. 

앞서 언급했듯, 리눅스에서는 모든 것을 파일로 다룬다고 하였다. 따라서 소켓도 파일로 다룬다. 이로 인해 리눅스에서는 각 소켓들을 구분하는 socket descriptor라는 표현 대신 file descriptor, 즉 fd라는 표현을 사용한다. 그래서 필자도 fd로 표현을 하도록 하겠다. 

앞서 살펴본 멀티플렉싱 기법에서는 여러 개의 소켓들을 동시에 감시한다고 하였다. 이러한 여러 소켓들의 감시를 위해 리눅스의 멀티플렉싱 구현 함수들에서는 `fd_set` 이라고 하는 fd 배열 자료구조를 내부적으로 가진다. 배열을 구성하는 하나의 요소는 그에 해당하는 소켓의 상태를 표현한다고 보면 되겠다. 그리고 각 배열의 요소들은 해당 소켓(파일)에 입력 또는 출력될 데이터가 준비된다면, 즉 데이터 변화가 있으면 1을, 없다면 0을 가진다. 

리눅스에서는 멀티플렉싱을 구현하는 여러 함수들이 있지만 여기서는 `select()`, `poll()`, `epoll()` 에 대해서만 간단히 살펴보겠다[^18]. 

`select()`  함수에서는 최대 1024개의 fd까지만 가질 수 있으며, 데이터 변화가 생긴 fd를 찾을 때 순차적으로 탐색하는 방식을 사용하므로 해당 fd를 찾는 데에 `O(n)` 의 시간복잡도를 가진다. 따라서 1024개 이상의 소켓들을 더 감시할 수 없다는 것과 다른 함수에 비해 데이터 변경이 감지된 소켓을 찾는 데에 시간이 더 걸린다는 단점이 있다. 또한 이 함수의 반환값은 단순히 데이터 변경이 일어난 fd의 개수만을 반환하기에, 실제로 어떤 fd에서 읽을 데이터가 준비되었는지는 별도로 `fd_set` 전부를 탐색해봐야한다. 

이처럼 단점이 많은 이유는 아무래도 다른 함수들에 비해 가장 오래된 함수이기 때문일 것이다. 시간이 지나고 한 사이트에 동시 접속자들이 더 폭발적으로 늘어나면서 이 함수만으로는 더 높은 동시성을 기대하는 것은 어렵게 되었겠지만, C10K 문제가 나왔을 당시에는 이 문제를 해결할 수 있는 좋은 방법이었을 것이다. 또한 이 글에서 다뤘던 멀티 프로세스/스레딩 기법의 한계를 극복하는 기본적인 해결책이기에 마냥 무시할 수만은 없다고 생각한다. 또한 지금도 여전히 오래된 시스템에서 구동시켜야하는 경우에는 이 함수를 사용하는 것이 호환성 측면에서 좋을 것이다. 

`poll()` 함수도 `select()` 함수와 거의 다를 바가 없다. 다만 차이점은 우선 최대 1024개의 fd까지만 감시 가능한 것에 비해 `poll()` 함수는 거의 무한에 가까운 개수의 fd를 감시할 수 있다는 점이다. fd에서의 이벤트를 기다리다가 하나 이상의 fd에 이벤트가 발생하면 그 즉시 `poll` 의 blocking 상태를 해제한 후, 해당 이벤트가 발생한 fd를 찾는 방식이다. 매번 최대 개수까지 순차적으로 탐색하는 `select` 에 비해 `poll` 은 실제로 데이터 변경이 감지된 fd들에 대해서만 순차 탐색을 진행하여 `select` 보단 검색 성능이 조금 더 높다고 볼 수 있다. 다만 여전히 순차 탐색법으로 탐색하기에 `O(n)` 의 시간복잡도를 가지고, 감시 가능한 fd의 수가 `select` 의 것보다 훨씬 많으므로, `select` 에 비해 압도적으로 성능이 더 낫다고 표현하긴 어렵다. 

위 두 함수들의 공통점은 실제로 어떤 fd에서 이벤트가 발생했는지 탐색하려면 해당 `fd_set` 자료구조에 대해 loop를 돌게끔 코드를 짜야해서 이를 애플리케이션, user space 수준에서 처리해야한다는 점이다. 반면 `epoll()` 함수는 이러한 fd 이벤트 감지를 운영체제의 커널 수준에서 모두 처리하여 그 결과만을 통지해주기에 개발자 입장에서는 `fd_set` 자료구조에 반복문을 돌아 어떤 fd에서 이벤트가 발생했는지를 감시하는 코드를 직접 작성할 필요가 없다. 이벤트가 발생한 fd의 개수만 반환하던 기존의 `select`, `poll` 함수와는 달리, `epoll` 에서는 아예 이벤트가 발생한 fd 목록 자체를 반환하기 때문이다. 따라서 이벤트가 발생한 fd 탐색에도 `O(1)` 의 시간복잡도만 든다는 장점이 있다. 한 편 `epoll` 에서도 거의 무한정에 가까운 fd들을 감시할 수 있다. 

## 이벤트 구조와 I/O multiplexing 종합 정리

지금까지 Nginx가 높은 동시성을 가질 수 있었던 그 원리에 대해 살펴보기 위해 각각 이벤트 기반 구조와 I/O multiplexing 기법에 대해 자세히 살펴보았었는데, 이 챕터에서는 큰 지도를 머릿속에 그리기 쉽게 하기 위해 이를 정리하도록 하겠다. 

![그림 5-1. Nginx의 작동 원리를 이벤트 구조와 I/O multiplexing을 합쳐 묘사한 그림. ](/images/2026-12-27/web-server-introduction-of-nginx/12.png)

그림 5-1. Nginx의 작동 원리를 이벤트 구조와 I/O multiplexing을 합쳐 묘사한 그림. 

Nginx에서는 하나의 master process와 여러 개의 worker process들로 구성된다. 실질적인 네트워크 처리는 worker process에서 진행된다. 이 때 I/O multiplexing 기법 덕분에 하나의 worker process에서 여러 개의 socket들을 동시에 감시, 처리할 수 있다. 따라서 네트워크 요청이 올 때마다 별도의 프로세스를 만들어 처리하지 않아도 된다. 

각각의 worker process 내에는 event loop가 상시 작동 중으로, 소켓으로부터 네트워크 요청으로 들어온 데이터가 있는지를 감시한다. `epoll()` API를 사용하는 경우 실질적으로 여러 소켓을 감시하는 주체는 운영체제의 커널이 담당하며, 이 데이터를 worker process에 넘기는 식이다. 

이벤트가 발생하고 전달되어 event loop에서 이를 감지하는 경우, 동시에 발생한 이벤트들을 다루기 위해 이벤트 큐라는 자료구조에 순차적으로 담겨지고, 이벤트 루프가 이 큐로부터 하나씩 이벤트를 꺼내 적절한 이벤트 핸들러에 위임시킨다. Listen socket으로부터의 이벤트라면 클라이언트와의 네트워크 연결을 수립하는 핸들러에 위임시키고, connection socket으로부터 들어온 이벤트라면 데이터 송수신 작업을 하는 핸들러에 위임시키는 방식이다. 이 이벤트 핸들러들은 서로 독립적으로, 즉 비동기적으로 작동하기에 동시에 여러 클라이언트들의 요청을 처리할 수 있다. 

이러한 아키텍처로 Nginx는 타 웹 서버들보다 더 높은 동시성 처리를 보여줄 수 있게 된 것이다. 

# 참고 - I/O multiplexing에 대한 분류 관점

앞서 I/O model과 multiplexing에 대해 설명할 때 모델 분류에 대해 IBM 관점과 Stevens 관점이 있다고 하였다. IBM 관점에서의 I/O model 분류는 앞서 보았듯 `sync/blocking`, `async/non-blocking` 처럼 두 기준들을 각각의 축으로 하여 구분한다. 반면 Stevens 관점에서는 I/O model을 다음과 같이 분류한다.

- blocking I/O
- non-blocking I/O
- I/O multiplexing
- signal driven I/O
- asynchronous I/O

IBM 분류와 조금 다르지만 거의 비슷해보인다. 다만 Stevens 관점에서는 I/O multiplexing을 포함한 위 네 모델을 synchronous I/O로 분류한다. IBM 관점에서 I/O multiplexing을 async로 보는 것과 대조적이다. 해당 모델을 async로 보는 관점에서는 둘 이상의 소켓들을 동시에 감시하기에 비동기적이라고 보는 것이다. 반면 이 모델을 sync로 보는 관점에서는 어찌되었건 `select()`, `epoll()` 등의 멀티플렉싱 함수들의 blocking이란 특성 때문에 데이터가 준비될 때까지 계속 kernel mode로 유지되기 때문에 그 동안 user space에 존재하는 프로세스는 이를 무한정 기다려야하고, 이로 인해 프로세스가 다른 작업을 할 수 없게 되어 사실상 여러 작업들을 순차적으로 처리할 수밖에 없는 동기적인 구조라고 보는 것이다. 

다만 이 글은 Nginx가 어떻게 성능을 유지하면서도 수많은 네트워크 처리를 “동시에” 진행할 수 있는지를 설명하는 것이 주요 요지이기 때문에, 여기서 Stevens 관점으로 설명하면 혼동의 여지가[^19] 크다고 느껴져서 IBM 관점으로 I/O multiplexing 모델을 설명하였다. 

# 글을 마치며

이 글에서는 타 웹 서버들에 비해 Nginx는 성능적인 문제를 겪지 않으면서도 어떻게 높은 동시성 처리 능력을 가질 수 있게 된건지 그 원리에 대해 깊숙히 파헤쳐보았다. 그 과정에서 운영체제와 네트워크라는 두 분야의 개념들이 서로 어떻게 맞물리는지를 볼 수 있었고, 동시성 처리를 위한 방법이 꼭 멀티 프로세스/스레딩 방식만 있는 것은 아니라는 것도 알 수 있었다. 

사실 멀티 프로세스/스레딩 방식도 어떻게 보면 운영체제가 프로세스 및 스레드들을 관리하기에 운영체제라는 개념이 포함되어있긴 하지만, I/O 멀티플렉싱 기법에서는 아예 운영체제의 커널까지 활용한다는 것을 볼 수 있었다. 즉 좀 더 운영체제 친화적인(다르게 표현하면 low-level적인) 방식이라는 것이고, 이를 제대로 활용하려면 운영체제에 대한 좀 더 깊은 지식이 있어야 함을 알 수 있었다.  

---

References

[1] nginx 공식 사이트

[nginx](https://nginx.org/)

[2] Apache HTTP server 공식 사이트

[Welcome! - The Apache HTTP Server Project](https://httpd.apache.org/)

[3] Andrew Alexeev - “**The Architecture of Open Source Applications (Volume 2)**"

[The Architecture of Open Source Applications (Volume 2)nginx](https://aosabook.org/en/v2/nginx.html)

[4] 참고 - C10K 문제

[고전 돌아보기, C10K 문제 (C10K Problem) \| 올리브영 테크블로그](https://oliveyoung.tech/2023-10-02/c10-problem/)

[5] [Thread 기반 서버의 한계(C10K 문제)와 Nginx 프로세스 모델의 Context-switching 오버헤드 개선 아키텍처](https://konkukcodekat.tistory.com/369)

[6] [Inside NGINX: How We Designed for Performance & Scale](https://blog.nginx.org/blog/inside-nginx-how-we-designed-for-performance-scale?utm_source=chatgpt.com)

[7] [Nginx와 이벤트 드리븐 (feat. apache)](https://sihyung92.oopy.io/server/nginx_feat_apache)

[8] [[10분 테코톡] 🤫 피케이의 Nginx](https://www.youtube.com/watch?v=6FAwAXXj5N0)

[9] [[네이버클라우드 기술&경험] IO Multiplexing (IO 멀티플렉싱) 기본 개념부터 심화까지 -1부-](https://blog.naver.com/n_cloudplatform/222189669084)

[10] [Reactive 여정기(1부) - I/O Multiplexing과 Asynchronous I/O 그리고 Event Loop](https://kwj1270.tistory.com/entry/Reactive-%EC%97%AC%EC%A0%95%EA%B8%B01%EB%B6%80-IO-Multiplexing-%EA%B3%BC-Asynchronous-IO-%EA%B7%B8%EB%A6%AC%EA%B3%A0-Event-Loop)

[11] [리눅스 - 파일 디스크립터](https://dev-ahn.tistory.com/96)

[12] [I/O Multiplexing](https://dev.to/min38/io-multiplexing-3lho)

[13] [Chapter 6. I/O Multiplexing: The select and poll Functions - Shichao's Notes](https://notes.shichao.io/unp/ch6/)

[14] [네트워크 소켓(Socket)은 무엇인가](https://plummmm.tistory.com/55)

[15] [C10K 문제로 살펴보는 서버 아키텍처와 커널 I/O의 진화](https://ego2-1.tistory.com/27)

[16] 2026년 10월 기준 웹 서버 점유율 통계 자료 

[Usage Survey of Web Servers broken down by Ranking](https://w3techs.com/technologies/cross/web_server/ranking)

[17] [C10k problem](https://en.wikipedia.org/wiki/C10k_problem)

[18] [Network socket](https://en.wikipedia.org/wiki/Network_socket)

[19] [Event-driven architecture](https://en.wikipedia.org/wiki/Event-driven_architecture)

[20] [How sockets work](https://www.ibm.com/docs/en/i/7.4.0?topic=programming-how-sockets-work)

[21] 이벤트 기반 아키텍처의 이해를 위한 참고 자료

[Chapter 01. Event Driven 아키텍처란 무엇인가](https://wikidocs.net/335836)

[22] [Event loop](https://en.wikipedia.org/wiki/Event_loop)

[23] [Event (computing)](https://en.wikipedia.org/wiki/Event_(computing))

[24] [Event-driven programming](https://en.wikipedia.org/wiki/Event-driven_programming)

[25] [[EDA] Event-Driven Architecture 뭔데? 개념, 구성요소, Marin Fowler 패턴](https://yeo-computerclass.tistory.com/586)

[26] [Event Driven Programming and Its Core Concepts](https://risingwave.com/blog/event-driven-programming-and-its-core-concepts/)

[27] [비동기 서버에서 이벤트 루프를 블록하면 안 되는 이유 1부 - 멀티플렉싱 기반의 다중 접속 서버로 가기까지](https://engineering.linecorp.com/ko/blog/do-not-block-the-event-loop-part1)

[28] [I/O의 Sync와 Blocking 그리고 Multiplexing](https://jiwondev.tistory.com/118)

[29] IBM 공식 문서에서 설명하는 I/O 모델 설명. 

[Boost application performance using asynchronous I/O](https://developer.ibm.com/articles/l-async/)

---

[^1]: 사실 이전의 “[**[지식/이론] 운영체제의 프로세스 관리**](/knowledge/cs-process-management-by-os/)”라는 글을 작성하게 된 계기도 웹 서버의 동시성 처리 방식 중 하나인 멀티 프로세스, 스레딩 방식에 대해 먼저 알아보고 가기 위함이였다. 

[^2]: 다시 말하면, 웹 서버로 하여금 더 높은 동시성 처리를 요구하게 된다는 것이다.

[^3]: Client 10,000을 줄인 것.

[^4]: OSI 7계층 중 하나. 

[^5]: 주로 TCP, UDP, IP가 자주 다뤄진다.

[^6]: I/O 작업에서의 `read()` 는 소켓에서의 `recv()` , `write()` 는 send() 와 대응된다고 보면 된다. 

[^7]: receive의 약자라고 한다.

[^8]: 종종 예시 코드로 활용되는 `sleep()` 과 같은 시간 지연 함수를 호출하면 그 시간 동안 프로그램에 입력값을 줄 수도 없고, 반대로 아무런 출력값도 나오지 않게 되는 걸 볼 수 있다. 그래서 지연 시간을 길게 잡으면 마치 프로그램이 고장난 것처럼 보인다. blocking의 느낌이 대강 이런 것이라고 보면 되겠다. 

[^9]: 옛날 버전과는 달리 현재의 아파치 웹 서버는 단순한 멀티 프로세스/멀티 스레딩 방식과는 다르다고 한다. 자세한 사항은 아파치 웹 서버에 대해 검색해보는 것을 추천한다. 

[^10]: master, worker 외에도 cache loader, cache manager 등의 프로세스들도 존재한다. 

[^11]: HTML, JS에서의 “이벤트” 개념도 이와 같다고 할 수 있다.

[^12]: 이와 비슷하게 이벤트 기반 구조(Event Driven Architecture, EDA)라는 패러다임이 존재한다. 시스템 내에서 시스템의 구성요소들 또는 서비스들 간의 이벤트를 통한 소통을 하는 소프트웨어 설계 방식이다. 다만 EDA와 EDP의 개념을 깊게 따져보면 다른 점들이 많아 이 글에서는 Nginx가 EDP를 따른다고 생각하여 EDP를 중심으로 설명한다.

[^13]: 사실 앞서 언급했듯, 외부로부터 데이터가 들어오는 것 뿐만 아니라 Nginx가 응답 데이터를 외부로 송신하는 경우도 당연히 있지만, 여기서는 설명을 쉽게 하기 위해 외부로부터 데이터가 들어오는 경우만을 상정한다. 

[^14]: 즉, 프로세스가 소켓에 읽을 데이터가 준비되었는지를 기다리는지 아닌지. 

[^15]: “Ch 6.2 I/O Models” 챕터 참고.

[^16]: 즉, 이벤트를 알린다(event notification).

[^17]: 필자가 조사했을 때 AIO의 이러한 불완전성 문제를 짚은 곳은 비교적 몇 년 전의 자료였어서 지금도 이러한 문제점이 해결되지 않았는지는 추가 조사로도 알아내지 못했다. 

[^18]: 이 세 함수가 등장한 시기도 차례대로 `select()`, `poll()`, `epoll()` 로 알려져 있다. 그래서인지 이에 대해 다루는 대부분의 자료들에서도 이 순서대로 소개한다. 

[^19]: Stevens 관점으로 설명하자니 독자 입장에서는 “Nginx는 비동기적으로 동작해서 동시 처리가 가능하다면서 왜 멀티플렉싱에서는 동기라고 하는거지?”라는 혼동이 생기고 설명이 복잡해지는 것 같아 IBM 관점으로 설명하였다.
