#### [usua material](http://www.usna.edu/Users/cs/aviv/classes/ic221/s15/cal.html)

### 운영체제 정의와 기능
[more](http://www.usna.edu/Users/cs/aviv/classes/ic221/s15/lec/11/lec.html) <br>

1.운영체제는 왜 필요한가

컴퓨터 시스템은 하드웨어, 운영체제, 응용 프로그램, 사용자로 구성된다.
하드웨어와 사용자 사이을 중재하기 위해서, 운영체제가 필요하다.  하드웨어는 크게 cpu, memory, i/o장치로 구성되는데, cpu와 장치 제어기는 메모리에 접근하기 위해 경쟁한다. 운영체제는 이 경쟁을 관리하는 것이다.

2.운영체제의 역할

운영체제의 역할은 하드웨어와 사용자 사이를 중재하면서 프로그램을 실행시키는 것이다. 실행시켜야 할  프로그램의 수가 증가하면서  다중 프로그래밍, 시분할-멀티태스킹 기능이 중요해졌다. 

3.운영체제의 기능

운영체제는 하드웨어 자원을 효율적으로 관리하며, 프로그램을 제어한다.
하드웨어 관리의 구체적 기능으로  cpu를 사용하는 프로세스 관리, 메모리 관리,
저장장치 관리, 입출력 시스템 제어 관리가 있다. 이 외에 보호보안, 네트워킹이 있다.

4.운영체제의 원리

운영체제는  컴퓨터  시스템을 추상화하여 프로그램과 사용자에게 제공한다. 예를 들어, cpu는 프로세스로, 메모리는 가상메모리로, 저장장치는 파일로  추상화 한다.

5.리눅스 운영체제

운영체제 중 하나인 리눅스는 대표적인 오픈소스 기반 운영체제이다.  오픈소스이므로 다양한 배포판이 존재하고, 표준이 정해져 있다. 리눅스는 그 전에 존재했던 운영체제인 유닉스와 유사하며 저장장치를 파일 시스템으로 추상화한다.


### 운영체제 작동

1.운영체제에 로그인은 왜 필요한가

다중 사용자가 프로그램을 구현하려 하기 때문이다.  운영체제는 누가 프로그램을 실행하고 있는지 관리해야 한다. 운영체제는 사용자 정보를 프로그램 메타 데이터에 저장한다.  로그인은 운영체제를 사용하기 위한 인증 절차인 것이다. 사용자 정보는 로그인 이름, 암호, 아이디, 그룹 아이디, 설명, 로그인 시 실행되는 첫프로그램으로 구성된다.

2.쉘의 정의와 기능

쉘이란 운영체제를 이용하기 위한 사용자 인터페이스 프로그램이다.  일반적으로 Commend-Line Interface 를 가진다.  키보드와 모니터를 기본으로 사용하는 환경을 터미널이라 하는데, 쉘은 사용자의 운영체제 로그인 직후 터미널에서 사용되는 첫 프로그램이다. 쉘은 사용자가 터미널을 효율적으로 사용할 수 있도록 도와주는 소프트웨어이다.  

3.리눅스 저장장치 추상화 방법, 파일시스템

리눅스는 저장장치를 파일로 추상화한다.  리눅스는 데이터를 파일로 다루며 폴더개념으로 디렉토리를 사용한다. 리눅스는 전체 파일이 루트 디렉터리에서 시작한다. 운영체제는 작업 디렉터리를 추적하여 관리한다. 또한 사용자를 식별하여 프로그램 동작 권한을 한다. 권한은 파일 마다 저장한다.

### 리눅스 명령어 

먼저 자주 사용하는 파일 시스템 조작 명령어이다.<br>
pwd : points working directory<br>
cd : change directory<br>
touch <file> : make file <br>
nano  <file> <br>
mv <file> <directory/filename> : move or modify<br>
rm <file> : remove <br>
Rmdir : remove a directory / rm -rf <br>
cat <file> : show the body of file<br>
ls : list up<br>
-l : long<br>
-al : all long  = ll<br>
<file>|more : show as a page<br>
locate <file> : find where the file is<br>
file <file> : show the information of the file<br>

프로세스 관리 명령어<br>
ps : processes processing<br>
kill :  put signal interrupt <br>

사용자 관리 명령어<br>
sudo : command as manager group<br>
login  : log in<br>
su : command as super user<br>

기타
man : manual of sth<br>
<command> --help : show manual of command<br>

### 리눅스 개발도구

리눅스 개발도구는  vi editor, gcc compiler, make build 도구,  gdb debugger가있다. 각각의 리눅스 개발도구의 필요성을 알기 위해, 프로그램 컴파일과 실행과정을 살펴본다. 
 컴파일이란 프로그램을 컴퓨터가 이해하고 실행할 수 있는 언어로 번역하는 과정이다. 컴파일은 전처리기, 컴파일러,  어셈블러, 링커 순서로 처리된다. 전처리기는 원시코드를 수정한다. 컴파일러는 이 코드를 어셈블리어로 바꾼다. 어셈블러는  다시 이 코드를 relocatable한 이진코드로 수정한다.  마지막으로 링커가 여러 파일을 묶어 실행가능한 상태로 만든다.
 프로그램 실행은 프로그램이 여러 시스템 자원을 쓰며 이루어진다. 대표적으로 cpu와 메모리를 사용한다.  메모리를 낮은 주소 순으로 코드영역, 데이터영역, 힙영역, 스택영역으로 나뉜다. 여러프로세스가 메모리를 목적과 의도에 맞게 골라 쓴다. 이때 가상메모리 기법을 사용하면, 모든 프로세스 각각은 메모리 전부를 쓴다고 착각한다.
 프로그램 컴파일과 실행 과정 중에서, vi editor는 실행될 프로그램 코드를 작성하는 역할을 하고, gcc compiler는 작성된 코드를 컴파일한다. Make build도구는 링킹을 한다. 컴파일 후 오류가 있다면, gdb debugger로 수정을 한다.

### 운영체제 구조와 기본동작, 프로그램 인터페이스

1.운영체제 구조<br>
운영체제는 다중프로그램을 지원해야 한다. 이에 맞는 구조가 필요하다.

단순하게, 모놀리식으로 설계할 수 있다. 필요한 기능을 계층적으로 쌓아 하나로 만든다. 이 구조는 설계와 디버그에 용이하지만 구현과 유지가 어렵다. 또한 다양한 계층 각각을 정의하는 데 모호하며, 비교적 덜 효율적이다.

마이크로식으로 부피가 작게 설계할 수도 있다. 이 운영체제 구조는 핵심적인 기능만 운영체제에 담는 것이다. 핵심적인 기능으로 사용자와 서비스간의 메세지 전달이 있다. 그러나 이 구조는 부가되는 시스템 함수 오버헤드로 성능이 떨어질수 있다.

가장 좋은 운영체제 구조는 객체지향적 설계로 만들 수 있다. 모듈식 커널이다. 이 커널은 핵심 부분의 집합으로, 부팅 등 특정 기능이 필요할 때 다른 서비스와 연결될 수 있다. 이 구조는 핵심서비스를 제공하면서, 동적으로 특정 기능을 지원한다. 부분이 나누어진다는 점에서 계층 구조와 비슷하지만, 각각의 모듈이 서로 다른 모듈을 호출할 수 있다는 점에서 계층 구조보다 효율적이다. 또한 핵심 서비스를 담다는 면에서 마이크로커널과 비슷하지만, 메세지 전달이 따로 필요하지 않아 더 효율적이다.

2.운영체제의 기본 동작<br>
운영체제가 작동하기 위해서, 부팅 과정이 필요하다. 운영체제는 기본적으로 인터럽트와 이중 모드 동작을 지원한다.

부팅은 일반적으로 부트스트랩, 부트로더라는 작은 프로그램이 커널을 찾고, 이르 주메모리에 적재하는 과정이다.

인터럽트란 운영체제가 비동기적으로 발생하는 사건에 대한 대응 서비스이다. 각각의 사건에 대한 대응 방법이 정해진다.(ISR) 운영체제의 인터럽트 서비스는 부적절한 프로그램이 부적잘하게 실행되는 것을 막는다.

이중 모드는 운영체제가 적절히 실행되게 한다. 운영체제 실행 프로그램과 사용자 실행 프로그램을 구분하여, 각 프로그램의 권한에 맞게 실행이 허가된다. 이중 모드는 운영체제가 잘못 사용되는 것을 막는다.

3.시스템 호출<br>
시스템 호출은 일반 프로그램이 운영체제 수준의 서비스를 요청하는 것이다. 이를 위해 운영체제는 인터페이스를 제공한다. 인터페이스는 프로그래머 대신 시스템 함수를 호출해 준다. 사용자는 실제 구현 방법은 몰라도 된다. 인터페이스의 규칙을 알고 이를 지키며 사용하면 된다.

### 파일 시스템
[more](http://www.usna.edu/Users/cs/aviv/classes/ic221/s14/lec/18/lec.html)<br>
1.파일 시스템이란?

컴퓨터는 여러 곳에 정보를 저장할 수 있다. 효율적인 저장장치 사용을 위해, 정보를 논리적으로 통일해 표현해야 한다. 운영체제는 저장장치의 문리적 구조를 논리적 저장구조인 파일로 추상화한다. 파일은 운영체제에 의해 물리적 장치에 매핑된다. 파일은 데이터나 프로그램(소스/ 목적코드)을 나타낸다. 파일속성은 운영체제마다 다르지만 공통적으로 이름, 식별자, 타입, 위치, 크기, 시간, 날짜, 사용자 확인 등이 있다. 모든 파일의 정보는 디렉토리 구조에 저장된다. 이 디렉토리 또한 보조저장장치에 저장된다. 보통 디렉토리 엔트리는 파일이름과 식별자를 담아논다. 이 식별자를 통해 파일의 다른 속성을 찾을 수 있다.
 
2.파일연산

파일은 추상적 데이터 타입이다. 파일을 적절히 정의하기 위해, 파일연산자를 잘 사용해야한다. 여섯가지 기본 파일 연산자가 있다: create, write, read, reposition, delete, truncate. 대부분의 파일연산자는 이름으로 파일을 찾아야 한다. 반복된 찾기를 피해기 위해,open 연산자를 이용한다. 운영체제는 open file table을 관리한다. 파일이 처음 열릴 때, 테이블에 기록된다. 파일이 요청되었을 때, 이 테이블을 먼저 탐색한다. 운영체제는 파일이 더 이상 사용되지 않을 때 해당 파일 엔트리를 테이블에서 삭제한다. 일반적으로, 운영체제는 두 종류의 파일테이블을 운영한다. per-process는 프로세스가 사용하는 모든 파일을 관리하며, 각각의 파일 엔트리는 systemwide table을 가리킨다. systemwide 테이블은 프로세스와 관련없는 정보를 관리한다.

파일 라이브러리 함수는 시스템함수를 호출하는데, 사이 과정에서 라이브러리 버퍼와 커널버퍼를 사용한다. 이는 함수 생산주체와 소비주체의 속도차이를 줄여준다.

3.디렉터리

하나의 파일시스템이 하나의 저장장치를 모두 사용할 수도 있고, 세분화된 제어블록이 나누어 사용할 수도 있다. 파티션은 각각의 파일시스템 크기를 제한한다. 같은 장치를 여러 파일시스템이 공유할 수 있게 하고, swap space처럼 다른 목적의 공간을 남겨둘 수도 있다. 파일시스템을 가진 파티션을 볼륨이라 한다. 각각의 볼륨은 시스템 내 모든 파일에 대한 정보를 가지고 있어야 한다. 이 정보는 장치 디렉터리나 volume table에 저장되어 있다. 

디렉터리는 파일 이름을 디렉터리 엔트리로 매핑시켜주는 symbol table이다.

디렉터리는 파일의 효율적 탐색과 저장을 위해 일반적으로 트리구조를 취한다. 링크가 사용되기도 한다. 링크란 디렉터리와 파일테이블을 연결한 것으로, 구별되지 않는 하드링크와 바로가기아이콘 같은 소프트링크로 나뉜다. 링크가 사용된 디렉터리는 비순환 구조를 갖는다.

### 프로세스

1.프로세스의 의미와 상태

프로세스는 실행중인 프로그램이다. 하드디스크내의 프로그램을 실행시키면 컴파일된 코드가 메인메모리에 적재되는 것이다. 멀티 프로세스를 제공하려면, 각 프로세스 마다 상태를 기억해야 한다. 프로세스의 상태는 new, ready, running, wait, terminated가 있다. 실제로 running상태일 때 cpu가 해당 프로세스을 실행한다. i/o과정이 필요할 때 비선점방식으로 wait상태가 된다. ready상태의 프로세스는 메인메모리 상에서 cpu를 사용할 기회를 기다린다. 프로세스가 상태를 변화하는 일을 컨텍스트스위칭이라 한다. 레지스터에 저장돼 있는 프로세스 컨트롤 블록을 다른 프로세스 컨트롤 블록으로 바꾸는 것이다.

2.프로세스 스케줄링

멀티 프로세스 지원하려면 운영체제가 여러 프로세스를 관리해야 한다. 여러 프로세스 중  어떤 것이 하나뿐인 cpu를 사용할지 정해야 한다.  ready상태에 있는 여러 프로세스 중 하나를 running한다. 하나를 선택하는 전략은 상황에 따라 다르다. 프로세스 스케줄링은 컨텍스트 스위치 비용과 효율을 잘 따져 선택해야 한다.
일반적으로 선입선처리, 최단작업우선, 우선순위, 라운드-로빈 스케줄링 방식이 있으며, 현재느 우선순위와 라운드-로빈을 결합한 다단계 피드백 큐 스케줄링 방식이 많이 쓰인다. 
선입선처리는 만들어진 프로세스 순으로 cpu를 사용하는 것이다. 비선점 방식이다.
최단작업우선은 cpu burst시간이 작은 순서대로 프로세스를 처리한다. 평균 대기 시간 기준으로 최적의 방법이다. 새로운 프로세스가 생성되면 이를 running상태의 프로세스와 비교하는 세부전략이 있다.
우선순위 스케쥴링은 프로세스의 우선순위를 매겨, 우선순위가 빠른 프로세스 순으로 처리하는 것이다. 이때 낮은 우선순위의 프로세스는 기아상태에 빠질 수 있는데, 이를 방지하기 위해 aging방법을 사용할 수 있다.
라운드-로빈 스케줄링은 time quantum(time slice)을 정해 그 크기에 맞게 프로세스를 실행한다. 응답성이 좋아지기 때문에 interacive한 수행을 할 수 있다. 그러나 교체비용이 커질 수 있기 때문에 time quantum을 신중하게 정해야 한다.

3.커널오브젝트와 핸들, 핸들테이블

프로세스가 생성되면 커널오브젝트가 자동으로 생성된다. 커널오브젝트란 운영체제가 프로세스 관리를 위한 정보를 담아놓는 객체이다. 프로세스는 커널오브젝트에 접근하기 위해 핸들값을 커널오브젝트에 요청한다. 커널오브젝트는 소스가 생성될때도 생성된다. 프로세스는 이 커널오브젝트에 접근하기 위해 모든 핸들 값을 핸들테이블에 모아둔다. 

4.프로세스 생성과 상속

프로세스는 fork()라는 시스템함수을 사용해 또다른 프로세스를 생성할 수 있다. 생성된  프로세스는 자식프로세스이고 함수를 호출한 프로세스는 부모프로세스가 된다. 자식프로세스의 데이터(코드, 데이터 등)는 부모로부터 상속받을 수도 있고, 새로운 값으 사용할 수도 있다. 부모프로세스가 핸들테이블의 키마다 상속여부를 정해놓는다. 상속허락받은 핸들은 상속되는 것이다. 부모프로세스는 자식프로세스의 커널오브젝트로부터 종료상태를 확인해야 한다.(wait()시스템 함수 사용)

5.프로세스간 통신

프로세스는 병행처리에서 메모리를 공유하지 않는다. 안전성을 중요시하게 설계되었기 때문이다. 그러나 프로세스간 협력을 위해 데이터를 주고받는 일이 생긴다. 프로세스 간 통신 방법도 상황에 맞게 결정해야 한다. 방향성과 관계성에 따라 메일슬롯, 이름없는 파이프, 이름있는 파이프 방식이 있다. 메일슬롯은 브로드캐스트 방식의 단방향 통신이며 관계없는 프로세스사이에서도 사용될 수 있다. 이름없는 파이프는 단방향 통신이지만 파이프를 통해서 생성된 핸들을 기반으로 통신하기 때문에 프로세스들 사이에 관계가 있어야 한다. 이름있는 파이프은 메일슬롯과 유사하지만 브로드캐스트 방식을 지원하지 않고, 양방향 통신을 지원한다. 실제로 웹서비스에서 자주 사용된다.

### 스레드와 동기화

1.프로세스와 비교로 본 스레드

스레드란 cpu이용의 기본 단위로서 독립적으로 실행되는 코드 집합이다. 
프로세스 안의 스레드는 스레드마다 스택을 독립적으로 사용한다. 반면 스레드는 프로세스 내에서 데이터 영역과 힙 영역을 공유하기 때문에 ipc가 필요 없다. 프로세스의 자식프로세스보다 스레드가 컨텍스트 스위칭이 빠르다. 메모리 측면에서 스레드는 컨텍스트 스위칭 시 캐쉬메모리를 비우지 않아도 되기 때문이다.

2.멀티스레드의 장점

멀티 스레드는 프로세스의 자원을 공유하는 여러 작업을 병렬로 처리할 수 있다. 스레드가 프로세스보다 경제적이다. 스레드는 작업의 응답성을 높이고 병행처리를 가능하게 하는 것이다.

3.스레드 구현 모델에 따른 구분

스레드 구현 주체에 따라 커널 스레드와 사용자 스레드가 있다. 커널 스레드는 운영체제가 스레드를 관리한다. 안정성이 보장되고 다양한 기능을 수행할 수 있지만 오버헤드가 크다. 사용자 스레드는 라이브러리로 스레드를 구현해 커널은 스레드의 존재를 알지 못한다. 모드전환이 필요없기 때문에 비교적 성능이 좋지만, 운영체제가 여러 스레드를 하나의 프로세스로 보기 때문에 블로킹 등의 문제가 생길 수 있다. 대부분의 운영체제는 일대일 모델의 커널 스레드를 지원한다. 다대일의 사용자 스레드는 자바와 같은 언어 라이브러리에서 제공된다.

* 동기화

1.동기화란

프로세스나 스레드가 순서관점에서 질서가 지켜지고 있다는 것이다.
동기화는 두가지 관점으로 볼 수 있다. 첫째, 실행순서를 정의하고, 이 순서에 반드시 따르도록 한다. 둘째, 메모리 접근에 있어서 동시접근을 막아 데이터의 일관성을 보장한다. 첫번째 관점이 두번째 관점을 포함한다. 현실적으로 데이터의 일관성을 처리해, 작업의 실행 순서를 보장한다.

2.경쟁조건과 임계영역의 필요성

여러 작업이 공유 데이터를 동시에 조작할 경우, 작업 순서에 따라 결과가 달라질 수 있다. 경쟁 조건이 발생한 것이다. 작업들의 동기화 과정이 필요하다. 공유 데이터 조작을 원자적 연산을 처리해야 한다. 원자적 연산이란 all or nothing의 개념으로 작업이 모두 처리되거나 아예 실행조차 되지 않는 것이다. 임계영역은 원자적연산을 처리한다. 임계영역이란 한 순간에 한 작업만 실행 되어야 하는 공유 데이터에 접근하는 코드 블록이다. 영역을 최소한 작은 블록으로 설정해야 한다. 코드 블록은 임계영역을 중심으로, 임계영역을 들어오는 진입부분과 출구부분, 이후 부분으로 나눌 수 있다.

3.동기화 주체에 따른 분류

동기화도 사용자 모드 동기화 기법과 커널 모드 동기화 기법이 있다. 또한 하드웨어로 보장할 수도 있다. 사용자 모드 동기화는 커널의 힘을 빌리지 않는다. 모드전환이 없어 성능상 이점이 있지만 기능상 제한도 있다. 커널 모드 동기화는 커널에서 제공하는 동기화이다. 커널 모드로의 전환이 필요해 성능이 저하될 수 있지만, 커널이 제공하는 다양한 기능을 쓸 수 있다. 사용자 모드 동기화는 크리티컬 섹션이나 인터락함수기반 API 가 있다. 커널 모드 동기화로 뮤텍스, 세마포어, 이벤트 모니터 방식이 있다.

4.커널모드 동기화 비교 - 뮤텍스, 세마포어

락은 임계영역 진입부분을 안전하게 처리하는 근본 수단이다. 락은 커널을 통해 접근 가능한 공유변수이다. 임계영역에 진입하면 락을 걸게 된다. 락이 걸린 영역은 다른 작업들에게 해당 영역에 진입하지 말라고 권유한다. 락을 구현하는 기법으로 뮤텍스와 세마포어가 있다.
뮤텍스와 세마포어는 유사하다. 실제로 뮤텍스는 세마포어의 일종이다. 세마포어는 카운트를 할 수 있고, 공유하는 모든 작업이 접근할 수 있는 반면 뮤텍스는 카운트를 1로 제한한다. 카운트를 1로 제한하는 이유는 데이터 일관성을 안전하게 보장하기 위해서이다.
여러 카운트를 가지는 세마포어는 키를 두어 작업들간의 통신을 가능하게 한다. semget()함수로 세마포를 만들고, 각 작업은 wait()함수로 락을 획득하고 signal()함수로 락을 해제한다. semctl()함수로 세마포를 초기화하고 제거할 수 있다.
뮤텍스는 각각 pthtread_mutex_init(), pthtread_mutex_lock(), pthtread_mutex_unlock(), pthtread_mutex_destroy()함수를 사용한다.

5.동기화의 문제

동기화는 공유 메모리의 접근을 관리할 수 있게 한다. 그러나 상황에 따라 문제가 발생한다. 동기화처리로 인해 작업들이 교착상태나 기아상테에 빠질 수 있으며, 우선순위다 뒤바뀌어 처리될 수 있다. 교착상태란 두개 이상의 작업이 락이 걸린 상태에서 서로 다른 작업이 완료되길 기다리는 상태이다.  기아상태란 어떤 작업이 세마포 큐에서 무한히 대기하는 상황에 빠지는 것이다. 우선순위 역전은 대기상태동안 작업들의 스케쥴링 순서가 우선순위에 맞지 않게 바뀌는 것이다. 우선순위 역전 문제는 상위 작업이 대기할 때 하위 작업에게 상위 작업의 우선순위를 상속해주는 해결책이 있다.

6.일반적인 동기화 문제

동기화는 생산자/소비자 모델로 설명할 수 있다. 순서에 따라, 생산자가  먼저 생산을 하고, 소비자는 해당 생산물을 소비해야 한다. 생산자/소비자 모델은 유한 버퍼로 인해 문제가 발생할 수 있다.  세마포를 사용할 경우 버퍼의 개수를 확인하며, 생산 소비하는 해결책이 있다.<br>
동기화는 접근 특성에 따라 reader/writer모델이 될 수도 있다. 여기서 Reader는 소비만 하고, writer는 생산 소비 모두 할 수 있다. writer는 reader작업에 영향을 미칠 수 있는 것이다. writer가 대기하는 동안 reader가 실행되지 못하도록 여러개의 세마포를  놓아 해결하는 방법이 있다.<br>
고전적인 동기화 문제로 식사하는 철학자문제가 있다. 동그랗게 둘러앉은 철학자들은 공유자원인 젓가락에 배타적으로 접근한는데, 인접한 철학자만 배제한다. 이 문제는 자원수와 작업수를 조정하거나, 필요한 락의 갯수를 늘이거나, 비대칭적인 조건을 두어 해결할 수 있다. 실질적으로 비대칭적인 스케줄링 조건을 사용한다.

## en
### what is os?

In computer structure, there are hardware and programs. To execute programs, the same parts in hardware are used. What is the same parts is implemented as software, Operating System. 

Hw gives programs resource. Applications as programs is the way these resources are used. 

The objectives of os is to give a user the ease of use and resource utilisation(hw optimise) and to work as resource allocator.

if there are various users who will execute a program, os will be more important 

### structure, execution ,and syscall

Operating system concepts 8th edition

(structure)
One of the most important aspects of operating system is the ability to multiprogram. A common approach to a modern os is to partition the task into small components rather than have one monolithic system. Each of these modules should be a well-defined portion of the system, with carefully defined inputs, outputs, and functions.

At  first,  os structure is simple. This monolithic structure was difficult to implement and maintain. With proper hardware support, os can be broken into pieces. One method is the layered approach. The main advantage of the layered approach is simplicity of construction and debugging. However, the difficulty with the layered approach involves defining the various layer, ambiguity of requirements, and less-efficiency. 

Another approach is a microkernel. This method structures os by removing all nonessential components from the kernel and implementing them as system and user-level programs. The main function of the microkernel is to provide a communication facility between the client program and the various services that are also running by message passing. Unfortunately, microkernels can suffer from performance decreases due to increased system function overhead. 

Perhaps the best current methodology for os design involves using object-oriented programming techniques to create a modular kernel. The kernel has a set of core components and links in additional services either during boot time or during run time. Such a design allows the kernel to provide core services yet also allows certain features to be implemented dynamically.

The overall result resembles a layered system in that each kernel section has defined, protected interfaces; but it is more flexible than a layered system in that any module can call any other module. Furthermore, the approach is like the microkernel  approach in that the primary module has only core functions and knowledge of how tho load and communicate with other modules; but it is more efficient, because modules do not need to invoke message passing in order to communicate. 

(booting)
On most computer systems, a small piece of code known as the bootstrap program or bootstrap loader locates the kernel, loads it into main memory, and starts its execution.

(interrupt)
The interrupt-driven nature of an operating system defines that system’s general structure. For each type of interrupt, separate segments of code in the operating system determine what action should be taken.(ISA) A properly designed operating system must ensure that an incorrect program cannot cause other programs to execute incorrectly. 
 
(system call)
A system call is how a program requests a service from an operating system’s kernel.(Wikipedia) System calls provide an interface to the services made available by an operating system. Application developers design programs according to an application programming interface. The functions that make up an API typically invoke the actual system calls on behalf of the application programmer. One benefit of programming with the API is program portability. And, ease than actual system calls. The caller need know nothing about how the system call is implemented or what it does during execution. Rather, it need only obey the API and understand what the operating system will do as a result of the execution of that system call.

(dual-mode operation)
In order  to ensure the proper execution of the operating system, we must be able to distinguish between the execution of operating-system code and user-defined code. we need two separate modes of operation: user mode and kernel mode(also called supervisor mode, system mode or privileged mode). A bit, called the mode bit, is added to the hardware of the computer to indicate the current mode: kernel(0) or user(1). When a user application requests a service from the operating system, it must transition from user to kernel mode to fulfil the request.

The dual mode of operation provides us with the means for protecting the operating system form errant users. We accomplish this protection by designating some of the machine instructions that may cause harm as privileged instructions. The hardware allows privileged instructions to be executed only in kernel mode.