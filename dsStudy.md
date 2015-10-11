[Study repository](https://github.com/helloheesu/DatastructureStudy/wiki)

### Time complexity

알고리즘을 만든 후에, 알고리즘 수행시간을 측정해야 한다.

시간복잡도가 자주 사용된다. 시간복잡도란 입력의 기본연산수 합수이다. f(입력) = 기본연산수. 시간복잡도가 크다는 것은 입력이 증가할때 수행시간이 더 빠르게 증가한다는 것이다. 시간복잡도가 작다는 것은 그 반대이다.
입력 값은 일정 범위 내에 있다면 입력갯수이고, 범위를 예측할 수 없다면 입력크기이다.
입력 형태에 따라 최선,최악의 경우가 나타날 수 있다. 보통 최악의 경우를 가정한다. 최악의 수행 시간은 대부분의 경우 수행 시간의 기대치와 같다.

시간복잡도 계산은 모호하고 번거로울 수 있다. 때문에 O표기법을 사용한다.O표기법은 점근적 시간 표기 방법으로, 시간복잡도 식에서 가장 빨리 증가하는 항만 표기한다. 

### Stack

stack is a finite ordered list in which insertions and deletions are made at one end called the top.
스택은 탑이라는 한쪽 끝에서 데이터가 삽입되고 삭제되는 순서있는 리스트이다. 따라서 후입선출이다.

ADT
먼저 스택을 만들고, push pop 기능이 있다.
push할때 top이  finite를 넘으면 에러를 출력한다, 넘지 않으면 데이터를 top자리에 넣고 top +1을 한다.
pop을 할 때 top이 바닥보다 낮으면 (음수이면) 에러를 출력한다, 넘지 않으면 top자리의 데이터를 빼고, top -1을 한다.

-동적 할당, array doubling

-연결리스트가 아니라 배열로 구현하는 게 더 좋아, 왜 일까?
just at one end
-doubling => o(n), 왜 일까?

- O(n)이다. 시간복잡도는 여러 연산 중 제일 많은 횟수이다. 질문의 연산은 배열2배로 늘이기, 원소 복사하기, 원소 삽입이다. 2배늘이기는 로그엔의 올림 만큼 시행하고, 복사는 2^로그엔 -1, 삽입은 n만큼 시행한다. 여기서 최대 값은 삽입횟수인 n이다.

### Queue

A queue is a finite ordered list in which insertions and deletions take place at different ends called rear and front.
큐는 삽입과 삭제가 각각 레어와 프런트라는 서로 다른 끝에서 발생하는 순서가 있는 유한한 리스트이다.

ADT
먼저 큐를 만들고 enqueue, dequeue를 하려 한다.
enqueue는 레어에 아이템을 삽입한다. 이때 full인지 확인하고, full이면 queuefull을 하고, 아니면 queue[rear++]=item;.
dequeue는 ++프런트 아이템을 삭제한다. 이때 empty인지 확인하고, empty라면 오류메세지를 보낸다. 아니면 dequeueItem = queue[++front]

- job queue by os not considering priorities  

### linked list

when a sequential mapping is used for ordered lists, operations such as insertion and deletion of arbitrary elements become expensive. So there is a linked list. To access list elements in the correct order, with each element we store the address or location of the next element in that list.


ADT
create
insertion
deletion

-linked stacks and queues

### tree

A tree is a finite set of one or more nodes. 
node : (1) There is a specially designated node called the root
       (2) The remaining nodes are partitioned into disjoint sets T0 T1 ...where each of these sets is a tree called the subtrees of the root.
트리란 계층구조를 가지는 유한한 노드의 집합이다. 계층구조란 부모자식 관계를 가질 수 있는 것이다. 부모는 여러 자식을 가질 수 있지만, 자식은 하나의 부모만 가지는데, 모든 자식 트리를 가지는 부모는 하나이다. 이를 루트라고 한다. 트리는 루트와 서브트리로 이루어진 자료구조라고 할 수 있다. 서브트리로 이루어져있기 때문에, 재귀적인 성질을 가진다.

선형자료구조(스택, 큐)와 차이점은 계층구조를 가진다는 것이다. 계층정책에 따라 변형이 가능하다. 예, 자식하나만, 자식두개만 등등

ADT Operation
- 생성, 입력, 삭제, 찾기, 순회
- 입력 정책에 따라 다양한 자료구조를 만들 수 있다. 